# Internal Payment Approval Workflow (n8n + AI)

> English summary first; the original Vietnamese documentation follows below.

An n8n workflow that automates internal payment requests. A webhook receives the request, AI (OpenAI) classifies the expense and extracts details from the attached document, every step is logged to Google Sheets, duplicates are caught before approval, and the request then moves through approval and a finance check, with e-mail notifications at each stage.

![Workflow](docs/workflow.png)

**Stages:** intake → AI processing (classify + extract) → approval → finance check → done.

**Run it:** import `internal_payment_workflow.json` into n8n, add OpenAI, Google Sheets and SMTP credentials, then replace the placeholders listed below (sheet ID, n8n domain, system, approver and finance e-mails).

**Stack:** n8n · OpenAI · Google Sheets · SMTP · MIT license

---

# Internal Payment Workflow - Agentic AI

Workflow n8n tự động hóa quy trình thanh toán nội bộ với AI.

## 📋 Tổng Quan

Workflow gồm 5 giai đoạn:

```
[Khởi Tạo] → [AI Processing] → [Phê Duyệt] → [FIN Kiểm Tra] → [Hoàn Thành]
```

## 🚀 Cài Đặt

### 1. Import Workflow
1. Mở n8n → **Workflows** → **Import from File**
2. Chọn file `internal_payment_workflow.json`

### 2. Cấu Hình Credentials

| Credential | Node sử dụng | Hướng dẫn |
|------------|--------------|-----------|
| **OpenAI API** | AI Classify, AI Extract | Settings → Credentials → OpenAI |
| **Google Sheets** | Save/Update History | OAuth2 với Google Cloud Console |
| **SMTP/Gmail** | Tất cả Email nodes | Cấu hình SMTP server |

### 3. Thay Đổi Cấu Hình

Tìm và thay thế các placeholder sau:

```
YOUR_GOOGLE_SHEET_ID → ID của Google Sheet (lấy từ URL)
your-n8n-domain.com → Domain n8n của bạn
payment-system@company.com → Email hệ thống
approver@company.com → Email người phê duyệt
fin-team@company.com → Email team FIN
```

### 4. Tạo Google Sheet

Tạo sheet tên `Payment_History` với các cột:
- Request ID, Created At, Requester, Email
- Expense Type, Amount, Vendor, Invoice Number
- Invoice Date, Document URL, Status, Description, Completed At

## 📨 API Request Format

```json
POST /webhook/payment-request
Content-Type: application/json

{
  "expense_type": "TX",
  "requester_email": "user@company.com",
  "requester_name": "Nguyen Van A",
  "amount": 5000000,
  "description": "Thanh toán hóa đơn VAT tháng 1/2026",
  "document_url": "https://drive.google.com/file/xxx"
}
```

## 🔄 Luồng Xử Lý

| Phase | Nodes | Mô tả |
|-------|-------|-------|
| **1. Khởi Tạo** | 1-4 | Nhận request, validate, phân loại chi phí |
| **2. AI Processing** | 5-9 | OCR chứng từ, lưu lịch sử, check trùng |
| **3. Phê Duyệt** | 10-14 | Gửi email phê duyệt, xử lý approve/reject |
| **4. FIN Review** | 15-17 | FIN kiểm tra: confirm/bổ sung/tạo lại |
| **5. Hoàn Thành** | 18-20 | Cập nhật status, gửi thông báo |

---

## 📊 Phân Tích Chi Tiết Công Dụng Của Từng Node

### 🔵 TRIGGER NODES (Khởi động workflow)

| Node | Công Dụng | Dữ Liệu Ghi Lại |
|------|-----------|-----------------|
| **1. Webhook Trigger** | Điểm vào chính - nhận request thanh toán từ form/app | Ghi nhận: IP, timestamp, request body (expense_type, amount, requester info, document URL) |
| **12. Wait Approval Webhook** | Chờ người phê duyệt click link | Ghi nhận: action (approve/reject), token, timestamp phê duyệt |
| **15. Wait FIN Response** | Chờ FIN click link quyết định | Ghi nhận: action (confirm/supplement/recreate), timestamp FIN review |

---

### 🟢 DATA PROCESSING NODES (Xử lý dữ liệu)

| Node | Công Dụng | Dữ Liệu Xử Lý |
|------|-----------|---------------|
| **2. Validate & Setup** | **Chuẩn hóa input** - tạo ID unique, format data | Tạo: `request_id`, `created_at`, copy & validate các field bắt buộc |
| **4. Parse Classification** | **Parse AI response** - chuyển text → JSON | Tạo: `expense_category` (TX/KO-TX), `classification_confidence`, `required_documents[]` |
| **6. Parse Extraction** | **Parse OCR response** - structured data | Tạo: `vendor_name`, `invoice_number`, `invoice_date`, `extracted_amount`, `extraction_confidence` |
| **10b. Create Approval Links** | **Tạo secure URLs** cho phê duyệt | Tạo: `approval_token` (random string), `approve_url`, `reject_url` |
| **17c. Confirm Payment** | **Đánh dấu hoàn thành** | Set: `status=completed`, `completed_at=timestamp` |

---

### 🟣 AI NODES (Trí tuệ nhân tạo)

| Node | Công Dụng | Input → Output |
|------|-----------|----------------|
| **3. AI Classify Expense** | **Phân loại tự động** loại chi phí | Input: `description`, `amount` → Output: `{expense_category, confidence, reason}` |
| **5. AI Extract Document** | **OCR thông minh** - đọc chứng từ | Input: `document_url` → Output: `{vendor_name, tax_code, invoice_number, amounts, items[]}` |

**Lý do cần AI:**
- Giảm nhập liệu thủ công 80%
- Phân loại chính xác dựa trên ngữ cảnh
- Đọc được nhiều format chứng từ khác nhau

---

### 📗 DATA STORAGE NODES (Lưu trữ)

| Node | Công Dụng | Hành Động |
|------|-----------|-----------|
| **7. Save to History** | **Tạo audit trail** - ghi mọi request | **APPEND** row mới vào Google Sheet với 12+ fields |
| **8. Check Duplicate** | **Phát hiện duplicate** - tránh thanh toán trùng | **READ** sheet tìm rows có cùng Invoice Number |
| **18. Update Progress** | **Cập nhật trạng thái** cuối cùng | **UPDATE** row đã có - set Status = "completed" |

**Cấu trúc Sheet lưu trữ:**
```
| Request ID | Created At | Requester | Email | Expense Type | Amount | 
| Vendor | Invoice Number | Invoice Date | Document URL | Status | Completed At |
```

---

### 📧 EMAIL NODES (Thông báo)

| Node | Công Dụng | Người Nhận | Nội Dung |
|------|-----------|------------|----------|
| **10a. Notify Duplicate** | Cảnh báo có thể trùng | Requester | ⚠️ Alert + link Continue/Cancel |
| **11. Send Approval Email** | Yêu cầu phê duyệt | Approver | Bảng thông tin + buttons Approve/Reject |
| **14a. Send Rejection Email** | Thông báo bị từ chối | Requester | ❌ Lý do từ chối |
| **14b. Send to FIN** | Gửi FIN kiểm tra | FIN Team | Bảng thông tin + 3 buttons |
| **17a. Request Supplement** | Yêu cầu bổ sung | Requester | 📝 Link upload thêm |
| **17b. Request Recreate** | Yêu cầu tạo lại | Requester | 🔄 Hướng dẫn tạo mới |
| **19. Send Completion** | Thông báo hoàn thành | ALL | ✅ Xác nhận đã thanh toán |

---

### 🔀 DECISION NODES (Phân nhánh)

| Node | Công Dụng | Điều Kiện | Các Nhánh |
|------|-----------|-----------|-----------|
| **9. Duplicate?** | Check có trùng không | `result.length > 1` | TRUE (trùng) → Notify, FALSE → Continue |
| **13. Approval Decision** | Xử lý quyết định approver | `action param` | "approve" → FIN, "reject" → Reject Email |
| **16. FIN Decision** | Xử lý quyết định FIN | `action param` | "confirm" → Complete, "supplement" → Request, "recreate" → Restart |

---

### 📈 Tổng Hợp Theo Mục Đích

| Mục Đích | Nodes | Vai Trò |
|----------|-------|---------|
| **Audit/Compliance** | 7, 8, 18 | Lưu trace đầy đủ mọi transaction |
| **Automation** | 3, 5 | AI thay thế nhập liệu thủ công |
| **Communication** | 10a, 11, 14a/b, 17a/b, 19 | Thông báo tự động đến đúng người |
| **Quality Control** | 8, 9 | Phát hiện duplicate, tránh sai sót |
| **Workflow Control** | 12, 15 | Chờ human input ở checkpoint quan trọng |
| **Data Transform** | 2, 4, 6, 10b | Chuẩn hóa và cấu trúc data |

---

### 🔗 Luồng Dữ Liệu

```
Request JSON → Validate → AI Classify → AI Extract → Save Sheet
                                                        ↓
                                              Check Duplicate
                                                   ↓    ↓
                                              [Trùng] [OK]
                                                 ↓      ↓
                                            Notify   Approval Email
                                                        ↓
                                              [Approve] / [Reject]
                                                  ↓         ↓
                                              To FIN    Rejection
                                                  ↓
                                    [Confirm] / [Supplement] / [Recreate]
                                        ↓           ↓            ↓
                                   Complete    Request More  Start Over
```

---

## ⚠️ Lưu Ý

- Cần cấu hình đầy đủ credentials trước khi kích hoạt
- Test với dữ liệu mẫu trước khi production
- Webhook URLs cần accessible từ email links

## 📞 Support

Liên hệ team IT nếu cần hỗ trợ cấu hình.
