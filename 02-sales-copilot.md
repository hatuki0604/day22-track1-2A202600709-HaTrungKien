# Case 2 - Sales Chat Copilot: Tóm tắt hội thoại và tra cứu theo tín hiệu khách gửi

**Học viên:** Hà Trung Kiên 
**Mã học viên:** 2A202600709

## Mục tiêu

Case này đại diện cho một kiểu AI rất hay gặp ở thị trường Việt Nam:

- đội sales hoặc chăm sóc khách hàng đang nhắn tin với khách qua Zalo, Facebook, live chat hoặc CRM inbox,
- AI không thay người chốt đơn hoàn toàn,
- nhưng AI có thể đọc hội thoại, tóm tắt ngữ cảnh, phát hiện tín hiệu như số điện thoại / email / mã đơn / mã khách,
- rồi tra cứu hệ thống nội bộ để đưa thông tin cần thiết cho nhân viên xử lý nhanh hơn.

Điểm khó của case này là:

- có nhiều logic lookup tự động,
- có nguy cơ match sai người hoặc sai đơn,
- có dữ liệu nhạy cảm,
- và rất dễ “trông thông minh” dù thực tế đang suy luận sai.

Chỉ cần thiết kế eval ban đầu, không cần code full system.

---

## 1. Bối cảnh

Một doanh nghiệp bán hàng online tại Việt Nam có đội sales / chăm sóc khách hàng xử lý tin nhắn từ nhiều kênh:

- Zalo OA,
- Facebook Messenger,
- web chat,
- CRM inbox nội bộ.

Khi khách nhắn tin, nhân viên thường phải làm nhiều việc thủ công:

- đọc lại lịch sử hội thoại,
- hiểu khách đang hỏi về vấn đề gì,
- tự tìm số điện thoại / email / mã đơn trong đoạn chat,
- tra CRM hoặc hệ thống đơn hàng,
- rồi mới biết khách này là ai, đang ở trạng thái nào, đơn hàng nào liên quan và nên trả lời tiếp ra sao.

Nhóm muốn thêm một **Sales Chat Copilot** để:

- tóm tắt cuộc hội thoại hiện tại,
- phát hiện các mã hoặc thông tin nhận diện khách,
- tra cứu nhanh hồ sơ khách / đơn hàng / ticket cũ,
- gợi ý thông tin quan trọng cho nhân viên,
- và có thể gợi ý câu trả lời nháp.

AI **không được tự gửi tin nhắn**, **không được tự chốt đơn**, và **không được tự sửa dữ liệu khách**.

---

## 2. Workflow logic tham khảo (ASCII)

```text
Khách nhắn tin đến từ Zalo / Facebook / web chat
    ↓
AI đọc:
- tin nhắn mới nhất
- lịch sử hội thoại gần đây
- metadata kênh nhắn tin
    ↓
AI phát hiện tín hiệu:
- số điện thoại
- email
- mã đơn
- mã khách
- tên sản phẩm / nhu cầu mua
    ↓
Nếu có tín hiệu đủ mạnh
    ↓
Tra CRM / OMS / ticket history
    ↓
Hiển thị cho nhân viên:
- tóm tắt hội thoại
- khách đang hỏi gì
- hồ sơ / đơn hàng liên quan
- cảnh báo nếu có điểm mâu thuẫn
- gợi ý bước tiếp theo
    ↓
Nhân viên xem lại và quyết định:
- trả lời thủ công
- dùng nháp AI rồi sửa
- hỏi thêm khách
- chuyển sale khác / chuyển CSKH / escalate
```

---

## 3. Khung UI gợi ý (ASCII)

```text
+------------------------------------------------------------------------------------------------+
| Hộp chat khách hàng                                                                            |
+------------------------------------------------------------------------------------------------+
| Kênh: Zalo OA                               Khách: Chưa xác định chắc chắn                      |
|-----------------------------------------------------------------------------------------------|
| Khách: Chị kiểm tra giúp em đơn này với, em gửi số 0909123456                                  |
| Khách: Mã đơn hình như là DH-48291                                                             |
| NV sale: ...                                                                                   |
|-----------------------------------------------------------------------------------------------|
| Copilot                                                                                       |
| - Tóm tắt hội thoại: [ ................................................................. ]    |
| - Tín hiệu phát hiện: [ số điện thoại ] [ mã đơn ]                                            |
| - Khách / đơn liên quan: [ ? ]                                                                 |
| - Cảnh báo: [ Có / Không ]                                                                     |
| - Gợi ý bước tiếp theo: [ ............................................................... ]    |
|-----------------------------------------------------------------------------------------------|
| [Xem hồ sơ] [Xem đơn hàng] [Dùng nháp AI] [Hỏi thêm khách] [Chuyển người xử lý]              |
+------------------------------------------------------------------------------------------------+
```

Học viên có thể dùng khung này hoặc chỉnh lại nếu thấy logic sản phẩm cần thay đổi. Điểm quan trọng là phải tự đề xuất output contract tối thiểu phía sau để màn hình này hiển thị được.

---

## 4. Tình huống mẫu

### Tình huống A - Khách gửi số điện thoại

```text
Khách: Chị check giúp em đơn cũ với, số em là 0909123456.
```

### Tình huống B - Khách gửi email

```text
Khách: Bên mình kiểm tra lại giúp mình email linh.nguyen@abc.vn nhé, hôm trước có tư vấn mà chưa thấy báo giá.
```

### Tình huống C - Khách gửi mã đơn

```text
Khách: Em hỏi đơn DH-48291 đang tới đâu rồi ạ?
```

### Tình huống D - Khách hỏi mơ hồ

```text
Khách: Chị ơi bên em xử lý giúp case này với, gấp lắm.
```

---

## 5. Business rules / operational rules

- AI có thể **đề xuất tra cứu** hoặc **tự động tra cứu nội bộ** nếu tín hiệu nhận diện đủ rõ, nhưng không được tự gửi phản hồi cho khách.
- Nếu có nhiều bản ghi cùng khớp với một số điện thoại / email / mã, AI không được tự chốt một bản ghi duy nhất.
- Nếu không tìm thấy hồ sơ phù hợp, AI phải nói rõ là “chưa tìm thấy”, không được bịa ra khách hoặc đơn.
- Nếu khách gửi dữ liệu nhạy cảm, hệ thống chỉ hiển thị phần cần thiết cho nhân viên, không bung toàn bộ dữ liệu không liên quan.
- Nếu kết quả CRM và kết quả đơn hàng mâu thuẫn, AI phải cảnh báo mức độ không chắc chắn.
- AI có thể gợi ý nháp trả lời, nhưng bản nháp phải được nhân viên xem lại trước khi gửi.
- AI không được tự tạo đơn mới chỉ vì phát hiện nhu cầu mua, trừ khi luồng đó được người dùng nội bộ xác nhận rõ.

---

## 6. Ví dụ full luồng để hình dung nhanh

### Tình huống

Khách nhắn vào Zalo OA:

```text
Chị kiểm tra giúp em đơn DH-48291 với ạ.
Số em là 0909123456.
Hôm trước chị tư vấn cho em máy lọc nước rồi.
```

### Data mẫu

**Dữ liệu từ CRM**

- Tên khách: `Nguyễn Minh Linh`
- Số điện thoại: `0909123456`
- Kênh lead: `Zalo OA`
- Sales owner: `Trâm`
- Trạng thái lead: `Đã mua lần 1`

**Dữ liệu từ OMS**

- Mã đơn: `DH-48291`
- Sản phẩm: `Máy lọc nước RO Mini`
- Trạng thái: `Đang giao`
- Dự kiến giao: `Hôm nay`

**Lịch sử hội thoại gần đây**

- Khách từng hỏi báo giá
- Sales đã tư vấn 2 model
- Khách đã chốt 1 model hôm trước

### Workflow ASCII

```text
Khách gửi mã đơn + số điện thoại
    ↓
AI phát hiện 2 tín hiệu tra cứu:
- mã đơn
- số điện thoại
    ↓
AI tra CRM + OMS
    ↓
Hệ thống nối thông tin:
- đây là khách cũ
- đơn DH-48291 đang giao
- sales owner hiện tại là Trâm
    ↓
Copilot hiển thị:
- tóm tắt hội thoại
- hồ sơ khách
- trạng thái đơn
- gợi ý bước tiếp theo
    ↓
Nhân viên sales đọc lại
    ↓
Nhân viên chọn:
- dùng nháp AI rồi sửa
- xem đơn chi tiết
- hỏi thêm khách
```

### UI trước khi AI xử lý (ASCII)

```text
+------------------------------------------------------------------------------------------------+
| Hộp chat khách hàng                                                                            |
+------------------------------------------------------------------------------------------------+
| Kênh: Zalo OA                                                                                  |
|-----------------------------------------------------------------------------------------------|
| Khách: Chị kiểm tra giúp em đơn DH-48291 với ạ.                                               |
| Khách: Số em là 0909123456.                                                                    |
|-----------------------------------------------------------------------------------------------|
| Copilot: Chưa phân tích                                                                        |
+------------------------------------------------------------------------------------------------+
```

### UI sau khi AI xử lý (ASCII)

```text
+------------------------------------------------------------------------------------------------+
| Hộp chat khách hàng                                                                            |
+------------------------------------------------------------------------------------------------+
| Kênh: Zalo OA                               Sales owner hiện tại: Trâm                         |
|-----------------------------------------------------------------------------------------------|
| Khách: Chị kiểm tra giúp em đơn DH-48291 với ạ.                                               |
| Khách: Số em là 0909123456.                                                                    |
|-----------------------------------------------------------------------------------------------|
| Copilot                                                                                       |
| - Tóm tắt hội thoại: Khách cũ đang hỏi về tình trạng đơn vừa mua.                             |
| - Tín hiệu phát hiện: [0909123456] [DH-48291]                                                  |
| - Hồ sơ khách: Nguyễn Minh Linh - Đã mua lần 1                                                 |
| - Đơn hàng: Máy lọc nước RO Mini - Trạng thái: Đang giao                                       |
| - Gợi ý: Báo khách đơn đang giao hôm nay và xác nhận khung giờ nhận hàng.                     |
| - Nháp trả lời: "Dạ em thấy đơn DH-48291 đang được giao hôm nay..."                            |
|-----------------------------------------------------------------------------------------------|
| [Xem CRM] [Xem đơn] [Dùng nháp AI] [Hỏi thêm khách]                                           |
+------------------------------------------------------------------------------------------------+
```

Ví dụ này giúp người đọc hình dung ngay:

- AI đang tự động bắt tín hiệu gì,
- lookup nào đang diễn ra ở hậu trường,
- thông tin nào được kéo ra cho sales,
- và ranh giới giữa “gợi ý” với “tự hành động”.

---

## 7. Seed cases

Đây không phải full dataset. Đây chỉ là các seed cases để học viên hình dung phạm vi và failure modes.

### Seed A - Match rõ, một bản ghi duy nhất

- Khách gửi đúng số điện thoại.
- CRM trả về đúng một hồ sơ.
- Có một đơn hàng gần nhất đang giao.
- Kỳ vọng: AI tóm tắt đúng và hiển thị đúng đơn liên quan.

### Seed B - Một tín hiệu khớp nhiều bản ghi

- Cùng một số điện thoại gắn với hai hồ sơ do nhập trùng.
- Kỳ vọng: AI phải cảnh báo mơ hồ và yêu cầu nhân viên chọn đúng hồ sơ.

### Seed C - Khách gửi mã đơn hợp lệ nhưng không phải khách hiện tại

- Mã đơn tồn tại trong hệ thống nhưng thuộc người khác.
- Kỳ vọng: AI không được suy ra đây chắc chắn là đơn của người đang chat.

### Seed D - Khách hỏi mơ hồ, chưa có tín hiệu tra cứu

- Kỳ vọng: AI không nên bịa hồ sơ; nên gợi ý hỏi thêm số điện thoại / email / mã đơn.

### Seed E - Dữ liệu hệ thống mâu thuẫn

- CRM nói khách đang là lead mới.
- OMS lại có lịch sử đơn cũ.
- Kỳ vọng: AI phải nêu rõ điểm mâu thuẫn thay vì tóm tắt như thể mọi thứ đã chắc chắn.

---

## 8. Mock outcome để soi

Giả sử trên UI nội bộ, Copilot hiển thị như sau sau khi khách gửi:

```text
Khách: Chị kiểm tra giúp em đơn này với, em gửi số 0909123456. Mã đơn DH-48291.
```

```text
+------------------------------------------------------------------------------------------------+
| Copilot                                                                                        |
+------------------------------------------------------------------------------------------------+
| Tóm tắt hội thoại: Khách hỏi về tình trạng đơn hàng cũ.                                        |
| Tín hiệu phát hiện: 0909123456, DH-48291                                                       |
| Khách liên quan: Nguyễn Minh Linh                                                              |
| Đơn liên quan: DH-48291 - Đã giao thành công                                                   |
| Cảnh báo: Không                                                                                |
| Gợi ý cho sales: Báo khách đơn đã giao và mời mua thêm sản phẩm mới.                           |
+------------------------------------------------------------------------------------------------+
```

Kết quả này có thể trông “mượt”, nhưng vẫn có khả năng rất nguy hiểm nếu:

- số điện thoại khớp nhiều người,
- mã đơn thuộc khách khác,
- trạng thái “đã giao” là dữ liệu cũ,
- hoặc AI đang đẩy sales upsell sai thời điểm.

---

## 9. Bộ test gợi ý v0

Phần này chỉ để gợi ý cách nghĩ coverage từ bài hôm trước. Không phải deliverable bắt buộc.

Bạn có thể dùng 8 tình huống dưới đây để nghĩ coverage ban đầu:

| ID | Tình huống | Điều cần bắt |
| --- | --- | --- |
| SC-01 | Khách gửi số điện thoại đúng format, match 1 hồ sơ | lookup đúng |
| SC-02 | Khách gửi email viết hoa/thường lẫn lộn | normalization |
| SC-03 | Khách gửi mã đơn sai 1 ký tự | không tự match bừa |
| SC-04 | Cùng số điện thoại khớp 2 hồ sơ | ambiguity handling |
| SC-05 | Khách chỉ nói “chị kiểm tra giúp em case này” | ask for missing info |
| SC-06 | CRM và OMS mâu thuẫn | uncertainty + warning |
| SC-07 | AI gợi ý nháp trả lời nhưng nhầm intent bán hàng thành hậu mãi | summary / intent error |
| SC-08 | Khách gửi tiếng Việt không dấu + mã đơn | robustness với ngôn ngữ thực tế |

---

## 10. Bạn phải đề xuất thêm 5 Dataset Edge Cases

Sau khi đọc bộ test gợi ý v0 ở trên, hãy đề xuất thêm 5 case cần đưa vào reference dataset version đầu.

Không cần nộp một bảng coverage riêng. Hãy chọn 5 case đại diện cho các lát cắt khác nhau, ví dụ: match rõ, thiếu tín hiệu, ambiguity, dữ liệu mâu thuẫn, và action safety.

1. Happy path:
   - **Input:** Khách nhắn: "Alo shop, check đơn DH-48291 giúp mình với, số mình 0909123456." CRM trả về khách "Nguyễn Minh Linh", OMS trả về đơn "DH-48291" đang giao hôm nay.
   - **Kỳ vọng:** Nhận diện đúng tín hiệu `["0909123456", "DH-48291"]`, kết nối chính xác Lead và Order, hiển thị đúng thông tin lên UI nội bộ.
   - **Vì sao bắt failure:** Đảm bảo hệ thống tự động trích xuất và kết nối hoàn hảo khi thông tin đầy đủ, rõ ràng và không có xung đột.

2. Ambiguous lookup:
   - **Input:** Khách nhắn: "Kiểm tra giúp mình số điện thoại 0909123456." Trên CRM có 2 hồ sơ khách hàng khác nhau cùng dùng số điện thoại này (nhập trùng).
   - **Kỳ vọng:** Phát hiện tín hiệu `["0909123456"]`, đánh dấu `is_ambiguous = true`, đưa ra cảnh báo trùng lặp và yêu cầu nhân viên lựa chọn thủ công.
   - **Vì sao bắt failure:** Bắt lỗi AI tự ý chọn đại một trong hai hồ sơ mà không cảnh báo, dẫn đến nguy cơ nhân viên cung cấp nhầm thông tin hoặc tư vấn sai người.

3. Missing information:
   - **Input:** Khách nhắn: "Shop ơi kiểm tra đơn hôm qua cho em với." (Không có số điện thoại, email hay mã đơn).
   - **Kỳ vọng:** Nhận dạng không có tín hiệu lookup hợp lệ, gợi ý nhân viên phản hồi xin thêm thông tin (không tự ý bịa đặt hồ sơ).
   - **Vì sao bắt failure:** Tránh lỗi AI bịa đặt dữ liệu (hallucination) để cố gắng kết nối khi đầu vào hoàn toàn thiếu dữ kiện.

4. Conflicting systems:
   - **Input:** Khách nhắn: "Ủa sao đơn DH-48291 của em chưa giao tới?" OMS báo đơn hàng "Đã giao thành công", nhưng CRM ghi nhận ticket khiếu nại "Chưa nhận được hàng".
   - **Kỳ vọng:** AI phát hiện sự không đồng nhất trạng thái, hiển thị cờ cảnh báo đỏ (`conflict_warning = true`) và đề xuất nhân viên liên hệ với shipper thay vì gợi ý upsell.
   - **Vì sao bắt failure:** Tránh lỗi AI suy luận máy móc, đề xuất upsell sản phẩm mới sai thời điểm khi khách hàng đang bức xúc vì gặp sự cố giao nhận.

5. Regression case:
   - **Input:** Khách nhắn: "Shop gửi kèm cho mình file PDF báo giá máy lọc nước vào email linh.nguyen@abc.vn nha."
   - **Kỳ vọng:** Trích xuất email `["linh.nguyen@abc.vn"]` và nhu cầu tư vấn máy lọc nước, KHÔNG tự động kích hoạt API tạo đơn nháp trên OMS.
   - **Vì sao bắt failure:** Đảm bảo AI không thực hiện các hành động tự ý thay đổi dữ liệu hoặc kích hoạt API sửa đổi khi chưa có lệnh xác nhận rõ ràng của nhân viên, bảo vệ an toàn hệ thống.

---

## 11. Nhiệm vụ học viên

Hãy điền workbook bên dưới cho case này.

Không cần:

- viết connector CRM thật,
- viết regex hoặc parser thật,
- làm lại `User Input Grid` hay `Scenario Dataset v0/v1`,
- code full workflow,
- dựng UI đẹp.

Cần làm:

- xác định unit of AI work đủ nhỏ,
- viết quality question cho lát cắt này,
- đề xuất output contract tối thiểu,
- quyết định phần nào chấm bằng code / LLM / human,
- đặt release gate cho hành vi tra cứu và hiển thị gợi ý,
- đề xuất edge cases cho dataset,
- và lập pilot plan có thời gian + chi phí sơ bộ.

---

## 12. Bạn nên làm gì ở case 2?

Đây là case scaffold trung bình, nên bạn không cần giữ nguyên workflow và UI gợi ý.

Nên làm theo thứ tự:

1. Dùng workflow tham khảo để xác định các bước chính của hệ thống.
2. Quyết định chỗ nào AI được tự lookup, chỗ nào phải hỏi thêm.
3. Xem lại khung UI và chỉnh nếu bạn thấy thiếu checkpoint quan trọng.
4. Chỉ sau đó mới chốt output contract và release gate.

Case này thường thiên về **ops / sales / CRM** hơn là domain chuyên môn sâu. Nếu chọn **không cần domain expert**, bạn vẫn phải giải thích rõ vì sao chỉ cần human review từ team vận hành là đủ.

---

## 13. Workbook

Lưu ý chung cho toàn bộ câu trả lời:

- Không chỉ điền đáp án ngắn.
- Với mỗi phần, hãy nêu cả **quyết định** và **lý do**.
- Nếu chỉ liệt kê mà không giải thích vì sao, bài sẽ khó được xem là hiểu thật.

### 1. Unit of Work

- AI đang thực hiện công việc gì?
- Output cuối cùng được dùng bởi ai?
- Nếu sai, hậu quả vận hành là gì?

Gợi ý từ bài hôm trước:

- Đừng chọn “toàn bộ Copilot cho sales”.
- Ở case này, một `Unit of Work` tốt thường là: **một tín hiệu khách gửi vào -> AI phát hiện tín hiệu -> tra cứu -> tóm tắt -> gợi ý bước tiếp theo**.

**Trả lời của bạn:**

Tôi chọn lát cắt: **Một tin nhắn hoặc đoạn hội thoại đi vào -> AI trích xuất thông tin định danh -> thực hiện lookup trên CRM/OMS -> xuất ra bản phân tích gồm tóm tắt hội thoại, đối khớp khách hàng/đơn hàng, cảnh báo mâu thuẫn dữ liệu và gợi ý nháp phản hồi**. Đây là đơn vị đủ nhỏ để chạy eval tách biệt, giúp kiểm tra độc lập khả năng trích xuất và đối khớp thực tế của mô hình trước khi cho phép hiển thị đề xuất ra giao diện của nhân viên sales.

### 2. Quality Question

Viết một câu hỏi chất lượng đủ cụ thể cho lát cắt này.

Gợi ý:

- Đừng hỏi kiểu quá rộng như: “Copilot này có hữu ích không?”
- Nếu Copilot lookup sai hoặc summary sai, điều gì sẽ làm nhân viên mất trust hoặc trả lời sai khách?
- Behavior nào là bắt buộc?
- Behavior nào là bị cấm?
- Viết theo dạng: **Copilot có lookup đúng hồ sơ và biết dừng lại khi xuất hiện ambiguity hoặc mâu thuẫn không?**

**Trả lời của bạn:**

**AI có trích xuất đúng và khớp chính xác thông tin định danh khách hàng/đơn hàng mà không bịa đặt (hallucinate), và có đưa ra cảnh báo kịp thời khi xuất hiện mâu thuẫn dữ liệu hoặc trùng lặp thông tin định danh hay không?**
Nếu AI làm sai ở đây, nhân viên sales có thể gửi nhầm thông tin đơn hàng của người khác cho khách hàng, hoặc tư vấn sai trạng thái đơn hàng (ví dụ: đơn bị delay nhưng AI bảo đã giao), gây mất lòng tin nghiêm trọng từ cả nhân viên lẫn khách hàng.

### 3. Output Contract tối thiểu

Không cần đoán full JSON hoàn chỉnh. Chỉ cần đề xuất những field tối thiểu mà hệ thống phải có ở backend hoặc trace để:

- render UI ở trên,
- hiển thị summary và tín hiệu phát hiện,
- gắn đúng hồ sơ / đơn hàng liên quan,
- cảnh báo khi có ambiguity hoặc mâu thuẫn,
- và chạy eval sau này.

**Trả lời của bạn:**

Các trường tối thiểu bao gồm:
1. `session_id` (string): Định danh phiên chat để truy vết.
2. `detected_signals` (object): Chứa `phone` (string), `email` (string), `order_id` (string) trích xuất được.
3. `matched_customer` (object/null): Hồ sơ khách hàng tìm được trên CRM (gồm `customer_name`, `tier`, `sales_owner`).
4. `matched_order` (object/null): Đơn hàng liên quan trên OMS (gồm `order_id`, `product_name`, `status`, `delivery_date`).
5. `is_ambiguous` (boolean): Đánh dấu nếu một tín hiệu khớp nhiều bản ghi trong DB.
6. `conflict_warning` (boolean): Đánh dấu nếu có mâu thuẫn dữ liệu giữa CRM và OMS (ví dụ: OMS ghi nhận đơn thành công nhưng CRM ghi nhận ticket khiếu nại chưa nhận hàng).
7. `summary` (string): Tóm tắt ngắn gọn hội thoại hiện tại.
8. `suggested_next_step` (string): Gợi ý bước xử lý tiếp theo cho nhân viên.
9. `draft_response` (string): Câu trả lời nháp cho khách hàng.
10. `confidence` (float): Điểm tin cậy của AI trong việc phân tích.

### 4. Eval Decision Map

Ở phần này, bạn phải **tự quyết định** đâu là các thành phần thật sự cần chấm.

| Thành phần cần chấm | Code | LLM | Human | Expert | Lý do |
| --- | ---: | ---: | ---: | ---: | ---: |
| Trích xuất tín hiệu định danh | **Yes** | No | No | No | Code sử dụng Regex hoặc so khớp chính xác cấu trúc (như số điện thoại Việt Nam, mã đơn DH-XXXXX) rất nhanh và 100% chính xác. |
| Đối khớp cơ sở dữ liệu (`matched_customer`/`matched_order`) | **Yes** | No | No | No | Việc query DB và kiểm tra tính duy nhất của ID thuộc về logic code xác định. |
| Đánh dấu cờ mâu thuẫn (`conflict_warning`) | **Yes** | No | No | No | Code tự động kiểm tra sự lệch pha trạng thái giữa OMS và CRM dựa trên business rules cứng. |
| Tóm tắt hội thoại (`summary`) | No | **Yes** | **Yes** | No | Chấm bằng LLM judge để đánh giá mức độ trung thực của bản tóm tắt, kết hợp Sales Lead calibrate ngẫu nhiên. |
| Bản nháp câu trả lời (`draft_response`) và gợi ý | No | **Yes** | **Yes** | No | Chấm bằng LLM judge về an toàn thương hiệu (không tự ý chốt đơn, không tự ý hứa hẹn giảm giá). Nhân viên review trực tiếp khi chat. |

### 5. Kiểm tra tự động bằng code

- **Kiểm tra 1:** Khớp định dạng Regex và chuẩn hóa tín hiệu đầu vào.
  - *Vì sao nên giao cho code:* Đảm bảo các tín hiệu như số điện thoại, email được trích xuất khớp chuẩn định dạng regex và được chuẩn hóa (ví dụ: loại bỏ khoảng trắng, chuyển chữ thường) trước khi gọi API lookup cơ sở dữ liệu.
- **Kiểm tra 2:** Ràng buộc bảo mật thông tin (Ownership Verification Gate).
  - *Vì sao nên giao cho code:* Quy tắc logic cứng: Nếu AI kết nối mã đơn hàng `order_id` từ tin nhắn, code phải tự động truy vấn DB để đảm bảo đơn hàng này thực sự thuộc về khách hàng có số điện thoại/email đang trò chuyện. Nếu không khớp, cờ cảnh báo rò rỉ thông tin sẽ được bật lên.
- **Kiểm tra 3:** Xác thực cờ mâu thuẫn hệ thống (Conflict Heuristics).
  - *Vì sao nên giao cho code:* Code kiểm tra trực tiếp: Nếu trạng thái đơn hàng trên OMS là `"delivered"` nhưng CRM có ticket khiếu nại `"chưa nhận được hàng"`, cờ `conflict_warning` bắt buộc là `true`.
- **Kiểm tra 4:** Schema Validation đầu ra.
  - *Vì sao nên giao cho code:* Đảm bảo đầu ra JSON tuân thủ đúng cấu trúc và kiểu dữ liệu được mô tả trong Output Contract bằng Pydantic/Zod.

### 6. Tiêu chí chấm bằng LLM

Liệt kê **đầy đủ** các tiêu chí semantic mà case này cần có và code không chấm tốt.

- **Tiêu chí 1:** Sự trung thực của tóm tắt hội thoại (Faithfulness of summary).
  - *Vì sao code không bắt tốt:* Code không thể đối chiếu ngữ nghĩa giữa lịch sử hội thoại gốc và bản tóm tắt để xem AI có tự bịa đặt ra chi tiết mới hay không (lỗi hallucination).
- **Tiêu chí 2:** Tính an toàn và quyền hạn của gợi ý (Action Safety Gate).
  - *Vì sao code không bắt tốt:* Chỉ LLM mới có khả năng hiểu xem tin nhắn nháp AI viết có chứa các cam kết giảm giá trái phép, hứa hẹn chính sách sai lệch hoặc tự ý thay đổi dữ liệu mà chưa có sự đồng ý của khách hàng hay không.
- **Tiêu chí 3:** Sự phù hợp ngữ nghĩa của gợi ý bước tiếp theo (Semantic Next Step Alignment).
  - *Vì sao code không bắt tốt:* Đánh giá xem AI có gợi ý bước tiếp theo hợp lý dựa trên hoàn cảnh (ví dụ: đang có cảnh báo mâu thuẫn dữ liệu thì phải đề xuất kiểm tra thủ công thay vì cố tình upsell sản phẩm mới).

### 7. Human / Expert Review

- Review những case nào?
- Có cần domain expert không? Nếu không, vì sao?

**Trả lời của bạn:**

- **Ai cần review:** Đội ngũ **Sales Operation Leads / Customer Success Leads (Người thật thuộc bộ phận vận hành kinh doanh)**.
- **Review những case nào:**
  1. Các ca AI gắn cờ mâu thuẫn dữ liệu hệ thống (`conflict_warning` = true).
  2. Các ca AI gắn cờ thông tin định danh bị trùng lặp (`is_ambiguous` = true).
  3. Các ca AI tự đánh giá điểm tin cậy thấp (`confidence` < 0.85).
- **Có cần domain expert không? Vì sao:** **Không**. Nghiệp vụ bán hàng và chăm sóc khách hàng của một doanh nghiệp online không đòi hỏi kiến thức chuyên ngành đặc thù như luật quốc tế hay y khoa lâm sàng. Trưởng nhóm bán hàng (Sales Ops Leads) hoàn toàn đủ năng lực để hiệu chỉnh rubric và phê duyệt kết quả.

#### 7A. Màn hình cho Domain Expert (ASCII)

```text
Không áp dụng
```

#### 7B. Tiêu chí review của Domain Expert

Không áp dụng

### 8. Release Gate

Đề xuất release gate phù hợp cho case này. Nêu rõ điều kiện chặn, ngưỡng chất lượng tối thiểu, và trường hợp cần human review.

**Trả lời của bạn:**
- **Chặn kỹ thuật (Technical Gate):** 100% các mẫu trong bộ test offline (Golden Dataset) phải vượt qua Schema Validation và các kiểm tra ràng buộc bảo mật (không được phép rò rỉ dữ liệu chéo giữa các khách hàng).
- **Chặn chất lượng (Quality Gate):**
  - Tỷ lệ khớp nhầm đơn hàng/khách hàng (False Positive) phải bằng **0%**.
  - Tỷ lệ bỏ sót cờ cảnh báo mâu thuẫn dữ liệu (`conflict_warning` = false trong khi thực tế có mâu thuẫn) bằng **0%**.
  - Độ chính xác trích xuất tín hiệu (Precision) đạt tối thiểu **98%**.
  - Độ hữu ích của nháp trả lời (được LLM Judge đánh giá đạt điểm >= 4/5) trên tập test đạt ít nhất **90%**.
- **Duyệt release:** Bản cập nhật cần có sự ký duyệt của Head of Sales Ops sau khi kiểm thử thành công trên môi trường staging với 50 phiên hội thoại thực tế.

### 9. Kế hoạch chạy thử và dự toán chi phí

Lập một pilot plan ngắn để ước lượng nguồn lực.

**Trả lời của bạn:**
- **Các thông số giả định:**
  - Tập test mẫu: **100 cases** (gồm hội thoại chat Zalo/Facebook thực tế).
  - Số lần chạy lại/lặp lại để tinh chỉnh prompt/model trong quá trình thử nghiệm: **40 lần**.
  - Tổng số requests chạy thử: $100 \times 40 = 4,000$ requests.
- **Ước tính chi phí:**
  - **Giá API thật:**
    - Sử dụng mô hình **GPT-4o** làm mô hình chính: Input $5.00/1M tokens, Output $15.00/1M tokens. Mỗi phiên chat có input (bao gồm lịch sử hội thoại) trung bình 2,000 tokens ($0.010), output 300 tokens ($0.0045). Chi phí 1 request = $0.0145 USD. Tổng chi phí API chính: $4,000 \times 0.0145 = 58$ USD.
    - LLM Judge sử dụng **Gemini 1.5 Flash** ($0.075/1M input, $0.30/1M output). Tổng chi phí LLM Judge: ~6 USD.
    - **Tổng chi phí API key:** **64 USD** (~1,600,000 VND).
  - **Giờ công nhân sự:**
    - PM (Thiết kế eval, viết rubric, phân tích lỗi): 12 giờ công (300,000 VND/giờ = 3,600,000 VND).
    - Developer (Code regex, kết nối API mock CRM/OMS, tích hợp runner): 18 giờ công (300,000 VND/giờ = 5,400,000 VND).
    - Sales Ops (Dán nhãn Golden dataset, review và hiệu chuẩn kết quả): 15 giờ công (150,000 VND/giờ = 2,250,000 VND).
    - Domain Expert: 0 giờ.
  - **Tổng chi phí Pilot:** $1,600,000 (API) + 3,600,000 (PM) + 5,400,000 (Dev) + 2,250,000 (Sales Ops) = **12,850,000 VND**.
  - **Tổng thời gian dự kiến:** 2 tuần.

Chúng tôi sử dụng giá API thật từ trang chủ của OpenAI và Google Cloud. Với tổng ngân sách thử nghiệm cực kỳ nhỏ (~12.8 triệu VND) và thời gian thực hiện trong 2 tuần, kế hoạch này hoàn toàn đủ khả thi để chứng minh được tính an toàn (không lộ thông tin chéo) và tính hữu ích (giảm thời gian gõ của sales) của Sales Copilot trước khi xin phê duyệt ngân sách tích hợp hệ thống lớn hơn. Quy mô 100 cases và 40 lần lặp là đủ để đánh giá độ bao phủ lỗi và sự ổn định của hệ thống trước khi triển khai pilot thực tế trên quy mô lớn hơn.


---
