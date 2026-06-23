## **I. Phân tích các lỗ hổng nghiêm trọng của đoạn code thô ban đầu**

**Đoạn code do lập trình viên tập sự viết vi phạm nghiêm trọng các nguyên tắc thiết kế hệ thống và an toàn dữ liệu:**

1. Lỗi NullPointerException tiềm ẩn: `inventoryRepository.findById(...).orElse(null)` trả về `null` nếu không tìm thấy sản phẩm. Ngay sau đó, gọi `product.setStock(...)` sẽ lập tức gây ra `NullPointerException` (NPP) làm sập luồng xử lý.  
2. Thiếu kiểm tra logic nghiệp vụ (Business Validation): Không kiểm tra xem số lượng sản phẩm trong kho (`product.getStock()`) có đủ cho đơn hàng (`item.getQuantity()`) hay không. Điều này dẫn đến tình trạng kho bị âm dữ liệu (Negative Stock).  
3. Vi phạm tính nguyên tử ACID (Thiếu Transaction Management): Đây là lỗi nặng nhất. Nếu việc trừ kho thành công nhưng cổng thanh toán `paymentGateway.charge()` bị lỗi (hoặc sập mạng), dữ liệu kho đã bị trừ nhưng đơn hàng không được lưu, khách hàng mất quyền lợi và hệ thống bị sai lệch dữ liệu nghiêm trọng.  
4. Thiếu ghi vết (Logging): Hệ thống không hề ghi lại log (INFO, WARN, ERROR). Khi xảy ra sự cố production, DevOps hoặc Backend Engineer không có bất kỳ manh mối nào để debug.  
5. Hard-coded và phụ thuộc thủ công: Thiếu các annotation của Spring (như `@Service`, `@RequiredArgsConstructor`) để quản lý Dependency Injection một cách tối ưu.

---

## **II. Chi tiết chuỗi 3 lượt Prompt (Refinement Chain)**

### **Vòng 1: Prompt tối ưu tính Robustness (Độ mạnh mẽ & Kháng lỗi)**

Prompt Vòng 1: "Bạn là một Chuyên gia Kiến trúc Phần mềm. Hãy phân tích và refactor hàm `placeOrder` trong class `OrderPlacementService` dưới đây để tối ưu tính Robustness. Yêu cầu cụ thể:

1. Kiểm tra tính hợp lệ của dữ liệu đầu vào: Nếu `order` null, hoặc danh sách `order.getItems()` null/rỗng thì ném ngoại lệ `IllegalArgumentException`.  
2. Kiểm tra tồn kho: Nếu sản phẩm không tồn tại hoặc số lượng tồn kho không đủ (`product.getStock() < item.getQuantity()`), hãy ném ra một custom exception tự định nghĩa là `OutOfStockException`.  
3. Xử lý lỗi cổng thanh toán: Bao bọc lệnh gọi `paymentGateway.charge()`. Nếu có bất kỳ Exception nào xảy ra từ phía gateway, hãy bắt lấy và ném ra một custom exception tự định nghĩa là `PaymentFailedException`. Hãy cung cấp code logic xử lý và định nghĩa các Custom Exception này."

### **Vòng 2: Prompt tối ưu tính Maintainability & Clean Code**

Prompt Vòng 2: "Dựa trên mã nguồn đã tối ưu ở Vòng 1, hãy tiếp tục nâng cấp class `OrderPlacementService` đạt chuẩn Clean Code và có khả năng bảo trì cao trong môi trường Spring Boot:

1. Sử dụng `@Transactional` của Spring Framework để đảm bảo tính toàn vẹn dữ liệu (ACID). Nếu `PaymentFailedException` hoặc `OutOfStockException` xảy ra, toàn bộ tiến trình trừ kho trước đó phải được rollback hoàn toàn.  
2. Áp dụng thư viện Lombok: Sử dụng `@RequiredArgsConstructor` để thay thế cho việc khai báo constructor thủ công (Dependency Injection).  
3. Tích hợp `@Slf4j` của Lombok để thực hiện ghi log: Log INFO khi bắt đầu xử lý đơn hàng, log INFO khi trừ kho thành công từng item, log ERROR chi tiết kèm theo thông tin đơn hàng khi xảy ra lỗi thanh toán hoặc hết hàng. Hãy trả ra đoạn code sạch, viết đúng quy chuẩn đặt tên và cấu trúc Spring Service."

### **Vòng 3: Prompt tối ưu Context-specific Tuning (Đầu ra & Kiểm thử)**

Prompt Vòng 3: "Đây là bước hoàn thiện cuối cùng. Hãy tối ưu kết quả đầu ra của Service bằng cách:

1. Thay vì trả về `void`, hàm `placeOrder` sẽ trả về một đối tượng `OrderPlacementResult` chứa các thông tin: `boolean success`, `String orderId`, `String message`, và `LocalDateTime timestamp`.  
2. Viết một class JUnit 5 Test hoàn chỉnh đặt tên là `OrderPlacementServiceTest`. Sử dụng Mockito để mock các thành phần phụ thuộc (`InventoryRepository`, `PaymentGateway`, `OrderRepository`).  
3. Viết test case cụ thể kiểm thử kịch bản: Thanh toán thất bại (Payment Gateway ném Exception). Đảm bảo rằng `PaymentFailedException` được ném ra từ service, và kiểm tra chắc chắn rằng `orderRepository.save(order)` KHÔNG ĐƯỢC GỌI (chứng minh tính rollback/fail-fast). Hãy cung cấp toàn bộ mã nguồn hoàn chỉnh của Service, Result Object, các Exception và Class Test."

---

## **III. Minh chứng chạy thực tế (Phản hồi hoàn chỉnh ở lượt chat cuối cùng)**

**Dưới đây là toàn bộ mã nguồn Java chuẩn Enterprise và mã nguồn kiểm thử JUnit 5 / Mockito được xuất ra từ hệ thống AI sau vòng tối ưu cuối cùng:**

### **1\. Cấu trúc các Custom Exception & DTO**

**Java**

**package com.company.project.exception;**

**public class OutOfStockException extends RuntimeException {**

    **public OutOfStockException(String message) {**

        **super(message);**

    **}**

**}**

**Java**

**package com.company.project.exception;**

**public class PaymentFailedException extends RuntimeException {**

    **public PaymentFailedException(String message, Throwable cause) {**

        **super(message, cause);**

    **}**

**}**

**Java**

**package com.company.project.dto;**

**import lombok.Builder;**

**import lombok.Getter;**

**import java.time.LocalDateTime;**

**@Getter**

**@Builder**

**public class OrderPlacementResult {**

    **private final boolean success;**

    **private final String orderId;**

    **private final String message;**

    **private final LocalDateTime timestamp;**

**}**

### **2\. Mã nguồn OrderPlacementService (Đã tối ưu hoàn chỉnh)**

**Java**

**package com.company.project.service;**

**import com.company.project.dto.OrderPlacementResult;**

**import com.company.project.exception.OutOfStockException;**

**import com.company.project.exception.PaymentFailedException;**

**import com.company.project.model.Order;**

**import com.company.project.model.OrderItem;**

**import com.company.project.model.Product;**

**import com.company.project.repository.InventoryRepository;**

**import com.company.project.repository.OrderRepository;**

**import com.company.project.component.PaymentGateway;**

**import lombok.RequiredArgsConstructor;**

**import lombok.extern.slf4j.Slf4j;**

**import org.springframework.stereotype.Service;**

**import org.springframework.transaction.annotation.Transactional;**

**import java.time.LocalDateTime;**

**@Slf4j**

**@Service**

**@RequiredArgsConstructor**

**public class OrderPlacementService {**

    **private final InventoryRepository inventoryRepository;**

    **private final PaymentGateway paymentGateway;**

    **private final OrderRepository orderRepository;**

    **/\*\***

     **\* Thực hiện đặt hàng: Trừ kho \-\> Thanh toán \-\> Lưu đơn hàng.**

     **\* Đảm bảo tính ACID thông qua @Transactional.**

     **\*/**

    **@Transactional(rollbackFor \= Exception.class)**

    **public OrderPlacementResult placeOrder(Order order) {**

        **// 1\. Validation đầu vào (Robustness)**

        **if (order \== null) {**

            **log.error("Quá trình đặt đơn thất bại: Đối tượng Order bị null.");**

            **throw new IllegalArgumentException("Đơn hàng không được để null.");**

        **}**

        **if (order.getItems() \== null || order.getItems().isEmpty()) {**

            **log.error("Quá trình đặt đơn thất bại: Đơn hàng {} không có sản phẩm nào.", order.getId());**

            **throw new IllegalArgumentException("Danh sách sản phẩm trong đơn hàng không được rỗng.");**

        **}**

        **log.info("Bắt đầu xử lý đơn hàng ID: {} cho Khách hàng ID: {}", order.getId(), order.getCustomerId());**

        **// 2\. Kiểm tra tồn kho và trừ kho**

        **for (OrderItem item : order.getItems()) {**

            **Product product \= inventoryRepository.findById(item.getProductId())**

                    **.orElseThrow(() \-\> {**

                        **log.error("Sản phẩm ID: {} không tồn tại trong hệ thống.", item.getProductId());**

                        **return new OutOfStockException("Sản phẩm không tồn tại: " \+ item.getProductId());**

                    **});**

            **if (product.getStock() \< item.getQuantity()) {**

                **log.error("Sản phẩm '{}' (ID: {}) không đủ hàng tồn kho. Hiện có: {}, Yêu cầu: {}",** 

                        **product.getName(), product.getId(), product.getStock(), item.getQuantity());**

                **throw new OutOfStockException("Sản phẩm " \+ product.getName() \+ " đã hết hàng hoặc không đủ số lượng.");**

            **}**

            **// Cập nhật số lượng tồn kho mới**

            **int newStock \= product.getStock() \- item.getQuantity();**

            **product.setStock(newStock);**

            **inventoryRepository.save(product);**

            **log.info("Trừ kho thành công sản phẩm ID: {}. Số lượng còn lại: {}", product.getId(), newStock);**

        **}**

        **// 3\. Tiến hành thanh toán qua Gateway**

        **try {**

            **log.info("Đang tiến hành gọi cổng thanh toán cho đơn hàng: {}. Số tiền: {}", order.getId(), order.getTotalAmount());**

            **paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());**

            **log.info("Thanh toán thành công cho đơn hàng: {}", order.getId());**

        **} catch (Exception e) {**

            **log.error("Lỗi kết nối hoặc xử lý thanh toán thất bại cho đơn hàng: {}. Lý do: {}", order.getId(), e.getMessage());**

            **// Việc ném RuntimeException ở đây kích hoạt cơ chế Rollback tự động của Spring @Transactional**

            **throw new PaymentFailedException("Giao dịch thanh toán thất bại, hệ thống tự động hoàn tác kho.", e);**

        **}**

        **// 4\. Lưu thông tin đơn hàng vào Database**

        **Order savedOrder \= orderRepository.save(order);**

        **log.info("Đơn hàng ID: {} đã được lưu thành công vào cơ sở dữ liệu.", savedOrder.getId());**

        **return OrderPlacementResult.builder()**

                **.success(true)**

                **.orderId(savedOrder.getId())**

                **.message("Đặt hàng và thanh toán thành công.")**

                **.timestamp(LocalDateTime.now())**

                **.build();**

    **}**

**}**

### **3\. Lớp kiểm thử JUnit 5 và Mockito (Unit Test Class)**

**Java**

**package com.company.project.service;**

**import com.company.project.component.PaymentGateway;**

**import com.company.project.exception.PaymentFailedException;**

**import com.company.project.model.Order;**

**import com.company.project.model.OrderItem;**

**import com.company.project.model.Product;**

**import com.company.project.repository.InventoryRepository;**

**import com.company.project.repository.OrderRepository;**

**import org.junit.jupiter.api.BeforeEach;**

**import org.junit.jupiter.api.DisplayName;**

**import org.junit.jupiter.api.Test;**

**import org.junit.jupiter.api.extension.ExtendWith;**

**import org.mockito.InjectMocks;**

**import org.mockito.Mock;**

**import org.mockito.junit.jupiter.MockitoExtension;**

**import java.util.Collections;**

**import java.util.List;**

**import java.util.Optional;**

**import static org.junit.jupiter.api.Assertions.\*;**

**import static org.mockito.Mockito.\*;**

**@ExtendWith(MockitoExtension.class)**

**class OrderPlacementServiceTest {**

    **@Mock**

    **private InventoryRepository inventoryRepository;**

    **@Mock**

    **private PaymentGateway paymentGateway;**

    **@Mock**

    **private OrderRepository orderRepository;**

    **@InjectMocks**

    **private OrderPlacementService orderPlacementService;**

    **private Order sampleOrder;**

    **private Product sampleProduct;**

    **@BeforeEach**

    **void setUp() {**

        **// Khởi tạo đối tượng Product mẫu**

        **sampleProduct \= new Product();**

        **sampleProduct.setId("PROD-001");**

        **sampleProduct.setName("Laptop Dell XPS");**

        **sampleProduct.setStock(10);**

        **// Khởi tạo đối tượng Order mẫu**

        **OrderItem orderItem \= new OrderItem();**

        **orderItem.setProductId("PROD-001");**

        **orderItem.setQuantity(2);**

        **sampleOrder \= new Order();**

        **sampleOrder.setId("ORD-2026");**

        **sampleOrder.setCustomerId("CUST-999");**

        **sampleOrder.setTotalAmount(3000.0);**

        **sampleOrder.setItems(List.of(orderItem));**

    **}**

    **@Test**

    **@DisplayName("Ném PaymentFailedException và ngừng lưu đơn hàng khi cổng thanh toán báo lỗi")**

    **void shouldThrowPaymentFailedExceptionAndRollbackWhenPaymentFails() {**

        **// Given (Giả lập hành vi của các thành phần phụ thuộc)**

        **when(inventoryRepository.findById("PROD-001")).thenReturn(Optional.of(sampleProduct));**

        

        **// Giả lập: Việc trừ kho chạy tốt và lưu lại thông tin sản phẩm mới**

        **when(inventoryRepository.save(any(Product.class))).thenReturn(sampleProduct);**

        

        **// Giả lập lỗi: Cổng thanh toán ném ra RuntimeException khi bị gọi điện tích hợp**

        **doThrow(new RuntimeException("Kết nối tới Gateway bị ngắt kết nối giữa chừng (Timeout)"))**

                **.when(paymentGateway).charge(eq("CUST-999"), eq(3000.0));**

        **// When & Then (Thực thi hành động và kiểm tra kết quả kỳ vọng)**

        **PaymentFailedException exception \= assertThrows(PaymentFailedException.class, () \-\> {**

            **orderPlacementService.placeOrder(sampleOrder);**

        **});**

        **// Kiểm tra xem Exception bắn ra có chứa thông điệp chuẩn xác và nguyên nhân gốc rễ hay không**

        **assertTrue(exception.getMessage().contains("Giao dịch thanh toán thất bại"));**

        **assertEquals("Kết nối tới Gateway bị ngắt kết nối giữa chừng (Timeout)", exception.getCause().getMessage());**

        **// Kiểm tra tính Fail-Fast & Rollback: Đơn hàng hoàn toàn không được lưu xuống DB**

        **verify(orderRepository, never()).save(any(Order.class));**

        

        **// Đảm bảo các tiến trình xác thực kho vẫn diễn ra trước khi lỗi thanh toán nổ ra**

        **verify(inventoryRepository, times(1)).findById("PROD-001");**

        **verify(inventoryRepository, times(1)).save(any(Product.class));**

    **}**