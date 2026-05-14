BÀI 3 – TRA CỨU LỊCH SỬ ĐƠN HÀNG
1. Mục tiêu
Kiến thức
Pagination trong Spring Data JPA
Sorting với Sort/Pageable
Filtering bằng Derived Query
Xử lý Query Parameters
Kỹ năng
Phân trang dữ liệu
Sắp xếp động
Chống lỗi URL người dùng nhập sai
Thiết kế Controller → Service → Repository
2. Bối cảnh nghiệp vụ

Khách hàng cần:

xem lịch sử đơn hàng
3. Vấn đề hiện tại

Hệ thống đang:

load toàn bộ đơn hàng
Hậu quả
Vấn đề	Hậu quả
Load hàng nghìn dòng	Web chậm
Không phân trang	Lag UI
Không filter	Khó tìm
Không sort	UX kém
4. Yêu cầu nghiệp vụ

Hệ thống cần hỗ trợ:

Filter theo trạng thái
Pagination
Sorting
Chống lỗi URL người dùng sửa tay
5. Phân tích Input / Output
✅ Input từ URL

Ví dụ:

/orders?page=1&size=10
&status=DELIVERED
&sortBy=createdAt
&direction=desc
Các tham số
Param	Ý nghĩa
page	số trang
size	số phần tử/trang
status	trạng thái đơn
sortBy	cột sắp xếp
direction	asc / desc
✅ Output đưa xuống View
Attribute	Ý nghĩa
orders	danh sách đơn
currentPage	trang hiện tại
totalPages	tổng số trang
totalItems	tổng đơn
status	trạng thái filter
sortBy	cột sort
direction	chiều sort
6. Giải pháp Spring Data JPA
Thành phần	Vai trò
Page	dữ liệu phân trang
Pageable	thông tin phân trang
Sort	sắp xếp dữ liệu
7. Flow xử lý
Browser Request
        ↓
Controller nhận Query Params
        ↓
Service validate dữ liệu
        ↓
Xử lý lỗi page/sort
        ↓
Repository query DB
        ↓
Trả Page<Order>
        ↓
Controller gắn Model
        ↓
Render View
8. Entity Order
📄 Order.java
package com.shop.entity;

import jakarta.persistence.*;

import java.time.LocalDateTime;

@Entity
@Table(name = "orders")
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Long userId;

    private String status;

    private Double totalAmount;

    private LocalDateTime createdAt;

    // getter setter
}
9. Repository
📄 OrderRepository.java
package com.shop.repository;

import com.shop.entity.Order;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;

public interface OrderRepository
        extends JpaRepository<Order, Long> {

    Page<Order>
    findByUserIdAndStatus(
            Long userId,
            String status,
            Pageable pageable
    );

    Page<Order>
    findByUserId(
            Long userId,
            Pageable pageable
    );
}
10. Service xử lý logic
📄 OrderService.java
package com.shop.service;

import com.shop.entity.Order;
import com.shop.repository.OrderRepository;
import org.springframework.data.domain.*;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(
            OrderRepository orderRepository
    ) {
        this.orderRepository = orderRepository;
    }

    public Page<Order> getOrders(
            Long userId,
            int page,
            int size,
            String status,
            String sortBy,
            String direction
    ) {

        // =========================
        // BẪY 1: page âm
        // =========================

        if (page < 0) {
            page = 0;
        }

        // =========================
        // BẪY 2: sortBy không hợp lệ
        // =========================

        List<String> allowedSortFields =
                List.of(
                        "createdAt",
                        "totalAmount"
                );

        if (!allowedSortFields.contains(sortBy)) {
            sortBy = "createdAt";
        }

        // direction
        Sort sort;

        if ("asc".equalsIgnoreCase(direction)) {

            sort = Sort.by(sortBy).ascending();

        } else {

            sort = Sort.by(sortBy).descending();
        }

        Pageable pageable =
                PageRequest.of(page, size, sort);

        Page<Order> result;

        // filter status
        if (status != null
                && !status.isBlank()
                && !status.equalsIgnoreCase("ALL")) {

            result =
                    orderRepository
                            .findByUserIdAndStatus(
                                    userId,
                                    status,
                                    pageable
                            );

        } else {

            result =
                    orderRepository
                            .findByUserId(
                                    userId,
                                    pageable
                            );
        }

        // =========================
        // BẪY 3: page quá lớn
        // =========================

        if (page >= result.getTotalPages()
                && result.getTotalPages() > 0) {

            pageable =
                    PageRequest.of(
                            result.getTotalPages() - 1,
                            size,
                            sort
                    );

            if (status != null
                    && !status.equalsIgnoreCase("ALL")) {

                result =
                        orderRepository
                                .findByUserIdAndStatus(
                                        userId,
                                        status,
                                        pageable
                                );

            } else {

                result =
                        orderRepository
                                .findByUserId(
                                        userId,
                                        pageable
                                );
            }
        }

        return result;
    }
}
11. Controller
📄 OrderController.java
package com.shop.controller;

import com.shop.entity.Order;
import com.shop.service.OrderService;
import org.springframework.data.domain.Page;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;

@Controller
public class OrderController {

    private final OrderService orderService;

    public OrderController(
            OrderService orderService
    ) {
        this.orderService = orderService;
    }

    @GetMapping("/orders")
    public String orderHistory(

            @RequestParam(defaultValue = "0")
            int page,

            @RequestParam(defaultValue = "10")
            int size,

            @RequestParam(defaultValue = "ALL")
            String status,

            @RequestParam(defaultValue = "createdAt")
            String sortBy,

            @RequestParam(defaultValue = "desc")
            String direction,

            Model model
    ) {

        // giả lập user login
        Long userId = 1L;

        Page<Order> orderPage =
                orderService.getOrders(
                        userId,
                        page,
                        size,
                        status,
                        sortBy,
                        direction
                );

        model.addAttribute(
                "orders",
                orderPage.getContent()
        );

        model.addAttribute(
                "currentPage",
                orderPage.getNumber()
        );

        model.addAttribute(
                "totalPages",
                orderPage.getTotalPages()
        );

        model.addAttribute(
                "totalItems",
                orderPage.getTotalElements()
        );

        model.addAttribute("status", status);
        model.addAttribute("sortBy", sortBy);
        model.addAttribute("direction", direction);

        return "order-history";
    }
}
12. Xử lý Bẫy dữ liệu
✅ Bẫy 1 – page âm

Ví dụ:

?page=-5
Cách xử lý
if (page < 0) {
    page = 0;
}
✅ Bẫy 2 – page quá lớn

Ví dụ:

?page=9999
Cách xử lý
if (page >= result.getTotalPages())

→ tự động chuyển:

về trang cuối
✅ Bẫy 3 – sortBy không tồn tại

Ví dụ:

?sortBy=cot_linh_tinh
Cách xử lý
allowedSortFields.contains(sortBy)
Nếu sai
sortBy = "createdAt";
13. Ví dụ URL hợp lệ
Filter trạng thái
/orders?status=DELIVERED
Pagination
/orders?page=1&size=10
Sorting
/orders?sortBy=totalAmount&direction=asc
14. View Thymeleaf ví dụ
Link phân trang
<a th:href="@{/orders(
    page=${i},
    status=${status},
    sortBy=${sortBy},
    direction=${direction}
)}">
    [[${i + 1}]]
</a>
15. Kết quả đạt được
Không load toàn bộ dữ liệu
Có filter trạng thái
Có phân trang
Có sorting
Không crash khi user sửa URL
UX tốt hơn
16. Kết luận
Pageable giúp phân trang rất mạnh
Sort hỗ trợ sắp xếp động
Validation Query Params rất quan trọng
Không nên trust dữ liệu từ URL
Spring Data JPA giúp giảm rất nhiều code SQL thủ công