## BÀI 3: Đọc hiểu & Dò lỗi qua Prompt — Tái cấu trúc/Tối ưu mã nguồn cũ

## 1. Phân tích lỗi vi phạm Clean Code của mã nguồn ban đầu

Đoạn mã ban đầu trong lớp `ReportGenerator` có nhiều vấn đề nghiêm trọng về Clean Code và khả năng bảo trì.

Thứ nhất, tên phương thức và biến không rõ nghĩa. Phương thức `gen(String f, String out)` dùng tên quá ngắn, không thể hiện rõ chức năng. Các biến như `r`, `l`, `t`, `p`, `w` làm code khó đọc và khó bảo trì.

Thứ hai, class vi phạm nguyên tắc **SRP — Single Responsibility Principle**. Một phương thức duy nhất đang làm quá nhiều việc: đọc file, phân tích dữ liệu, kiểm tra trạng thái đơn hàng, tính tổng tiền, lưu danh sách ID, ghi file output và in thông báo ra console.

Thứ ba, code thiếu xử lý lỗi an toàn. Nếu dòng dữ liệu bị thiếu cột, lệnh `p[2]` có thể gây `ArrayIndexOutOfBoundsException`. Nếu số tiền không đúng định dạng, `Double.parseDouble(p[1])` có thể gây `NumberFormatException`. Nếu file lỗi, chương trình ném `Exception` chung chung, khó debug.

Thứ tư, code chưa quản lý tài nguyên tốt. Việc đóng `BufferedReader` và `PrintWriter` được làm thủ công bằng `close()`. Nếu lỗi xảy ra trước khi gọi `close()`, tài nguyên có thể không được giải phóng đúng cách. Cách tốt hơn là dùng `try-with-resources`.

Thứ năm, code có các giá trị hardcode như `"COMPLETED"`, `100`, `"Total: "` và `"Order ID: "`. Những giá trị này nên được đưa ra cấu hình hoặc truyền qua tham số để dễ thay đổi.

Thứ sáu, code dùng `System.out.println()` để ghi thông báo. Trong dự án doanh nghiệp, nên dùng logging framework như SLF4J để ghi log theo mức độ `info`, `warn`, `error`.

---

## 2. Chuỗi Prompt Cải tiến đầu ra nâng cao — Refinement Chain 3 vòng

## Vòng 1 — Robustness

```text
[Role]
Bạn là một Senior Java Developer chuyên xử lý lỗi runtime và tăng độ bền vững cho mã nguồn Java.

[Goal]
Hãy cải tiến đoạn code ReportGenerator để chương trình không bị sập khi gặp dữ liệu file lỗi.

[Context]
Đây là class Java cũ dùng để đọc file đơn hàng, tính tổng tiền các đơn hàng COMPLETED có amount > 100, sau đó ghi báo cáo ra file. Tuy nhiên code hiện tại dễ bị lỗi khi gặp dòng rỗng, thiếu cột, amount sai định dạng hoặc lỗi đọc/ghi file.

[Input Code]
Dán mã nguồn ReportGenerator hiện tại vào đây.

[Requirements]
- Bổ sung kiểm tra null và chuỗi rỗng cho đường dẫn input/output.
- Bỏ qua dòng trống.
- Kiểm tra đủ số cột trước khi truy cập p[0], p[1], p[2].
- Bắt NumberFormatException khi amount không thể chuyển sang số.
- Bắt và xử lý IOException rõ ràng.
- Dùng try-with-resources để tự động đóng file.
- Không làm sập toàn bộ luồng xử lý khi chỉ có một dòng dữ liệu lỗi.
- Giữ nguyên chức năng nghiệp vụ hiện tại: chỉ tính đơn hàng có status = COMPLETED và amount > 100.

[Output Format]
1. Giải thích lỗi tiềm ẩn trong code cũ.
2. Viết lại code Java đã tăng Robustness.
3. Giải thích vì sao code mới an toàn hơn.
```

## Vòng 2 — Clean Code & SRP

```text
[Role]
Bạn là một Java Tech Lead có kinh nghiệm refactor mã nguồn theo Clean Code và nguyên tắc SRP.

[Goal]
Hãy refactor phiên bản code đã cải tiến ở vòng 1 để loại bỏ tình trạng một phương thức làm quá nhiều việc.

[Context]
ReportGenerator hiện đang vừa đọc file, vừa xử lý dữ liệu, vừa tính toán tổng tiền, vừa ghi file báo cáo. Điều này vi phạm Single Responsibility Principle.

[Requirements]
- Tách logic đọc file thành phương thức hoặc lớp riêng.
- Tách logic xử lý/tính toán báo cáo thành phương thức hoặc lớp riêng.
- Tách logic ghi file báo cáo thành phương thức hoặc lớp riêng.
- Đổi tên biến rõ nghĩa theo chuẩn camelCase.
- Tránh tên viết tắt như f, out, r, l, p, t, temp.
- Giữ nguyên nghiệp vụ: đọc đơn hàng, lọc đơn COMPLETED, amount > 100, tính tổng và ghi danh sách Order ID.
- Có thể giữ phương thức public cũ để đảm bảo tương thích, nhưng bên trong nên gọi sang phương thức mới rõ nghĩa hơn.

[Output Format]
1. Chỉ ra phần nào vi phạm SRP.
2. Đề xuất cấu trúc refactor.
3. Sinh mã nguồn Java sau refactor.
4. Giải thích vì sao code mới dễ bảo trì hơn.
```

## Vòng 3 — Logging & Context Tuning

```text
[Role]
Bạn là một Senior Java Developer đang chuẩn hóa mã nguồn cũ theo tiêu chuẩn doanh nghiệp Spring Boot.

[Goal]
Hãy tiếp tục tối ưu phiên bản code ở vòng 2 bằng cách bổ sung logging chuyên nghiệp và loại bỏ hardcode.

[Context]
Code đã được tách trách nhiệm rõ hơn, nhưng vẫn cần thay System.out.println bằng logging framework và trích xuất các giá trị hardcode ra ngoài.

[Requirements]
- Sử dụng Lombok và annotation @Slf4j để ghi log.
- Thay System.out.println bằng log.info(), log.warn(), log.error().
- Trích xuất các giá trị hardcode như:
  - Status cần lọc: COMPLETED
  - Ngưỡng amount: 100
  - Nhãn in báo cáo: Total, Order ID
- Các giá trị này nên được đưa vào class cấu hình hoặc truyền động qua constructor/tham số.
- Không phá vỡ luồng xử lý hiện tại.
- Code cuối cùng phải sạch, dễ đọc, dễ test và phù hợp chuẩn doanh nghiệp.
- Nếu có dòng dữ liệu lỗi, hãy log cảnh báo và bỏ qua dòng đó thay vì làm sập toàn bộ chương trình.

[Output Format]
1. Giải thích cải tiến logging và cấu hình.
2. Sinh mã nguồn Java hoàn chỉnh sau tối ưu.
3. Giải thích vì sao phiên bản cuối cùng đạt chuẩn Clean Code hơn.
```

---

## 3. Mã nguồn Java hoàn chỉnh sau tối ưu

```java
import lombok.extern.slf4j.Slf4j;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.math.BigDecimal;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class ReportGenerator {

    private final ReportConfig reportConfig;
    private final OrderFileReader orderFileReader;
    private final OrderReportProcessor orderReportProcessor;
    private final ReportFileWriter reportFileWriter;

    public ReportGenerator() {
        this(new ReportConfig(
                "COMPLETED",
                new BigDecimal("100"),
                "Total: ",
                "Order ID: "
        ));
    }

    public ReportGenerator(ReportConfig reportConfig) {
        this.reportConfig = reportConfig;
        this.orderFileReader = new OrderFileReader();
        this.orderReportProcessor = new OrderReportProcessor(reportConfig);
        this.reportFileWriter = new ReportFileWriter();
    }

    // Giữ lại phương thức cũ để tránh phá vỡ code đang gọi từ hệ thống cũ
    public void gen(String inputFile, String outputFile) {
        if (inputFile == null || inputFile.isBlank()) {
            throw new ReportGenerationException("Input file path must not be null or blank");
        }

        if (outputFile == null || outputFile.isBlank()) {
            throw new ReportGenerationException("Output file path must not be null or blank");
        }

        generateReport(Path.of(inputFile), Path.of(outputFile));
    }

    public void generateReport(Path inputPath, Path outputPath) {
        validatePath(inputPath, "Input path");
        validatePath(outputPath, "Output path");

        try {
            log.info("Starting report generation. Input file: {}", inputPath);

            List<OrderRecord> orderRecords = orderFileReader.readOrders(inputPath);
            ReportSummary reportSummary = orderReportProcessor.generateSummary(orderRecords);
            reportFileWriter.writeReport(outputPath, reportSummary, reportConfig);

            log.info("Report generated successfully. Output file: {}", outputPath);
        } catch (IOException exception) {
            log.error("Failed to generate report from input file: {}", inputPath, exception);
            throw new ReportGenerationException("Failed to generate report", exception);
        }
    }

    private void validatePath(Path path, String fieldName) {
        if (path == null) {
            throw new ReportGenerationException(fieldName + " must not be null");
        }
    }

    private static class OrderFileReader {

        public List<OrderRecord> readOrders(Path inputPath) throws IOException {
            List<OrderRecord> orderRecords = new ArrayList<>();

            try (BufferedReader reader = Files.newBufferedReader(inputPath)) {
                String line;
                int lineNumber = 0;

                while ((line = reader.readLine()) != null) {
                    lineNumber++;

                    if (line.isBlank()) {
                        log.warn("Skipping blank line at line {}", lineNumber);
                        continue;
                    }

                    String[] columns = line.split(",");

                    if (columns.length < 3) {
                        log.warn("Skipping invalid line {} because it has fewer than 3 columns: {}",
                                lineNumber, line);
                        continue;
                    }

                    String orderId = columns[0].trim();
                    String amountText = columns[1].trim();
                    String status = columns[2].trim();

                    if (orderId.isBlank()) {
                        log.warn("Skipping line {} because order id is blank", lineNumber);
                        continue;
                    }

                    try {
                        BigDecimal amount = new BigDecimal(amountText);
                        orderRecords.add(new OrderRecord(orderId, amount, status));
                    } catch (NumberFormatException exception) {
                        log.warn("Skipping line {} because amount is invalid: {}",
                                lineNumber, amountText);
                    }
                }
            }

            return orderRecords;
        }
    }

    private static class OrderReportProcessor {

        private final ReportConfig reportConfig;

        public OrderReportProcessor(ReportConfig reportConfig) {
            this.reportConfig = reportConfig;
        }

        public ReportSummary generateSummary(List<OrderRecord> orderRecords) {
            BigDecimal totalAmount = BigDecimal.ZERO;
            List<String> completedOrderIds = new ArrayList<>();

            if (orderRecords == null || orderRecords.isEmpty()) {
                log.warn("Order record list is null or empty");
                return new ReportSummary(totalAmount, completedOrderIds);
            }

            for (OrderRecord orderRecord : orderRecords) {
                if (isQualifiedOrder(orderRecord)) {
                    totalAmount = totalAmount.add(orderRecord.amount());
                    completedOrderIds.add(orderRecord.orderId());
                }
            }

            return new ReportSummary(totalAmount, completedOrderIds);
        }

        private boolean isQualifiedOrder(OrderRecord orderRecord) {
            if (orderRecord == null) {
                return false;
            }

            boolean hasTargetStatus = reportConfig.targetStatus()
                    .equalsIgnoreCase(orderRecord.status());

            boolean hasAmountGreaterThanMinimum = orderRecord.amount()
                    .compareTo(reportConfig.minimumAmount()) > 0;

            return hasTargetStatus && hasAmountGreaterThanMinimum;
        }
    }

    private static class ReportFileWriter {

        public void writeReport(
                Path outputPath,
                ReportSummary reportSummary,
                ReportConfig reportConfig
        ) throws IOException {

            Path parentDirectory = outputPath.getParent();

            if (parentDirectory != null) {
                Files.createDirectories(parentDirectory);
            }

            try (BufferedWriter writer = Files.newBufferedWriter(outputPath)) {
                writer.write(reportConfig.totalLabel()
                        + reportSummary.totalAmount().toPlainString());
                writer.newLine();

                for (String orderId : reportSummary.orderIds()) {
                    writer.write(reportConfig.orderIdLabel() + orderId);
                    writer.newLine();
                }
            }
        }
    }

    private record OrderRecord(
            String orderId,
            BigDecimal amount,
            String status
    ) {
    }

    private record ReportSummary(
            BigDecimal totalAmount,
            List<String> orderIds
    ) {
    }

    private record ReportConfig(
            String targetStatus,
            BigDecimal minimumAmount,
            String totalLabel,
            String orderIdLabel
    ) {
        public ReportConfig {
            if (targetStatus == null || targetStatus.isBlank()) {
                throw new IllegalArgumentException("Target status must not be null or blank");
            }

            if (minimumAmount == null || minimumAmount.compareTo(BigDecimal.ZERO) < 0) {
                throw new IllegalArgumentException("Minimum amount must not be null or negative");
            }

            if (totalLabel == null || totalLabel.isBlank()) {
                throw new IllegalArgumentException("Total label must not be null or blank");
            }

            if (orderIdLabel == null || orderIdLabel.isBlank()) {
                throw new IllegalArgumentException("Order id label must not be null or blank");
            }
        }
    }

    public static class ReportGenerationException extends RuntimeException {

        public ReportGenerationException(String message) {
            super(message);
        }

        public ReportGenerationException(String message, Throwable cause) {
            super(message, cause);
        }
    }
}
```

## 4. Kết luận

Chuỗi prompt 3 vòng giúp AI cải tiến mã nguồn có kiểm soát thay vì sửa code một lần quá rộng và dễ sai. Vòng 1 tập trung vào độ bền vững, vòng 2 tập trung vào Clean Code và SRP, vòng 3 tập trung vào logging và khả năng cấu hình. Nhờ đó, mã nguồn cuối cùng rõ nghĩa hơn, an toàn hơn, dễ bảo trì hơn và phù hợp hơn với tiêu chuẩn doanh nghiệp.
