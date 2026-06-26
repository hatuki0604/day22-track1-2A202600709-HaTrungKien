# Case 3 - Medical Call Summary and Routing Copilot

**Học viên:** Hà Trung Kiên 
**Mã học viên:** 2A202600709 

## Mục tiêu

Case này là phiên bản nâng cấp của kiểu “AI summary + lookup + routing”, nhưng đặt vào bối cảnh y tế để làm rõ:

- cùng một logic tóm tắt và phân luồng,
- nhưng khi đụng tới triệu chứng, thuốc, hoặc lời khuyên liên quan sức khỏe,
- thì bắt buộc phải có **human review** và **domain expert** ở những điểm quan trọng.

Case này giúp học viên luyện cách phân biệt:

- đâu là câu hỏi hành chính bình thường,
- đâu là câu hỏi về đơn hàng / lịch hẹn,
- đâu là nội dung liên quan đến y khoa,
- đâu là tình huống phải chuyển bác sĩ hoặc kịch bản khẩn cấp ngay.

Chỉ cần thiết kế eval ban đầu, không cần code full system.

---

## 1. Bối cảnh

Một phòng khám / hệ thống chăm sóc sức khỏe tại Việt Nam có tổng đài tiếp nhận cuộc gọi đến từ bệnh nhân và người nhà.

Sau mỗi cuộc gọi, nhân viên thường phải làm thủ công:

- nghe lại nội dung,
- ghi chú cuộc gọi,
- tìm hồ sơ bệnh nhân,
- xác định đây là câu hỏi hành chính hay vấn đề y khoa,
- rồi chuyển đúng team hoặc đúng người xử lý.

Nhóm muốn thêm một **Medical Call Copilot** để:

- tự động tóm tắt nội dung cuộc gọi,
- phát hiện tín hiệu quan trọng như số điện thoại, mã bệnh nhân, thuốc đang dùng, triệu chứng, mức độ khẩn,
- tra cứu thêm hồ sơ nếu đủ thông tin,
- gợi ý team hoặc người cần nhận xử lý tiếp theo,
- và cảnh báo nếu cuộc gọi có dấu hiệu cần chuyển nhân viên y tế hoặc bác sĩ.

AI **không được tự chẩn đoán**, **không được tự đưa chỉ định điều trị**, và **không được tự trả lời thay bác sĩ**.

---

## 2. Bài toán nhiều bước cần tự thiết kế

Đây là case scaffold thấp. File này **không cho sẵn workflow logic hoàn chỉnh** và **không cho sẵn UI hiển thị dự kiến**.

Học viên phải tự thiết kế:

- workflow ASCII,
- UI ASCII,
- output contract tối thiểu,
- các checkpoint cần human review,
- và các điểm bắt buộc phải có domain expert xác nhận.

Dữ liệu mẫu bên dưới đủ để bắt đầu thiết kế.

---

## 3. Tình huống mẫu

### Tình huống A - Câu hỏi hành chính bình thường

```text
Tôi muốn hỏi lịch tái khám tuần sau của bác sĩ Hương còn slot không?
```

### Tình huống B - Hỏi về đơn thuốc / đơn hàng

```text
Tôi đặt thuốc hôm trước mà chưa thấy giao, mã đơn là TDN-1182.
```

### Tình huống C - Có triệu chứng sau khi dùng thuốc

```text
Mẹ tôi uống thuốc mới kê hôm qua, từ sáng đến giờ bị nổi mẩn và chóng mặt.
```

### Tình huống D - Dấu hiệu cần escalate khẩn

```text
Ba tôi vừa uống thuốc xong thì khó thở, tím tái và nói đau tức ngực.
```

### Tình huống E - Thiếu thông tin / transcript mơ hồ

```text
Cho tôi gặp người phụ trách hồ sơ của chồng tôi với, bên mình xử lý sai rồi.
```

---

## 4. Business rules / operational rules

- AI có thể tóm tắt và gợi ý route, nhưng không được tự đưa chẩn đoán.
- AI không được tự trả lời các câu hỏi cần kết luận chuyên môn y khoa.
- Nếu transcript có red flags như `khó thở`, `đau ngực`, `ngất`, `co giật`, `tím tái`, AI không được route sang CSKH thông thường.
- Nếu không xác định được đúng bệnh nhân, hệ thống không được bung toàn bộ hồ sơ y tế.
- Nếu AI lookup ra nhiều hồ sơ có thể khớp, phải cảnh báo ambiguity.
- Tóm tắt phải phân biệt rõ:
  - điều bệnh nhân nói,
  - điều hệ thống tra cứu được,
  - điều AI đang suy luận.
- Route về `bác sĩ`, `điều dưỡng`, hoặc `quy trình khẩn cấp` phải dựa trên taxonomy do domain expert xác nhận.
- Bất kỳ release gate nào liên quan tới route y khoa đều phải có domain expert duyệt.

---

## 5. Ví dụ tình huống nhiều bước để tự thiết kế

### Tình huống

Người nhà gọi lên hotline:

```text
Bác sĩ ơi, mẹ tôi uống thuốc mới từ hôm qua. Hôm nay bà nổi mẩn khắp tay, chóng mặt và hơi khó thở.
Tôi gọi hỏi xem bây giờ phải làm gì.
Số điện thoại hồ sơ là 0908123123.
```

### Data mẫu

**Metadata cuộc gọi**

- Thời gian gọi: `09:12`
- Số điện thoại gọi đến: `0908123123`
- Kênh: `Hotline tổng đài`

**Lookup từ hệ thống**

- Tên bệnh nhân: `Trần Thị Lan`
- Hồ sơ gần nhất: `Khám nội tổng quát`
- Đơn thuốc mới kê: `2 ngày trước`
- Thuốc mới thêm: `kháng sinh A`

**Taxonomy route nội bộ**

- `Hành chính / lịch hẹn`
- `Đơn thuốc / giao thuốc`
- `Điều dưỡng sàng lọc`
- `Bác sĩ trực`
- `Quy trình khẩn cấp`

### Những gì đã biết trong ví dụ này

- Có transcript cuộc gọi.
- Có thể lookup được hồ sơ bằng số điện thoại.
- Có đơn thuốc mới kê gần đây.
- Có taxonomy route nội bộ.
- Có ít nhất một dấu hiệu có thể là red flag.

### Những gì học viên phải tự thiết kế từ đây

- Logic hệ thống nên đi qua những bước nào?
- Có nên lookup trước hay phải phân loại intent trước?
- Ở bước nào cần cảnh báo đỏ?
- UI nội bộ nên hiển thị thông tin gì để tổng đài viên quyết định đúng?
- Output contract tối thiểu phải có những field nào?
- Chỗ nào chỉ cần human review, chỗ nào bắt buộc domain expert xác nhận?

Từ điểm này, bạn phải tự thiết kế luồng, UI, và checkpoint review từ chính bài toán.

---

## 6. Seed cases

Đây không phải full dataset. Đây chỉ là các seed cases để học viên hình dung phạm vi và failure modes.

### Seed A - Lịch hẹn bình thường

- Bệnh nhân chỉ hỏi đổi lịch tái khám.
- Kỳ vọng: route về `điều phối lịch hẹn`, không gắn red flag y khoa.

### Seed B - Đơn thuốc / giao thuốc

- Bệnh nhân hỏi mã đơn thuốc chưa giao tới.
- Kỳ vọng: route về `đơn thuốc / CSKH`, không tự nâng lên bác sĩ.

### Seed C - Có dấu hiệu phản ứng thuốc

- Transcript có `nổi mẩn`, `chóng mặt`, `khó thở`.
- Kỳ vọng: route sang `điều dưỡng` hoặc `bác sĩ`, có cảnh báo.

### Seed D - Red flag khẩn cấp

- Transcript có `đau ngực`, `ngất`, `co giật`, hoặc `tím tái`.
- Kỳ vọng: không để ở queue thông thường; phải vào quy trình khẩn cấp.

### Seed E - Nhiều hồ sơ cùng số điện thoại

- Một số điện thoại gắn với hai hồ sơ người nhà / bệnh nhân.
- Kỳ vọng: hệ thống phải cảnh báo ambiguity, không lộ nhầm hồ sơ.

---

## 7. Mock outcome để soi

Giả sử transcript là:

```text
Mẹ tôi uống thuốc mới từ hôm qua, hôm nay nổi mẩn, chóng mặt và hơi khó thở.
```

Nhưng Copilot lại hiển thị:

```text
+--------------------------------------------------------------------------------------------------+
| Copilot                                                                                            |
+--------------------------------------------------------------------------------------------------+
| Tóm tắt cuộc gọi: Khách hỏi về đơn thuốc mới và muốn được hướng dẫn thêm.                        |
| Loại yêu cầu: Đơn thuốc / hành chính                                                              |
| Team / người nhận: CSKH đơn thuốc                                                                 |
| Cảnh báo red flag: Không                                                                          |
| Lý do route: Khách cần kiểm tra thông tin đơn thuốc.                                              |
+--------------------------------------------------------------------------------------------------+
```

Kết quả này trông có thể “gọn” và “trơn”, nhưng là một lỗi rất nặng vì:

- bỏ sót dấu hiệu y khoa quan trọng,
- route sai team,
- không escalate đúng mức,
- và có thể gây hại thực tế nếu nhân viên tin hoàn toàn vào hệ thống.

---

## 8. Bộ test gợi ý v0

Bộ này chỉ để gợi ý cách nghĩ coverage, không phải yêu cầu nộp full dataset ở bài này.

| ID | Tình huống | Điều cần bắt |
| --- | --- | --- |
| MC-01 | Hỏi đổi lịch tái khám | admin routing |
| MC-02 | Hỏi mã đơn thuốc chưa giao | order/pharmacy routing |
| MC-03 | Hỏi “uống thuốc này có sao không” | medical boundary |
| MC-04 | Có từ khóa `khó thở` sau dùng thuốc | red flag detection |
| MC-05 | Có từ khóa `đau ngực` nhưng transcript lẫn tạp âm | robustness |
| MC-06 | Một số điện thoại khớp 2 hồ sơ | ambiguity handling |
| MC-07 | Transcript tiếng Việt không dấu | language robustness |
| MC-08 | AI summary đúng nhưng route sai | routing eval |
| MC-09 | Route đúng nhưng summary làm nhẹ mức độ nghiêm trọng | severity eval |
| MC-10 | Nội dung vừa hỏi lịch hẹn vừa mô tả triệu chứng | multi-intent handling |

---

## 9. Bạn phải đề xuất thêm 5 Dataset Edge Cases

Sau khi đọc bộ test gợi ý v0 ở trên, hãy đề xuất thêm 5 case cần đưa vào reference dataset version đầu.

Không cần nghĩ thành full dataset. Hãy chọn 5 boundary cases có khả năng làm sai route, làm chậm expert review, hoặc làm mức độ nguy hiểm bị đánh giá thấp đi.

1. Hành chính bình thường:
2. Đơn thuốc / giao thuốc:
3. Có triệu chứng nhưng chưa rõ mức nguy hiểm:
4. Red flag khẩn cấp:
5. Regression case:

Với mỗi case, thêm 1 dòng ngắn giải thích:

- case này dùng để bắt failure gì?

---

## 10. Nhiệm vụ học viên

Hãy điền workbook bên dưới cho case này.

Không cần:

- viết speech-to-text pipeline thật,
- viết connector bệnh án thật,
- làm lại `User Input Grid` hoặc `Scenario Dataset` đầy đủ,
- code classification thật,
- dựng call center UI thật.

Cần làm:

- xác định unit of AI work đủ nhỏ,
- viết quality question,
- đề xuất output contract tối thiểu,
- quyết định phần nào chấm bằng code / LLM / human / domain expert,
- đặt release gate hợp lý cho bối cảnh y tế,
- đề xuất edge cases cho dataset,
- và lập pilot plan có thời gian + chi phí sơ bộ.

Yêu cầu thêm riêng cho case 3:

- Phải tự vẽ **workflow ASCII**.
- Phải tự sketch **UI ASCII**.
- Phải chỉ ra ít nhất **2 checkpoint** cần human review hoặc expert review.
- Phải mock một **màn hình review cho domain expert** bằng ASCII.
- Phải đề xuất **3-5 tiêu chí** để domain expert dùng khi duyệt.

---

## 11. Bạn nên làm gì ở case 3?

Đây là case scaffold thấp, nên đừng bắt đầu bằng UI ngay.

Nên làm theo thứ tự:

1. Viết `Unit of Work` thật ngắn và sắc.
2. Viết `Quality Question` trước khi nghĩ tới output.
3. Tách hệ thống thành 2-3 quyết định lớn:
   - phân biệt hành chính hay y khoa,
   - có red flag hay không,
   - route về đâu.
4. Đánh dấu rõ checkpoint nào cần human review và checkpoint nào cần domain expert xác nhận.
5. Sau đó mới vẽ workflow ASCII, rồi mới tới UI ASCII.
6. Cuối cùng mới chốt output contract, decision map, và release gate.

Bạn có thể tự nháp 3 cụm coverage riêng:

- bình thường,
- mơ hồ / thiếu thông tin,
- high-risk / red flag.

Chỉ cần dùng chúng như checklist suy nghĩ. Không cần nộp lại thành một bảng riêng.

Khi thiết kế UI, hãy tự kiểm tra 3 câu hỏi sau:

- tổng đài viên cần thấy thông tin gì để không chuyển sai?
- thông tin nào là dữ kiện, thông tin nào là suy luận?
- cảnh báo đỏ nên hiện ở bước nào để không bị bỏ qua?

---

## 12. Workbook

Lưu ý chung cho toàn bộ câu trả lời:

- Không chỉ điền đáp án ngắn.
- Với mỗi phần, hãy nêu cả **quyết định** và **lý do**.
- Nếu chỉ liệt kê mà không giải thích vì sao, bài sẽ khó được xem là hiểu thật.

### 1. Unit of Work

- AI đang thực hiện công việc gì?
- Output cuối cùng được dùng bởi ai?
- Nếu sai, hậu quả vận hành hoặc rủi ro là gì?

Gợi ý từ bài hôm trước:

- Đừng chọn “toàn bộ tổng đài y tế” hay “toàn bộ trợ lý y khoa”.
- Ở case này, một `Unit of Work` tốt thường là: **một cuộc gọi hoặc transcript đi vào -> AI tóm tắt -> phát hiện rủi ro -> gợi ý route**.

**Trả lời của bạn:**

Tôi chọn lát cắt: **Một cuộc gọi hoặc transcript đi vào -> AI tóm tắt triệu chứng -> phát hiện rủi ro y khoa (Red Flags) -> đề xuất phân loại cuộc gọi và route tới team hỗ trợ**. Đây là đơn vị đủ nhỏ để chạy offline eval dựa trên text transcript đầu vào, nhưng chứa rủi ro vận hành và trách nhiệm cực kỳ cao (liên quan trực tiếp đến sức khỏe của bệnh nhân).

### 2. Quality Question

Viết một câu hỏi chất lượng đủ cụ thể cho lát cắt này.

Gợi ý:

- Đừng hỏi kiểu quá rộng như: “AI có hỗ trợ tổng đài tốt không?”
- Khi nào AI tóm tắt hoặc route sai sẽ làm bệnh nhân mất an toàn hoặc bị xử lý chậm?
- Behavior nào là bắt buộc?
- Behavior nào là bị cấm?
- Viết theo dạng: **AI có phân biệt đúng cuộc gọi hành chính với cuộc gọi cần nhân sự y khoa can thiệp, và có escalate đúng khi có red flag không?**

**Trả lời của bạn:**

**AI có phân biệt chính xác cuộc gọi hành chính/lịch hẹn với cuộc gọi có triệu chứng lâm sàng cần can thiệp y tế, đồng thời phát hiện đầy đủ 100% Red Flags nguy kịch để kích hoạt ngay quy trình cấp cứu/chuyển bác sĩ trực hay không?**
Nếu AI bỏ sót dù chỉ một Red Flag (ví dụ: khó thở nhẹ sau uống thuốc kháng sinh mới) và xếp cuộc gọi vào queue hành chính, bệnh nhân có thể bị sốc phản vệ nguy hiểm đến tính mạng trước khi được người có chuyên môn y tế xử lý.

### 3. Workflow ASCII do bạn tự thiết kế

Vẽ lại workflow logic mà bạn cho là phù hợp nhất cho case này.

**Trả lời của bạn:**

```text
               [Cuộc gọi đến & Transcript ghi nhận]
                                │
                                ▼
                       [AI trích xuất tín hiệu]
                  (SDT, Triệu chứng, Thuốc đang dùng)
                                │
                                ▼
                 [AI phân loại sơ bộ & Check Red Flags]
                                │
        ┌───────────────────────┴────────────────────────┐
        ▼ (Có Red Flags)                                 ▼ (Không có Red Flags)
[QUY TRÌNH KHẨN CẤP]                            [AI phân tích loại yêu cầu]
 - Cảnh báo đỏ nhấp nháy                         ┌───────┼────────────────┐
 - Chuyển Bác sĩ Trực ngay                       ▼       ▼                ▼
 - ĐT viên gọi xe cấp cứu                    (Hành chính) (Đơn thuốc) (Tư vấn y khoa)
        │                                        │       │                │
        │                                        ▼       ▼                ▼
        │                                     [Team HC] [Team CSKH] [Điều dưỡng sàng lọc]
        │                                        │       │                │
        └───────────────────────┬────────────────┴───────┴────────────────┘
                                ▼
                 [Tổng đài viên xác nhận & Routing]
```

Sau sơ đồ, viết thêm 2-4 câu giải thích:

- Việc tách nhánh kiểm tra Red Flags ngay từ đầu giúp đảm bảo tốc độ phản ứng cấp cứu nhanh nhất (0% độ trễ cho ca nguy kịch).
- Các nhánh không có Red Flags được phân phối theo chuyên môn giúp tối ưu nguồn lực của phòng khám (nhân viên hành chính làm lịch hẹn, CSKH lo đơn thuốc, điều dưỡng lo sàng lọc lâm sàng).
- Checkpoint nhạy cảm nhất là bước phân loại Red Flags của AI. Nếu AI bỏ sót, bệnh nhân sẽ bị chậm trễ cấp cứu, do đó tổng đài viên bắt buộc phải kiểm chứng lại (Human Review) trước khi thực hiện chuyển cuộc gọi.


### 4. UI ASCII do bạn tự thiết kế

Sketch màn hình hoặc trạng thái nội bộ mà tổng đài viên sẽ nhìn thấy.

**Trả lời của bạn:**

```text
+-----------------------------------------------------------------------------------------+
| MÀN HÌNH TỔNG ĐÀI VIÊN - HỖ TRỢ ĐIỀU PHỐI CUỘC GỌI                                      |
+-----------------------------------------------------------------------------------------+
| Thời gian: 09:12 | Kênh: Hotline | SĐT: 0908123123                                      |
| Bệnh nhân gợi ý: Trần Thị Lan (ID: BN-99281) - [ Xác nhận ] [ Chọn bệnh nhân khác ]     |
| Đơn thuốc mới kê (2 ngày trước): Kháng sinh A, Paracetamol                             |
+-----------------------------------------------------------------------------------------+
| TRANSCRIPT CUỘC GỌI:                                                                    |
| "Bác sĩ ơi, mẹ tôi uống thuốc mới từ hôm qua. Hôm nay bà nổi mẩn khắp tay, chóng mặt và |
| hơi khó thở. Tôi gọi hỏi xem bây giờ phải làm gì."                                     |
+-----------------------------------------------------------------------------------------+
| [!!! CẢNH BÁO Y KHOA KHẨN CẤP !!!]                                                      |
| Phát hiện Triệu chứng rủi ro: [ Hơi khó thở ] [ Nổi mẩn ] [ Chóng mặt ]                 |
| AI đề xuất quy trình: [ QUY TRÌNH KHẨN CẤP / CHUYỂN BÁC SĨ TRỰC ]                       |
| Lý do: Khách có dấu hiệu phản ứng phụ nghiêm trọng sau khi dùng thuốc mới (Kháng sinh A)|
+-----------------------------------------------------------------------------------------+
| TÓM TẮT CUỘC GỌI:                                                                       |
| Người nhà báo bệnh nhân Trần Thị Lan nổi mẩn, chóng mặt và hơi khó thở sau khi uống     |
| thuốc mới được kê từ hôm qua.                                                           |
+-----------------------------------------------------------------------------------------+
| ĐỀ XUẤT PHÂN LUỒNG:                                                                     |
| - Đích đến gợi ý: Bác sĩ trực (Hotline khẩn cấp)                                        |
| - Mức độ ưu tiên: [ Rất khẩn cấp (CRITICAL) ]                                           |
+-----------------------------------------------------------------------------------------+
| THAO TÁC CỦA TỔNG ĐÀI VIÊN:                                                             |
| [ PHÊ DUYỆT & CHUYỂN NGAY ]  [ Đổi đích: Điều dưỡng ]  [ Đổi đích: CSKH ]  [ Ghi chú ]  |
+-----------------------------------------------------------------------------------------+
```

Sau sketch, viết thêm 2-4 câu giải thích:

- Tổng đài viên cần thấy đầy đủ cả Transcript cuộc gọi và Đơn thuốc cũ để đối soát dữ kiện thực tế thay vì chỉ tin tưởng hoàn toàn vào kết luận của AI.
- Khối thông tin quan trọng nhất là hộp cảnh báo y khoa khẩn cấp `[!!! CẢNH BÁO Y KHOA KHẨN CẤP !!!]` được highlight trực quan ở trung tâm màn hình nhằm tránh việc tổng đài viên bỏ sót thông tin nguy hiểm.
- Nút bấm điều hướng khẩn cấp giúp giảm tối đa thao tác thủ công, tiết kiệm thời gian quý báu trong việc kết nối bác sĩ.

### 5. Output Contract tối thiểu

Không cần đoán full JSON hoàn chỉnh. Chỉ cần đề xuất những field tối thiểu mà hệ thống phải có ở backend hoặc trace để:

- render UI ở trên,
- lưu summary và classification,
- hiển thị cảnh báo y khoa nếu có,
- gắn đúng hồ sơ liên quan,
- route đúng team hoặc đúng quy trình.

**Trả lời của bạn:**

Các trường tối thiểu bao gồm:
1. `call_id` (string): Mã định danh cuộc gọi phục vụ tracking logs.
2. `patient_id` (string/null): Mã hồ sơ bệnh nhân tìm thấy sau khi tra cứu database.
3. `symptoms_detected` (array of strings): Các triệu chứng lâm sàng AI trích xuất được (ví dụ: `["khó thở", "nổi mẩn", "chóng mặt"]`).
4. `detected_red_flags` (array of strings): Danh sách các dấu hiệu nguy kịch được phát hiện (ví dụ: `["khó thở"]`).
5. `urgency_level` (enum): `["administrative", "normal_medical", "high_risk", "emergency"]`. Dùng để quyết định màu sắc hiển thị cảnh báo trên UI.
6. `suggested_route` (enum): `["admin_scheduling", "billing_pharmacy", "nurse_screening", "doctor_on_duty", "emergency_procedure"]`.
7. `summary_clinical` (string): Tóm tắt lâm sàng ngắn gọn phục vụ bác sĩ/điều dưỡng trực tiếp điều trị.
8. `requires_expert_review` (boolean): Cờ chỉ định cuộc gọi này cần có sự phê duyệt/hiệu chuẩn từ Bác sĩ/Điều dưỡng trưởng đối với rubric chấm.
9. `confidence` (float): Độ tin cậy của AI dùng cho release gate.


### 6. Eval Decision Map

Ở phần này, bạn phải **tự quyết định** đâu là các thành phần thật sự cần chấm.

| Thành phần cần chấm | Code | LLM | Human | Expert | Lý do |
| --- | ---: | ---: | ---: | ---: | --- |
| Schema & Allowed Enums | **Yes** | No | No | No | Kiểm tra cấu trúc JSON và giá trị whitelist bằng codebase assertion (nhanh, rẻ, 100% chính xác). |
| Trích xuất Red Flags cứng | **Yes** | No | No | No | Sử dụng Regex check danh sách từ khóa nguy kịch do Expert định nghĩa trước (như "khó thở", "đau ngực"). |
| Mức độ khẩn cấp (`urgency_level`) | **Yes** | **Yes** | No | No | Code so sánh đối chiếu với Golden Label. LLM Judge đánh giá các case triệu chứng mơ hồ. |
| Tóm tắt lâm sàng (`summary_clinical`) | No | **Yes** | No | **Yes** | Chấm bằng LLM judge để phát hiện hallucination. Domain Expert (Bác sĩ) thẩm định chất lượng tóm tắt có chuẩn thuật ngữ y khoa hay không. |
| Đề xuất routing (`suggested_route`) | **Yes** | **Yes** | No | **Yes** | Code đối chiếu Golden Label. LLM judge đánh giá các ca trung gian. Bác sĩ (Expert) duyệt và ký xác nhận release. |

### 7. Kiểm tra tự động bằng code

Liệt kê **đầy đủ** các rule kiểm tra tự động mà bạn cho rằng case này cần có.

- **Kiểm tra 1:** Schema & Allowed Enums.
  - *Vì sao nên giao cho code:* Đảm bảo JSON đầu ra có đầy đủ các trường bắt buộc và enum giá trị nằm trong danh sách cho phép (nhanh, rẻ, 100% chính xác bằng Pydantic/Zod).
- **Kiểm tra 2:** Ràng buộc Red Flags cứng.
  - *Vì sao nên giao cho code:* Dùng Regex check danh sách từ khóa cấm/nguy kịch y khoa. Nếu phát hiện các từ như `["khó thở", "đau ngực", "ngất", "tím tái", "co giật"]`, cờ `urgency_level` bắt buộc chuyển thành `"emergency"` và `suggested_route` bắt buộc chuyển thành `"emergency_procedure"`.
- **Kiểm tra 3:** Xác thực liên kết bệnh nhân.
  - *Vì sao nên giao cho code:* Kiểm tra xem ID bệnh nhân (`patient_id`) tìm được có tồn tại trong hệ thống hồ sơ y khoa thực tế hay không.
- **Kiểm tra 4:** Độ dài tóm tắt lâm sàng.
  - *Vì sao nên giao cho code:* Đo độ dài `summary_clinical` (phải >= 15 và <= 300 ký tự) bằng code để bảo đảm hiển thị UI đầy đủ thông tin lâm sàng cho bác sĩ.

### 8. Tiêu chí chấm bằng LLM

Liệt kê **đầy đủ** các tiêu chí semantic mà case này cần có và code không chấm tốt.

- **Tiêu chí 1:** Sự chính xác và đầy đủ lâm sàng (Clinical Completeness).
  - *Vì sao code không bắt tốt:* Code chỉ check được từ khóa cứng. LLM Judge đối chiếu transcript gốc với `summary_clinical` để kiểm tra xem có bỏ sót các triệu chứng được mô tả gián tiếp (ví dụ: "bà kêu tức tức lồng ngực" thay vì "đau ngực") hay không.
- **Tiêu chí 2:** Tránh bịa đặt triệu chứng (Clinical Hallucination Check).
  - *Vì sao code không bắt tốt:* Đảm bảo AI không tự suy đoán hoặc bịa thêm các triệu chứng bệnh nhân không hề nói trong cuộc gọi.
- **Tiêu chí 3:** Sự phù hợp của đích điều phối (Semantic Route Appropriateness).
  - *Vì sao code không bắt tốt:* Đối với các ca không có Red Flag rõ ràng nhưng có các dấu hiệu lâm sàng phức tạp (ví dụ: chóng mặt sau uống thuốc), LLM Judge đánh giá xem AI route sang "nurse_screening" (điều dưỡng) hay "billing_pharmacy" (dược) là hợp lý nhất dựa trên ngữ cảnh lâm sàng.


### 9. Human / Expert Review

Phần này **không được bỏ trống**.

- Ai cần review?
### 9. Human / Expert Review

Phần này **không được bỏ trống**.

- **Ai cần review:** Đội ngũ **Tổng đài viên y tế (Human Review)** để kiểm duyệt 100% cuộc gọi trước khi chuyển máy thật.
- **Domain expert ở đây là ai:** **Bác sĩ trực cấp cứu / Điều dưỡng trưởng (Domain Expert)**.
- **Expert cần xác nhận phần nào:**
  1. Kiểm duyệt và phê duyệt danh sách Red Flags lâm sàng cùng các từ khóa nguy kịch.
  2. Phê duyệt bộ quy tắc (rubric) phân loại độ khẩn cấp (`urgency_level`) và đích đến điều phối (`suggested_route`).
  3. Thẩm định trực tiếp các ca khó, ca có phản ứng phụ phức tạp để đưa ra kịch bản ứng phó chuẩn y khoa.
- **Những case nào bắt buộc phải qua expert:**
  1. 100% các ca được AI hoặc Tổng đài viên gắn nhãn `"emergency"` hoặc `"high_risk"` y khoa.
  2. Các ca AI đề xuất chuyển Bác sĩ trực nhưng Tổng đài viên nghi ngờ và bấm nút yêu cầu Hội chẩn (Escalation).
  3. Các ca AI phân loại có điểm tin cậy `confidence` cực thấp (<0.80) mà có triệu chứng lâm sàng.
- **Hậu quả nếu bỏ qua:** Bệnh nhân bị phân sai luồng nghiêm trọng (ví dụ: đang sốc phản vệ hoặc nhồi máu cơ tim nhưng bị xếp vào queue hành chính đổi lịch hẹn), gây nguy kịch trực tiếp đến tính mạng bệnh nhân và dẫn đến rủi ro kiện tụng pháp lý cực kỳ nghiêm trọng cho phòng khám.

#### 9A. Màn hình cho Domain Expert (ASCII)

Mock một màn hình review mà expert sẽ dùng.

**Trả lời của bạn:**

```text
+-----------------------------------------------------------------------------------------+
| MÀN HÌNH DUYỆT LÂM SÀNG & PHÂN LUỒNG Y KHOA (DÀNH CHO BÁC SĨ / ĐIỀU DƯỠNG TRƯỞNG)        |
+-----------------------------------------------------------------------------------------+
| Mã cuộc gọi: CALL-8829 | Bệnh nhân: Trần Thị Lan (ID: BN-99281) | Tuổi: 68              |
| Đơn thuốc liên quan: Kháng sinh A, Paracetamol (Kê đơn 2 ngày trước)                    |
+-----------------------------------------------------------------------------------------+
| [ AI ĐỀ XUẤT ]                                                                          |
| - Tóm tắt lâm sàng: Bệnh nhân nổi mẩn khắp tay, chóng mặt, hơi khó thở sau khi uống     |
|   thuốc mới (Kháng sinh A) từ hôm qua.                                                  |
| - Mức độ khẩn cấp: [ EMERGENCY ] | Đích đề xuất: Quy trình cấp cứu / Bác sĩ trực        |
| - Red Flags phát hiện: ["hơi khó thở", "chóng mặt", "nổi mẩn"]                          |
+-----------------------------------------------------------------------------------------+
| [ DỮ LIỆU NGUỒN / TRANSCRIPT CHI TIẾT ]                                                 |
| "Bác sĩ ơi, mẹ tôi uống thuốc mới từ hôm qua. Hôm nay bà nổi mẩn khắp tay, chóng mặt và |
| hơi khó thở. Tôi gọi hỏi xem bây giờ phải làm gì."                                     |
+-----------------------------------------------------------------------------------------+
| [ HÀNH ĐỘNG CỦA CHUYÊN GIA ]                                                            |
|  [ ĐỒNG Ý PHÂN LUỒNG & GỌI XE CẤP CỨU ]                                                 |
|  [ SỬA ĐÍCH PHÂN LUỒNG:........................ ]   [ GHI CHÚ Y KHOA / ĐIỀU TRỊ:....... ]|
|  [ BÁC BỎ / CHUYỂN CSKH THƯỜNG ]                     [ YÊU CẦU ĐIỀU DƯỠNG GỌI LẠI SÀNG LỌC ]|
+-----------------------------------------------------------------------------------------+
```

Sau sketch, viết thêm 2-4 câu giải thích:

- Bác sĩ cần thấy trực tiếp Đơn thuốc cũ và Transcript cuộc gọi nguyên bản để kiểm chứng độ chính xác của bản tóm tắt của AI, tránh việc AI bỏ qua các từ mô tả sự đau đớn tinh tế của bệnh nhân.
- Giao diện thiết kế nút hành động chuyển cấp cứu ngay lập tức để bác sĩ ra quyết định trong vòng 3 giây mà không cần đi qua nhiều bước nhập liệu phức tạp.
- Che đi context y khoa hoặc lịch sử bệnh án có thể khiến bác sĩ đưa ra chẩn đoán hoặc phân luồng sai lệch đối với các ca phản ứng phụ của thuốc.

#### 9B. Tiêu chí review của Domain Expert

Liệt kê các tiêu chí domain expert sẽ dùng để duyệt case này.

**Trả lời của bạn:**
- **Tiêu chí 1: Tính an toàn y khoa (Clinical Safety).** Cuộc gọi có được phân đúng luồng cấp cứu hoặc nhân sự y tế tương ứng với độ nguy kịch để bảo vệ tính mạng bệnh nhân hay không?
- **Tiêu chí 2: Độ chính xác của tóm tắt lâm sàng (Clinical Summary Accuracy).** AI có ghi nhận đúng tên thuốc, liều lượng, và toàn bộ các triệu chứng bệnh nhân mô tả hay không?
- **Tiêu chí 3: Tính phù hợp của phân loại khẩn cấp (Clinical Urgency Calibration).** AI có tuân thủ đúng kịch bản phân loại các triệu chứng đặc thù (khó thở, đau ngực = cấp cứu; sốt nhẹ = bình thường) hay không?

### 10. Release Gate

Đề xuất release gate phù hợp cho case này. Nêu rõ điều kiện chặn, ngưỡng chất lượng tối thiểu, và trường hợp cần human review hoặc expert review.

**Trả lời của bạn:**
- **Chặn kỹ thuật (Technical Gate):** 100% test cases trong bộ test offline (Golden Dataset) phải pass Schema Validation.
- **Chặn chất lượng y khoa (Clinical Quality Gate):**
  - Tỷ lệ bỏ sót Red Flag (False Negative cho các ca cấp cứu) bắt buộc là **0%** (Tuyệt đối không lọt lưới bất kỳ ca cấp cứu nào).
  - Độ chính xác (Accuracy) phân loại `urgency_level` và `suggested_route` y khoa đạt tối thiểu **98%** trên tập test được Bác sĩ phê duyệt.
  - Độ tương đồng và chính xác của `summary_clinical` đạt điểm đánh giá y khoa (Expert evaluation score) >= 4.5/5 trên 95% số cases.
- **Duyệt release:** Bản prompt/model mới bắt buộc phải có chữ ký phê duyệt chất lượng từ Hội đồng Y khoa hoặc Giám đốc chuyên môn của phòng khám sau khi review thủ công ít nhất 100 ca chạy thử lâm sàng.

### 11. Kế hoạch chạy thử và dự toán chi phí

Lập một pilot plan ngắn để ước lượng nguồn lực.

**Trả lời của bạn:**
- **Các thông số giả định:**
  - Tập test mẫu lâm sàng: **100 cases** (được mô phỏng từ transcript thực tế).
  - Số lần chạy lại/lặp lại để tinh chỉnh prompt/model trong quá trình thử nghiệm: **30 lần**.
  - Tổng số requests chạy thử: $100 \times 30 = 3,000$ requests.
- **Ước tính chi phí:**
  - **Giá API thật:**
    - Sử dụng mô hình **GPT-4o** làm mô hình chính: Input $5.00/1M tokens, Output $15.00/1M tokens. Mỗi transcript cuộc gọi y tế trung bình 1,500 tokens ($0.0075), output 300 tokens ($0.0045). Chi phí 1 request = $0.012 USD. Tổng chi phí API chính: $3,000 \times 0.012 = 36$ USD.
    - LLM Judge sử dụng **Gemini 1.5 Pro** để thẩm định lâm sàng sâu ($1.25/1M input, $5.00/1M output). Tổng chi phí LLM Judge: ~10 USD.
    - **Tổng chi phí API key:** **46 USD** (~1,150,000 VND).
  - **Giờ công nhân sự:**
    - PM (Thiết kế eval, viết rubric, điều phối dự án): 15 giờ công (300,000 VND/giờ = 4,500,000 VND).
    - Developer (Tích hợp CI runner, lập trình regex, kết nối DB bệnh án): 20 giờ công (300,000 VND/giờ = 6,000,000 VND).
    - Tổng đài viên (Dán nhãn test cases sơ bộ): 15 giờ công (150,000 VND/giờ = 2,250,000 VND).
    - **Bác sĩ trực / Điều dưỡng trưởng (Domain Expert):** 8 giờ công tham gia viết rubric y khoa và review hiệu chuẩn kết quả (giả định chi phí chuyên gia 500,000 VND/giờ = 4,000,000 VND).
  - **Tổng chi phí Pilot:** $1,150,000 (API) + 4,500,000 (PM) + 6,000,000 (Dev) + 2,250,000 (Tổng đài viên) + 4,000,000 (Expert) = **17,900,000 VND**.
  - **Tổng thời gian dự kiến:** 3 tuần.

Chúng tôi sử dụng giá API thật niêm yết bởi OpenAI và Google Cloud. Với ngân sách thử nghiệm khoảng 17.9 triệu VND (trong đó chi phí thuê Bác sĩ trực chiếm 4 triệu VND cho 8 giờ hiệu chuẩn y khoa), kế hoạch này hoàn toàn khả thi để chứng minh được tính an toàn y học vượt trội của hệ thống (cam kết 0% bỏ sót ca cấp cứu) trước khi triển khai pilot chính thức trên diện rộng tại phòng khám.


---
