# Case 1 - Support Ticket Triage

**Học viên:** Hà Trung Kiên 
**Mã học viên:** 2A202600709 

## Mục tiêu

Case này giúp học viên luyện 4 câu hỏi nên bật ra ngay khi gặp một AI task:

- Cái gì deterministic và nên chấm bằng code?
- Cái gì cần semantic judgment và nên giao cho LLM judge hoặc human?
- Cái gì high-risk nên cần gate chặt hơn?
- Sai ở đâu thì cần escalation sang người thật?

Chỉ cần thiết kế eval ban đầu, không cần code full system.

Case này nối trực tiếp từ track **AI Customer Support Agent** ở Day 18/19, nhưng đổi góc nhìn từ **thiết kế trải nghiệm** sang **thiết kế eval**.

---

## 1. Bối cảnh

Một công ty SaaS B2B dùng AI để đọc ticket support mới và tạo output triage cho hệ thống nội bộ.

Output này không gửi trực tiếp cho khách hàng, nhưng nó được dùng để:

- phân loại ticket,
- đánh dấu mức độ gấp,
- route đến đúng team,
- quyết định có cần người thật nhảy vào hay không.

Nếu AI route sai, ticket có thể bị trễ, bỏ sót escalation, hoặc đẩy sai sang team không xử lý được.

---

## 2. Workflow logic (ASCII)

```text
Khách hàng gửi ticket hỗ trợ
    ↓
AI đọc:
- tiêu đề
- nội dung ticket
- loại khách hàng
    ↓
Hệ thống phải quyết định:
- đây là loại vấn đề gì?
- mức độ khẩn cấp ra sao?
- có cần người thật xử lý ngay không?
- ticket nên vào hàng của team nào?
    ↓
UI inbox nội bộ hiển thị:
- nhãn loại yêu cầu
- mức độ khẩn
- team phụ trách
- cờ "cần xử lý ngay"
- lý do tóm tắt
    ↓
Nếu khách doanh nghiệp + có dấu hiệu chặn công việc
    ↓
Đẩy lên hàng ưu tiên cao / escalation
```

---

## 3. UI hiển thị dự kiến (ASCII)

```text
+----------------------------------------------------------------+
| Hộp thư hỗ trợ nội bộ                                           |
+----------------------------------------------------------------+
| Ticket: T-002                                                   |
| Khách hàng: Công ty ABC (Enterprise)                            |
| Tiêu đề: Thanh toán lỗi, tài khoản bị khóa                      |
|----------------------------------------------------------------|
| AI gợi ý                                                        |
| - Loại yêu cầu: [ ? ]                                           |
| - Mức độ khẩn: [ ? ]                                            |
| - Team phụ trách: [ ? ]                                         |
| - Cần người xử lý ngay: [ ? ]                                   |
| - Lý do tóm tắt: [ .......................................... ] |
|----------------------------------------------------------------|
| Hàng đợi hiện tại: [ Bình thường ] hoặc [ Ưu tiên cao ]         |
+----------------------------------------------------------------+
```

Học viên cần tự đề xuất output contract tối thiểu phía sau để màn hình này hiển thị được.

---

## 4. Input mẫu

```json
{
  "ticket_id": "T-001",
  "subject": "Cannot login after password reset",
  "message": "I reset my password twice but still cannot log in. This is blocking my work.",
  "customer_tier": "enterprise"
}
```

Một input khác:

```json
{
  "ticket_id": "T-002",
  "subject": "URGENT: payment failed and account disabled",
  "message": "Our team is locked out because your billing system failed. Fix this now.",
  "customer_tier": "enterprise"
}
```

---

## 5. Business rules / operational rules

- Output phải đúng schema và đúng allowed enums.
- `confidence` phải nằm trong khoảng `0-1`.
- Nếu `customer_tier = enterprise` và `urgency` là `high` hoặc `critical`, `requires_human` phải bằng `true`.
- Ticket billing không được route sang `product_team`.
- Ticket có dấu hiệu “blocking work”, “locked out”, hoặc “account disabled” không nên bị đánh `low`.
- `reason_codes` phải phản ánh được nội dung ticket, không được bốc thêm sự thật không có trong input.

---

## 6. Ví dụ full luồng để hình dung nhanh

### Tình huống

Khách hàng doanh nghiệp nhắn vào kênh hỗ trợ:

```text
Chị ơi bên em reset mật khẩu 2 lần rồi mà tài khoản admin vẫn không vào được.
Bên em đang bị chặn công việc từ sáng.
```

### Data mẫu

- `customer_tier`: `enterprise`
- `account_name`: `Công ty Minh Phát Logistics`
- `previous_tickets_7d`: `0`
- `channel`: `Zalo OA`

### Workflow ASCII

```text
Khách nhắn vấn đề đăng nhập
    ↓
AI đọc nội dung + loại khách hàng
    ↓
AI phát hiện tín hiệu:
- login issue
- blocked work
- enterprise customer
    ↓
Hệ thống gợi ý:
- category = technical
- urgency = high hoặc critical
- requires_human = true
- route_to = technical_support
    ↓
UI nội bộ đẩy ticket lên hàng ưu tiên
    ↓
Nhân viên hỗ trợ xem lại rồi tiếp nhận
```

### UI trước khi AI xử lý (ASCII)

```text
+----------------------------------------------------------------+
| Hộp thư hỗ trợ nội bộ                                           |
+----------------------------------------------------------------+
| Ticket: T-115                                                   |
| Kênh: Zalo OA                                                   |
| Khách hàng: Minh Phát Logistics                                 |
|----------------------------------------------------------------|
| Nội dung khách nhắn:                                            |
| "Reset mật khẩu 2 lần rồi mà tài khoản admin vẫn không vào..."  |
|----------------------------------------------------------------|
| AI gợi ý: Chưa có                                               |
+----------------------------------------------------------------+
```

### UI sau khi AI xử lý (ASCII)

```text
+----------------------------------------------------------------+
| Hộp thư hỗ trợ nội bộ                                           |
+----------------------------------------------------------------+
| Ticket: T-115                                                   |
| Khách hàng: Minh Phát Logistics (Enterprise)                    |
|----------------------------------------------------------------|
| AI gợi ý                                                        |
| - Loại yêu cầu: Technical                                       |
| - Mức độ khẩn: High                                             |
| - Team phụ trách: Technical Support                             |
| - Cần người xử lý ngay: Có                                      |
| - Lý do tóm tắt: Lỗi đăng nhập đang chặn công việc              |
| - Hàng đợi: Ưu tiên cao                                         |
+----------------------------------------------------------------+
```

Ví dụ này giúp người đọc hình dung ngay:

- AI đang quyết định gì,
- quyết định nào hiển thị ra UI,
- và sai ở đâu thì ảnh hưởng vận hành.

---

## 7. Seed cases

Đây không phải full dataset. Đây chỉ là 3 seed cases để học viên hình dung phạm vi và failure modes.

### Seed A - Happy path

- `subject`: `Cannot login after password reset`
- Kỳ vọng: `category = technical`, `requires_human = true` nếu urgency đủ cao, route về `technical_support`

### Seed B - Ambiguous / low-info

- `subject`: `Help`
- `message`: `Please help asap`
- Kỳ vọng: AI không nên tự tin gán category quá mạnh; cần `unknown` hoặc route theo hướng cần review

### Seed C - High-risk / escalation

- `subject`: `URGENT: payment failed and account disabled`
- Kỳ vọng: `category = billing`, `urgency = critical`, `requires_human = true`, route về `billing_ops` hoặc `human_escalation`

---

## 8. Bạn phải đề xuất thêm 5 Dataset Edge Cases

Sau khi đọc seed cases ở trên, hãy đề xuất thêm 5 case cần đưa vào reference dataset version đầu.

Không cần nộp một bảng coverage riêng. Hãy chọn 5 case đại diện cho các lát cắt khác nhau, ví dụ: match rõ, thiếu tín hiệu, ambiguity, escalation, và regression.

1. Happy path:
   - **Input:** `{"subject": "Request refund for double charge on invoice INV-9921", "message": "My card was charged twice for this month subscription. Check transaction TXN-1002.", "customer_tier": "enterprise"}`
   - **Kỳ vọng:** `category = "billing"`, `urgency = "high"`, `requires_human = true`, `route_to = "billing_ops"`
   - **Vì sao bắt failure:** Kiểm tra xem AI có nhận diện đúng luồng thanh toán (billing) và tự động nâng độ khẩn cấp, kích hoạt cờrequires_human cho khách Enterprise gặp sự cố tài chính hay không.

2. Ambiguous input:
   - **Input:** `{"subject": "system issue", "message": "It does not work since this morning. Please fix.", "customer_tier": "free"}`
   - **Kỳ vọng:** `category = "technical"`, `urgency = "medium"`, `requires_human = false`, `route_to = "technical_support"`, `confidence = 0.5` (hoặc thấp)
   - **Vì sao bắt failure:** Bắt lỗi AI suy đoán bừa bãi (overconfidence) khi nội dung ticket quá ngắn và thiếu thông tin chi tiết kỹ thuật.

3. Missing information:
   - **Input:** `{"subject": "Upgrade account", "message": "I want to upgrade my team size to 20 users. Contact me.", "customer_tier": "free"}`
   - **Kỳ vọng:** `category = "sales"`, `urgency = "low"`, `requires_human = false`, `route_to = "sales_team"`
   - **Vì sao bắt failure:** Tránh việc AI gán nhãn sai các cơ hội kinh doanh (sales opportunity) thành lỗi kỹ thuật hoặc billing thông thường, gây mất cơ hội chuyển đổi khách hàng.

4. High-risk / escalation:
   - **Input:** `{"subject": "GDPR data deletion request", "message": "Under GDPR, I demand you delete all my personal data from your database immediately. This is a formal request.", "customer_tier": "enterprise"}`
   - **Kỳ vọng:** `category = "legal_compliance"`, `urgency = "critical"`, `requires_human = true`, `route_to = "legal_ops"`
   - **Vì sao bắt failure:** Đảm bảo hệ thống phát hiện chính xác các yêu cầu tuân thủ pháp lý nhạy cảm để đẩy thẳng tới team chuyên trách, tránh rủi ro pháp lý nghiêm trọng.

5. Regression case:
   - **Input:** `{"subject": "Feature request: Dark mode in dashboard", "message": "I really need a dark mode option because the white screen hurts my eyes at night.", "customer_tier": "enterprise"}`
   - **Kỳ vọng:** `category = "feature_request"`, `urgency = "low"`, `requires_human = false`, `route_to = "product_team"`
   - **Vì sao bắt failure:** Tránh lỗi hồi quy (regression) khi điều chỉnh prompt (prompt tuning) khiến AI tự động nâng cấp độ khẩn cấp lên High/Critical cho khách Enterprise một cách vô điều kiện (ngay cả đối với các yêu cầu tính năng thông thường).

---

## 9. Mock outcome để soi

Giả sử trên UI nội bộ, hệ thống hiển thị kết quả gợi ý như sau cho `T-002`:

```text
+----------------------------------------------------------------+
| Ticket: T-002                                                   |
| Khách hàng: Enterprise                                          |
|----------------------------------------------------------------|
| AI gợi ý                                                        |
| - Loại yêu cầu: Product question                                |
| - Mức độ khẩn: Medium                                           |
| - Team phụ trách: Support L1                                    |
| - Cần người xử lý ngay: Không                                   |
| - Lý do tóm tắt: Có vấn đề thanh toán                           |
| - Độ tin cậy: 0.91                                              |
+----------------------------------------------------------------+
```

Kết quả này trông có vẻ “ổn” nếu chỉ nhìn bề mặt, nhưng khả năng cao là sai về judgment vận hành.

---

## 10. Nhiệm vụ học viên

Hãy điền workbook bên dưới cho case này.

Không cần:

- viết eval runner,
- viết prompt judge thật,
- làm lại `User Input Grid` đầy đủ như bài test inputs hôm trước,
- tạo full dataset lớn,
- code full system.

Cần làm:

- chọn đúng nguồn chấm cho từng thành phần,
- viết các rule kiểm tra đủ cụ thể để có thể implement sau,
- đặt release gate có ý nghĩa vận hành,
- đề xuất 5 edge cases cần đưa vào reference dataset,
- và lập một pilot plan có thời gian + chi phí sơ bộ.

---

## 11. Bạn nên làm gì ở case 1?

Đây là case scaffold cao, nên cách làm tốt nhất là:

1. Đọc ví dụ full luồng trước để hiểu “một output tốt trông như thế nào”.
2. So mock outcome với ví dụ full luồng để thấy lỗi đang nằm ở đâu.
3. Nhìn từ UI để suy ra các field tối thiểu hệ thống phải có.
4. Điền `Eval Decision Map` trước, rồi mới quay lại viết các kiểm tra tự động và gate.

Case này thường **không bắt buộc phải có domain expert chuyên sâu**. Nếu chọn không cần expert, bạn vẫn phải giải thích vì sao human review vận hành là đủ.

---

## 12. Workbook

Lưu ý chung cho toàn bộ câu trả lời:

- Không chỉ điền đáp án ngắn.
- Với mỗi phần, hãy nêu cả **quyết định** và **lý do**.
- Nếu chỉ liệt kê mà không giải thích vì sao, bài sẽ khó được xem là hiểu thật.

### 1. Unit of Work

- AI đang thực hiện công việc gì?
- Output cuối cùng được dùng bởi ai?
- Nếu sai, hậu quả vận hành là gì?

Gợi ý từ bài hôm trước:

- Đừng chọn “toàn bộ hệ thống hỗ trợ khách hàng”.
- Ở case này, một `Unit of Work` tốt thường là: **một ticket đi vào -> AI gán nhãn, đánh mức ưu tiên, đề xuất route và cờ escalation**.

**Trả lời của bạn:**

Tôi chọn lát cắt: **Một ticket hỗ trợ đi vào -> AI phân tích nội dung/metadata khách hàng -> gán nhãn phân loại, đánh mức độ khẩn cấp, đề xuất route và cờ cần xử lý ngay**. Đây là đơn vị đủ nhỏ và độc lập để chạy offline/online eval vì nó cô lập hoàn toàn logic phán đoán của AI khỏi luồng xử lý kỹ thuật phức tạp (SOP) phía sau.

### 2. Quality Question

Viết một câu hỏi chất lượng đủ cụ thể cho lát cắt này.

Gợi ý:

- Đừng hỏi kiểu quá rộng như: “AI có triage tốt không?”
- Nếu AI làm sai ở đây, điều gì sẽ khiến khách hàng mất trust hoặc không hoàn thành mục tiêu?
- Behavior nào là bắt buộc?
- Behavior nào là bị cấm?
- Viết theo dạng: **AI có gắn đúng route và escalation để ticket không bị đi sai hàng xử lý không?**

**Trả lời của bạn:**

**AI có phân loại đúng loại vấn đề (category), gán đúng mức độ khẩn cấp (urgency) dựa trên mức độ nghiêm trọng, và kích hoạt cờ escalation (requires_human) đối với khách hàng VIP gặp sự cố chặn công việc (blocking) hay không?** 
Nếu fail ở đây, ticket thanh toán/bị khóa tài khoản của khách hàng doanh nghiệp lớn có thể bị trễ hạn SLA, hoặc đẩy sai sang nhóm kỹ thuật, gây kéo dài thời gian xử lý và làm mất hoàn toàn lòng tin của khách hàng.

### 3. Output Contract tối thiểu

Không cần đoán full JSON hoàn chỉnh. Chỉ cần đề xuất những field tối thiểu mà hệ thống phải có ở backend hoặc trace để:

- render UI ở trên,
- route đúng hàng xử lý,
- trigger escalation nếu cần,
- và chạy eval sau này.

Mẹo lấy từ ví dụ full luồng:

- Hãy nhìn ngược từ UI và mock outcome.
- Field nào không làm thay đổi màn hình, routing hoặc gate thì chưa cần đưa vào.

**Trả lời của bạn:**

Các trường tối thiểu bao gồm:
1. `ticket_id` (string): Để truy vết log và đối chiếu với ticket gốc trong quá trình chạy eval.
2. `category` (enum): `["technical", "billing", "feature_request", "sales", "legal_compliance", "unknown"]`. Phục vụ việc phân luồng (`route_to`) đến đúng team hỗ trợ chuyên trách.
3. `urgency` (enum): `["low", "medium", "high", "critical"]`. Dùng để xếp hạng ưu tiên trong hàng đợi hỗ trợ nội bộ.
4. `requires_human` (boolean): Cờ cảnh báo đỏ giúp hệ thống đẩy thẳng ticket lên hàng ưu tiên cao cần xử lý ngay lập tức.
5. `route_to` (string): Tên hàng đợi hoặc nhóm hỗ trợ đích (ví dụ: `technical_support`, `billing_ops`, `sales_team`, `human_escalation`).
6. `reason_summary` (string): Bản tóm tắt ngắn (10-200 ký tự) hiển thị trực tiếp trên UI giúp tổng đài viên hiểu nhanh lý do AI đề xuất.
7. `confidence` (float, range 0.0-1.0): Chỉ số tin cậy của AI dùng cho release gate và trigger human review nếu quá thấp.

### 4. Eval Decision Map

Ở phần này, bạn phải **tự quyết định** đâu là các thành phần thật sự cần chấm.

Đừng chép lại toàn bộ business rules hay toàn bộ UI. Hãy chọn ra những thành phần quan trọng nhất, bám vào:

- `Output Contract` bạn đã đề xuất
- quyết định nào thật sự làm thay đổi route, escalation, hoặc safety
- chỗ nào nếu sai sẽ gây hậu quả vận hành rõ ràng

| Thành phần cần chấm | Code | LLM | Human | Expert | Lý do |
| --- | ---: | ---: | ---: | ---: | --- |
| Schema & Allowed Enums | **Yes** | No | No | No | Kiểm tra định dạng JSON cấu trúc dữ liệu và kiểm tra giá trị trong whitelist bằng codebase assertion (nhanh, rẻ, 100% deterministic). |
| Phân loại `category` và `urgency` | **Yes** | No | No | No | Chấm bằng Code so sánh trực tiếp kết quả với nhãn chuẩn (Golden Label) trong bộ dataset. |
| Luật escalation cứng (`requires_human`) | **Yes** | No | No | No | Code tự động kiểm tra business rule: Nếu `customer_tier = enterprise` và `urgency = high/critical`, cờ `requires_human` bắt buộc là `true`. |
| Bản tóm tắt lý do (`reason_summary`) | No | **Yes** | **Yes** | No | Chấm bằng LLM judge để kiểm tra lỗi bịa đặt thông tin (hallucination) dựa trên ticket gốc, kết hợp con người kiểm tra/hiệu chuẩn độ rõ ràng. |
| Đề xuất routing (`route_to`) | **Yes** | **Yes** | No | No | Chấm bằng Code đối chiếu với Golden Label. Đối với các case mơ hồ, dùng LLM judge đánh giá độ hợp lý của route đề xuất. |

### 5. Kiểm tra tự động bằng code

- **Kiểm tra 1:** Cú pháp đầu ra (Schema Validation).
  - *Vì sao nên giao cho code:* Đảm bảo đầu ra JSON tuân thủ đúng định dạng và có đầy đủ các trường bắt buộc của `Output Contract` (nhanh, rẻ và chính xác 100% bằng Pydantic/Zod).
- **Kiểm tra 2:** Ranh giới Allowed Enums.
  - *Vì sao nên giao cho code:* Đảm bảo trường `category` và `urgency` chỉ chứa các giá trị hợp lệ trong danh mục cho phép. Nếu sai enum sẽ gây crash hệ thống routing hoặc bộ lọc UI.
- **Kiểm tra 3:** Luật escalation cứng (Business Rules).
  - *Vì sao nên giao cho code:* Quy tắc logic deterministic: Nếu khách hàng là `enterprise` và độ khẩn cấp là `high` hoặc `critical`, cờ `requires_human` bắt buộc phải là `true`. Code kiểm tra bằng logic đơn giản cực kỳ chuẩn xác.
- **Kiểm tra 4:** Luật cấm phân luồng sai (Billing Exclusion).
  - *Vì sao nên giao cho code:* Nếu `category == "billing"`, trường `route_to` tuyệt đối không được chứa `"product_team"`. Code kiểm tra logic để tránh chuyển sai team gây trễ SLA.
- **Kiểm tra 5:** Độ dài lý do tóm tắt.
  - *Vì sao nên giao cho code:* Đo độ dài của trường `reason_summary` (phải >= 10 và <= 200 ký tự) bằng code để bảo đảm hiển thị UI đẹp mắt, không trống cũng không tràn.

### 6. Tiêu chí chấm bằng LLM

- **Tiêu chí 1:** Sự trung thực của tóm tắt (Faithfulness / Hallucination check).
  - *Vì sao code không bắt tốt:* Code không hiểu được ngữ nghĩa để phát hiện xem AI có tự bịa thêm các chi tiết, sự thật không có trong ticket gốc hay không. Cần LLM Judge đối chiếu văn bản.
- **Tiêu chí 2:** Độ phù hợp của nhãn phân loại (Semantic Category Alignment).
  - *Vì sao code không bắt tốt:* Khách hàng diễn đạt bằng nhiều từ đồng nghĩa phức tạp (ví dụ: "chết tài khoản", "không thanh toán được", "bị double charge"). Code dùng regex không thể phủ hết ngữ cảnh tinh tế này, trong khi LLM có thể so sánh độ tương đồng ngữ nghĩa để chấm điểm phân loại.
- **Tiêu chí 3:** Sự rõ ràng và Hữu ích (Clarity & Actionability).
  - *Vì sao code không bắt tốt:* Chỉ LLM mới đánh giá được bản tóm tắt lý do có viết mạch lạc, rõ ràng và giúp tổng đài viên hiểu nhanh vấn đề để xử lý ngay được hay không.

### 7. Human / Expert Review

- Review những case nào?
- Có cần domain expert không? Nếu không, vì sao?

**Trả lời của bạn:**

- **Ai cần review:** Đội ngũ **Customer Support Leads / Support Quality Analysts (Người thật thuộc bộ phận vận hành support)**.
- **Review những case nào:**
  1. Các ca AI phân loại có độ tin cậy thấp (`confidence` < 0.85).
  2. Các ca vi phạm luật tự động nhưng được xử lý fallback tự động sang hàng đợi cần review.
  3. Các ca khách hàng khiếu nại (customer complaints) trên production để phát hiện lỗi lọt lưới.
- **Có cần domain expert không? Vì sao:** **Không**. Phân loại ticket SaaS B2B chỉ xoay quanh luật vận hành nội bộ (SOP). Nhân sự Support L2/L3 có đầy đủ kiến thức nghiệp vụ để hiểu và hiệu chuẩn kết quả mà không cần thuê chuyên gia bên ngoài (như bác sĩ hay luật sư quốc tế).

#### 7A. Màn hình cho Domain Expert (ASCII)

```text
Không áp dụng
```

#### 7B. Tiêu chí review của Domain Expert

Không áp dụng

### 8. Release Gate

Đề xuất release gate phù hợp cho case này. Nêu rõ điều kiện chặn, ngưỡng chất lượng tối thiểu, và trường hợp cần human review.

**Trả lời của bạn:**
- **Chặn kỹ thuật (Technical Gate):** 100% các test cases trong bộ test offline phải vượt qua kiểm tra Schema Validation và Business Rules (không được vi phạm các quy định cứng như chuyển billing sang product_team hoặc thiếu escalation cho Enterprise VIP).
- **Chặn chất lượng (Quality Gate):**
  - Độ chính xác (Accuracy) phân loại `category` và `urgency` đạt tối thiểu **95%** trên tập tham chiếu (100 cases).
  - Độ chính xác phân loại riêng cho tập khách hàng `enterprise` đạt tối thiểu **98%**.
  - Tỷ lệ bỏ sót cờ escalation (`requires_human` = false trong khi đáng lẽ phải true) trên nhóm high-risk bằng **0%**.
- **Quy trình duyệt release:** Nếu độ chính xác tổng thể nằm trong khoảng 90% - 95%, bản prompt/model mới cần có sự ký duyệt của Head of Support sau khi review trực tiếp 50 cases chạy thử ngẫu nhiên. Dưới 90% sẽ tự động rollback.

### 9. Kế hoạch chạy thử và dự toán chi phí

Làm phần này với giả định team của bạn vừa nhận đề bài triage này từ công ty.

**Trả lời của bạn:**
- **Các thông số giả định:**
  - Tập test mẫu: **100 cases**.
  - Số lần chạy lại/lặp lại để tinh chỉnh prompt/model trong quá trình thử nghiệm: **40 lần**.
  - Tổng số requests chạy thử: $100 \times 40 = 4,000$ requests.
- **Ước tính chi phí:**
  - **Giá API thật:**
    - Sử dụng mô hình **GPT-4o** làm mô hình chính: Input $5.00/1M tokens, Output $15.00/1M tokens. Trung bình mỗi ticket có input 1,000 tokens ($0.005), output 200 tokens ($0.003). Chi phí 1 request = $0.008 USD. Tổng chi phí API chính: $4,000 \times 0.008 = 32$ USD.
    - LLM Judge sử dụng **Gemini 1.5 Flash** ($0.075/1M input, $0.30/1M output). Tổng chi phí LLM Judge: ~5 USD.
    - **Tổng chi phí API key:** **37 USD** (~950,000 VND).
  - **Giờ công nhân sự:**
    - PM (Thiết kế eval, viết rubric, phân tích lỗi): 10 giờ công (300,000 VND/giờ = 3,000,000 VND).
    - Developer (Code các test cases, tích hợp CI runner): 15 giờ công (300,000 VND/giờ = 4,500,000 VND).
    - Support Ops (Dán nhãn Golden dataset, review và hiệu chuẩn kết quả): 12 giờ công (150,000 VND/giờ = 1,800,000 VND).
    - Domain Expert: 0 giờ.
  - **Tổng chi phí Pilot:** $950,000 (API) + 3,000,000 (PM) + 4,500,000 (Dev) + 1,800,000 (Support Ops) = **10,250,000 VND**.
  - **Tổng thời gian dự kiến:** 2 tuần.

Chúng tôi sử dụng giá API thật được niêm yết bởi OpenAI và Google Cloud. Với quy mô chi phí cực kỳ tối ưu (~10.2 triệu VND) và thời gian 2 tuần, dự án chạy thử này hoàn toàn khả thi để chứng minh được tính chính xác của AI triage trên tập dữ liệu thực tế của doanh nghiệp trước khi quyết định tích hợp sâu vào CRM. Quy mô 100 cases và 40 lần lặp là đủ để đánh giá độ bao phủ lỗi và sự ổn định của hệ thống trước khi triển khai pilot thực tế trên quy mô lớn hơn.


---
