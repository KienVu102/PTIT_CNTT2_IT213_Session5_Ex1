# BÀI 1: Phân tích và lựa chọn thiết kế Metadata Description cho Tool trong Spring AI

## Phương án lựa chọn

**Phương án B – Mô tả chi tiết và tường minh.**

## Phân tích phương án chọn

### 1. Phù hợp với cơ chế Function Calling của Spring AI

Khi một công cụ được đăng ký trong Spring AI, mô hình LLM không trực tiếp nhìn thấy hoặc thực thi mã Java bên trong. Thay vào đó, mô hình nhận được thông tin mô tả công cụ, thường bao gồm:

- Tên công cụ (`name`);
- Mô tả công cụ (`description`);
- Cấu trúc tham số đầu vào dưới dạng JSON Schema (`inputSchema`).

Dựa trên yêu cầu của người dùng cùng các thông tin trên, LLM sẽ quyết định:

1. Có cần gọi công cụ hay không;
2. Nên gọi công cụ nào;
3. Cần truyền những tham số nào;
4. Giá trị của từng tham số là gì.

Sau khi LLM tạo yêu cầu gọi Tool, Spring AI mới ánh xạ tên Tool, chuyển đổi các đối số sang kiểu dữ liệu Java và thực thi phương thức tương ứng.

Vì vậy, phần mô tả Tool phải trình bày rõ mục đích nghiệp vụ, thời điểm sử dụng và dữ liệu cần thiết. Phương án B đáp ứng tốt nhất các yêu cầu này.

### 2. Phân biệt rõ mục đích của hai công cụ

Phương án B tạo ra ranh giới rõ ràng giữa hai Tool:

| Tool | Mục đích | Dữ liệu đầu vào | Kết quả |
| --- | --- | --- | --- |
| `getRoomAvailability` | Kiểm tra một loại phòng có còn trống trong khoảng thời gian yêu cầu hay không | `checkInDate`, `checkOutDate`, `roomType` | Trạng thái phòng và đơn giá mỗi đêm |
| `calculateTotalPrice` | Tính tổng chi phí lưu trú sau khi đã xác định loại phòng và số đêm | `roomType`, `numberOfDays` | Tổng chi phí lưu trú |

Ví dụ, nếu người dùng hỏi:

> “Khách sạn còn phòng Deluxe từ ngày 20/08 đến ngày 23/08 không?”

LLM có đủ cơ sở để chọn Tool `getRoomAvailability`.

Ngược lại, nếu người dùng hỏi:

> “Phòng Deluxe ở 3 đêm hết bao nhiêu tiền?”

LLM có thể xác định Tool phù hợp là `calculateTotalPrice`.

Như vậy, mô tả trong Phương án B không chỉ nói chung chung về “phòng” hoặc “giá”, mà chỉ rõ ý định nghiệp vụ riêng của từng công cụ. Điều này làm giảm khả năng LLM gọi nhầm Tool.

### 3. Hỗ trợ LLM trích xuất đúng tham số

Mô tả của `getRoomAvailability` chỉ rõ ba tham số:

- `checkInDate`: ngày nhận phòng;
- `checkOutDate`: ngày trả phòng;
- `roomType`: loại phòng.

Ngoài ra, mô tả còn cung cấp:

- Định dạng ngày là `yyyy-MM-dd`;
- Ví dụ loại phòng như `Deluxe`, `Standard`;
- Kết quả trả về gồm trạng thái phòng và đơn giá mỗi đêm.

Nhờ đó, LLM có thể chuyển yêu cầu bằng ngôn ngữ tự nhiên thành dữ liệu có cấu trúc, ví dụ:

```json
{
  "checkInDate": "2026-08-20",
  "checkOutDate": "2026-08-23",
  "roomType": "Deluxe"
}
```

Đối với `calculateTotalPrice`, mô tả cũng chỉ rõ:

- `roomType` là loại phòng;
- `numberOfDays` là thời gian lưu trú;
- `numberOfDays` phải lớn hơn `0`.

Thông tin này giúp LLM nhận biết khi nào đã đủ dữ liệu để gọi Tool. Nếu người dùng chưa cung cấp số ngày lưu trú hoặc loại phòng, mô hình có cơ sở để hỏi lại thay vì tự suy đoán.

### 4. Mô tả thể hiện được trình tự nghiệp vụ

Mô tả của `calculateTotalPrice` cho biết Tool này chỉ nên được gọi sau khi đã xác định loại phòng và số ngày lưu trú.

Điều đó giúp LLM hình thành trình tự xử lý hợp lý:

1. Thu thập ngày nhận phòng, ngày trả phòng và loại phòng;
2. Gọi `getRoomAvailability` để kiểm tra phòng;
3. Xác định số đêm lưu trú;
4. Gọi `calculateTotalPrice` để tính tổng chi phí;
5. Trả kết quả cho khách hàng.

Đây là ưu điểm quan trọng vì hai Tool có quan hệ trong cùng một quy trình đặt phòng nhưng đảm nhiệm hai nhiệm vụ khác nhau.

Tuy nhiên, câu “chỉ được gọi sau khi...” trong description chỉ là hướng dẫn dành cho LLM, không phải quy tắc bắt buộc ở mức chương trình. LLM vẫn có thể gọi Tool sai hoặc truyền dữ liệu không hợp lệ. Vì vậy, ứng dụng vẫn phải kiểm tra điều kiện ở phía Java.

### 5. Phương án B tốt nhất nhưng vẫn cần hoàn thiện

Phương án B là lựa chọn tốt nhất trong ba phương án, nhưng chưa phải thiết kế hoàn hảo cho môi trường thực tế.

Mô tả ở cấp Tool nên được kết hợp với mô tả ở cấp từng tham số bằng `@ToolParam`, `@Schema` hoặc các annotation Jackson phù hợp.

Ví dụ:

```java
@Tool(
    description = "Tính tổng chi phí lưu trú khi đã biết loại phòng và số đêm. "
        + "Không sử dụng công cụ này để kiểm tra phòng trống."
)
public double calculateTotalPrice(
        @ToolParam(
            description = "Loại phòng, ví dụ: Standard hoặc Deluxe"
        )
        String roomType,

        @ToolParam(
            description = "Số đêm lưu trú, phải là số nguyên lớn hơn 0"
        )
        int numberOfDays) {

    // Kiểm tra dữ liệu và tính tổng giá
}
```

Đối với `RoomCheckRequest`, có thể mô tả trực tiếp từng thuộc tính:

```java
public record RoomCheckRequest(
        @ToolParam(
            description = "Ngày nhận phòng theo định dạng yyyy-MM-dd"
        )
        String checkInDate,

        @ToolParam(
            description = "Ngày trả phòng theo định dạng yyyy-MM-dd "
                + "và phải sau checkInDate"
        )
        String checkOutDate,

        @ToolParam(
            description = "Loại phòng thuộc danh sách hệ thống hỗ trợ"
        )
        String roomType) {
}
```

Ứng dụng cũng cần kiểm tra các điều kiện nghiệp vụ ở phía backend, chẳng hạn:

- `checkOutDate` phải sau `checkInDate`;
- `numberOfDays` phải lớn hơn `0`;
- `roomType` phải thuộc danh sách loại phòng hợp lệ;
- Không được xác nhận đặt phòng nếu phòng đã hết;
- Không được tin tưởng tuyệt đối dữ liệu do LLM tạo ra;
- Nên dùng `BigDecimal` thay cho `double` để tính tiền, tránh sai số số thực;
- Nên gọi `numberOfDays` là `numberOfNights` để thể hiện chính xác nghiệp vụ khách sạn.

JSON Schema có thể kiểm soát cấu trúc, kiểu dữ liệu và trạng thái bắt buộc của tham số. Tuy nhiên, description và schema không thể thay thế hoàn toàn Bean Validation hoặc việc kiểm tra quy tắc nghiệp vụ trong service.

## Phân tích các phương án loại trừ

### Phương án A – Mô tả quá tối giản

#### Nhược điểm

Mô tả của `getRoomAvailability` chỉ là:

> “Check phòng trống khách sạn”

Mô tả này chỉ thể hiện mục đích rất tổng quát, không cho LLM biết:

- Kiểm tra phòng theo khoảng thời gian nào;
- Cần ngày nhận phòng và ngày trả phòng;
- Có cần xác định loại phòng hay không;
- Ngày phải có định dạng nào;
- Tool sẽ trả về những thông tin gì.

Tương tự, mô tả của `calculateTotalPrice` chỉ là:

> “Tính toán giá tiền phòng”

Mô tả này không làm rõ:

- Tính đơn giá hay tổng giá;
- Tính theo số ngày, số đêm, số phòng hay số khách;
- Cần những tham số nào;
- `numberOfDays` phải đáp ứng điều kiện gì;
- Tool có dùng để kiểm tra phòng trống hay không.

#### Rủi ro cụ thể

- LLM có thể gọi nhầm `calculateTotalPrice` khi người dùng chỉ muốn kiểm tra phòng trống vì cả hai Tool đều liên quan đến phòng khách sạn.
- LLM có thể bỏ sót tham số hoặc tự suy đoán giá trị.
- Khi người dùng chưa cung cấp loại phòng, mô hình có thể tự chọn `Standard` thay vì hỏi lại.
- LLM có thể truyền ngày sai định dạng, chẳng hạn `20/08/2026` thay vì `2026-08-20`.
- Mô hình có thể hiểu `numberOfDays` là số ngày theo lịch, trong khi nghiệp vụ khách sạn thường tính theo số đêm.
- Kết quả gọi Tool phụ thuộc quá nhiều vào tên phương thức và khả năng suy luận của từng model.

Spring AI có thể tự động tạo JSON Schema từ chữ ký phương thức hoặc lớp dữ liệu đầu vào. Tuy nhiên, schema chủ yếu thể hiện tên trường, kiểu dữ liệu và trường bắt buộc.

Nếu không có mô tả chi tiết, schema không truyền đạt đầy đủ định dạng ngày, miền giá trị và ý nghĩa nghiệp vụ. Vì vậy, tên tham số đúng không thể bù hoàn toàn cho description quá sơ sài.

### Phương án C – Mô tả thiên về kỹ thuật nội bộ

#### Nhược điểm

Mô tả của `getRoomAvailability` tập trung vào:

- Class `BookingService`;
- Bảng `room_status`;
- MySQL;
- JPA;
- Thao tác đếm bản ghi.

Đây là các chi tiết triển khai nội bộ. Chúng không giúp LLM hiểu rõ hơn khi nào người dùng cần kiểm tra phòng trống.

LLM cần biết Tool giải quyết nhu cầu nghiệp vụ nào, cần dữ liệu nào và trả về kết quả gì. Mô hình không cần biết dữ liệu được lấy từ MySQL, API bên ngoài, bộ nhớ đệm hay một hệ thống khác.

Mô tả của `calculateTotalPrice` cũng chủ yếu lặp lại chữ ký Java:

- Nhận `String roomType`;
- Nhận `int numberOfDays`;
- Trả về `double`;
- Thực hiện phép nhân.

Những thông tin này phần lớn đã được thể hiện trong JSON Schema và kiểu trả về. Mô tả không bổ sung đủ ngữ cảnh nghiệp vụ cho LLM.

#### Rủi ro cụ thể

- LLM nhận được nhiều từ khóa kỹ thuật nhưng thiếu tín hiệu nghiệp vụ.
- Cụm “đếm số bản ghi” có thể khiến mô hình hiểu rằng kết quả Tool là số lượng bản ghi, trong khi nghiệp vụ cần trạng thái phòng và đơn giá mỗi đêm.
- Mô tả làm lộ các chi tiết nội bộ như tên class, tên bảng, loại cơ sở dữ liệu và công nghệ truy cập dữ liệu.
- Metadata bị phụ thuộc chặt vào cách triển khai.
- Nếu hệ thống thay MySQL bằng PostgreSQL, thay JPA bằng công nghệ khác hoặc đổi tên bảng, description sẽ trở nên lỗi thời dù chức năng nghiệp vụ không thay đổi.
- Việc lặp lại các kiểu `String`, `int` và `double` ít mang lại giá trị vì JSON Schema đã cung cấp thông tin về kiểu dữ liệu.
- Mô tả chưa giải thích `roomType` hợp lệ gồm những giá trị nào hoặc phải xử lý thế nào khi số ngày không hợp lệ.

Do đó, Phương án C không hỗ trợ tốt cho việc lựa chọn Tool và trích xuất tham số, dù mô tả có vẻ chi tiết hơn Phương án A.

## Kết luận

**Phương án B là lựa chọn tối ưu nhất** vì mô tả tập trung vào mục đích nghiệp vụ, chỉ rõ tham số, định dạng dữ liệu, điều kiện sử dụng và kết quả của từng Tool.

Nhờ đó, LLM có nhiều khả năng:

- Chọn đúng `getRoomAvailability` khi cần kiểm tra phòng;
- Chọn đúng `calculateTotalPrice` khi cần tính tổng giá;
- Trích xuất đúng các tham số;
- Hỏi lại người dùng khi thiếu dữ liệu;
- Thực hiện các Tool theo đúng trình tự nghiệp vụ.

Phương án A bị loại vì mô tả quá ngắn và mơ hồ. Phương án C bị loại vì tập trung vào chi tiết kỹ thuật nội bộ thay vì mục đích nghiệp vụ.

Tuy nhiên, metadata chỉ giúp tăng xác suất LLM gọi đúng Tool, không bảo đảm tuyệt đối. Một thiết kế hoàn chỉnh cần kết hợp:

- Tên Tool rõ ràng và không trùng nhau;
- Description thể hiện đúng mục đích và thời điểm sử dụng;
- JSON Schema chính xác;
- Mô tả riêng cho từng tham số;
- Đánh dấu đúng tham số bắt buộc và tùy chọn;
- Validation ở phía ứng dụng;
- Kiểm tra các quy tắc nghiệp vụ;
- Kiểm thử với nhiều cách diễn đạt khác nhau của người dùng.

> **Lưu ý về phiên bản:** Ví dụ trong đề sử dụng `@Bean` kết hợp với `@Description` cho `Function`, phù hợp với cách đăng ký ở một số phiên bản Spring AI trước đây. Với các phiên bản mới, đội phát triển cần kiểm tra tài liệu của phiên bản đang sử dụng và có thể ưu tiên `@Tool`, `FunctionToolCallback` hoặc `ToolCallback`. Dù API đăng ký khác nhau, nguyên tắc thiết kế metadata vẫn giống nhau: LLM dựa vào tên, mô tả và input schema để lựa chọn Tool và tạo các đối số đầu vào.
