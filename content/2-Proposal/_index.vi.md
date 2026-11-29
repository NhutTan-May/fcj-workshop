---
title: "Proposal"
date: 2026-11-06
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# ImageGuard – Kiểm duyệt và gắn nhãn ảnh tự động bằng AI trên AWS Serverless

{{% notice info %}}
**Trạng thái:** Đã triển khai và kiểm thử trên AWS (`us-east-1`).
{{% /notice %}}

## 1. Tổng quan

**ImageGuard** là một ứng dụng web serverless giúp các trang rao vặt, diễn đàn hoặc câu lạc bộ sinh viên **tự động kiểm duyệt và phân loại ảnh do người dùng tải lên**. Khi người dùng đăng ảnh, hệ thống dùng dịch vụ AI thị giác máy tính **Amazon Rekognition** để:

1. **Kiểm duyệt (moderation):** phát hiện nội dung không phù hợp (bạo lực, nhạy cảm, vũ khí, chất cấm…). Ảnh vi phạm bị đánh dấu `REJECTED` và quản trị viên nhận email cảnh báo.
2. **Gắn nhãn (labeling):** với ảnh hợp lệ, tự động sinh nhãn mô tả nội dung (ví dụ *Laptop*, *Bicycle*, *Book*) để người dùng biết nhanh ảnh chứa gì và quản trị viên dễ tra cứu khi cần.

Kết quả được lưu vào **Amazon DynamoDB** và hiển thị trên giao diện web chỉ sau vài giây. Toàn bộ hệ thống chạy theo kiến trúc **hướng sự kiện (event-driven)** và **serverless**: không có máy chủ nào phải quản lý, chỉ trả tiền theo lượt sử dụng.

**Đối tượng sử dụng:**
- **Người dùng cuối:** thành viên của các trang rao vặt, diễn đàn hoặc câu lạc bộ sinh viên cần đăng ảnh và quản lý danh sách ảnh cá nhân.
- **Quản trị viên nền tảng:** người phụ trách kiểm duyệt nội dung, nhận email cảnh báo ngay khi có ảnh vi phạm.
- **Đội ngũ vận hành:** theo dõi trạng thái xử lý và sức khỏe hệ thống qua CloudWatch Dashboard và Alarms.

## 2. Vấn đề cần giải quyết

- Các nền tảng cho phép người dùng đăng ảnh (rao vặt, diễn đàn, nhóm cộng đồng) nhận rất nhiều ảnh mỗi ngày. **Duyệt tay** từng ảnh tốn nhân lực, chậm, và người duyệt phải tiếp xúc trực tiếp với nội dung độc hại.
- Nếu không kiểm duyệt, ảnh vi phạm có thể xuất hiện công khai, gây ảnh hưởng tới người dùng và uy tín nền tảng.
- Ảnh do người dùng tải lên thường **không có mô tả hay thẻ (tag)**, nên rất khó tìm lại.

**Giải pháp:** tự động hóa cả hai việc bằng AI ngay khi ảnh được tải lên. Ảnh vi phạm bị chặn trước khi hiển thị; ảnh hợp lệ được gắn nhãn mô tả nội dung.

## 3. Mục tiêu & Phạm vi

### 3.1. Mục tiêu

1. Xây dựng pipeline tự động **Upload ảnh → AI kiểm duyệt → AI gắn nhãn → Lưu trữ → Hiển thị** chạy hoàn toàn trên AWS.
2. Áp dụng **AWS Well-Architected Framework**, đặc biệt là trụ cột **Security** (IAM Least Privilege, không public tài nguyên, không hard-code credentials).
3. Giám sát đầy đủ bằng **Amazon CloudWatch** (Logs, Metrics, Alarms) và cảnh báo qua email bằng **Amazon SNS**.
4. Giữ chi phí vận hành ở mức **khoảng 8–9 USD/tháng** với kịch bản tải thực tế (mục 6).
5. Viết tài liệu **step-by-step song ngữ** để người khác có thể tự triển khai lại.

### 3.2. Tiêu chí hoàn thành (Success criteria)

| Tiêu chí | Mục tiêu đo lường |
|---|---|
| Thời gian xử lý 1 ảnh (từ lúc upload đến khi có kết quả) | ≤ 10 giây |
| Ảnh vi phạm bị chặn đúng trên bộ ảnh thử nghiệm | ≥ 90% |
| Ảnh hợp lệ bị chặn nhầm (false positive) trên bộ ảnh thử nghiệm | ≤ 10% |
| Người dùng chưa đăng nhập gọi API | Bị từ chối (HTTP 401) |
| Người dùng A xem ảnh/kết quả của người dùng B | Không thể |
| Phát hiện ảnh vi phạm | Gửi email cảnh báo cho quản trị viên |
| Bucket S3 bị truy cập trực tiếp từ Internet | Bị chặn (Block Public Access) |

### 3.3. Phạm vi

| Trong phạm vi (In scope) | Ngoài phạm vi (Out of scope) |
|---|---|
| Ảnh JPG/PNG, ≤ 5 MB | Video, GIF động |
| Kiểm duyệt nội dung + gắn nhãn tự động | **Nhận diện khuôn mặt** (dữ liệu sinh trắc học, nhạy cảm về quyền riêng tư) |
| Hiển thị trạng thái và nhãn của từng ảnh trong danh sách ảnh của chính người dùng | Tìm kiếm / lọc ảnh theo nhãn và tìm kiếm toàn văn (hướng mở rộng) |
| Đăng ký/đăng nhập bằng Amazon Cognito | Giao diện quản trị riêng, khiếu nại kết quả kiểm duyệt |
| 1 Region: **us-east-1** | Multi-Region, Disaster Recovery |

## 4. Kiến trúc giải pháp

![Sơ đồ kiến trúc ImageGuard](/fcj-workshop/images/2-proposal/imageguard-architecture.drawio.png)

*Hình 1. Sơ đồ kiến trúc ImageGuard (nhóm tự vẽ bằng draw.io với bộ AWS Architecture Icons). Số trên mũi tên tương ứng với bảng ở mục 4.2. Màu mũi tên: xanh dương – luồng upload; cam – luồng xử lý AI; xanh lá – luồng xem kết quả; xám nét đứt – giám sát; đỏ nét đứt – IAM.*

### 4.1. Các dịch vụ AWS sử dụng và lý do lựa chọn

| Dịch vụ | Vai trò trong hệ thống | Lý do lựa chọn |
|---|---|---|
| **Amazon S3** | (1) Lưu ảnh người dùng (bucket private); (2) lưu web tĩnh | Lưu trữ bền vững 99.999999999%, rẻ, phát sinh **S3 Event** để kích hoạt xử lý |
| **Amazon CloudFront** | Phân phối web tĩnh qua HTTPS, truy cập S3 qua **Origin Access Control (OAC)** | Bucket web không cần public; có HTTPS miễn phí; nằm trong Always Free (1 TB/tháng) |
| **Amazon Cognito** (User Pool) | Đăng ký, đăng nhập, cấp **JWT token** | Dịch vụ quản lý danh tính có sẵn, miễn phí tới 10.000 MAU, ứng dụng không tự lưu mật khẩu |
| **Amazon API Gateway** (HTTP API) | REST endpoint cho web; xác thực bằng **JWT Authorizer** gắn Cognito | Rẻ hơn REST API (~1 USD/1 triệu request), tích hợp sẵn Cognito |
| **AWS Lambda** (Python 3.12) | 3 hàm: `presign-upload`, `process-image`, `get-images` | Serverless, trả theo lượt chạy, tự mở rộng (scale) |
| **Amazon Rekognition** | `DetectModerationLabels` (kiểm duyệt) và `DetectLabels` (gắn nhãn) | Dịch vụ AI có sẵn mô hình, không cần tự huấn luyện; đọc ảnh trực tiếp từ S3; dùng được trên Free plan |
| **Amazon DynamoDB** (On-demand) | Lưu kết quả kiểm duyệt và nhãn theo từng người dùng | NoSQL serverless, trả theo request, độ trễ thấp, 25 GB miễn phí |
| **Amazon SQS** | **Dead-Letter Queue (DLQ)** chứa sự kiện xử lý thất bại | Không mất dữ liệu khi lỗi, có thể xử lý lại |
| **Amazon CloudWatch** | Logs, Metrics (mặc định + custom), Alarms, Dashboard | Giám sát tập trung, bắt buộc theo yêu cầu workshop |
| **Amazon SNS** | Gửi email khi có ảnh vi phạm và khi Alarm kích hoạt | Đơn giản, 1.000 email/tháng miễn phí |
| **AWS IAM** | Mỗi Lambda 1 IAM Role riêng theo Least Privilege | Nền tảng bảo mật của toàn hệ thống |

**Lý do chọn Region us-east-1:** giá thường thấp nhất trong các Region và có đầy đủ dịch vụ. Độ trễ từ Việt Nam (~200 ms) không ảnh hưởng nhiều vì web tĩnh đi qua CloudFront (có edge location tại Hà Nội và TP.HCM), còn khâu chậm nhất là bước AI xử lý ảnh. Nếu triển khai thật cho người dùng Việt Nam, nhóm sẽ cân nhắc chuyển sang Singapore (ap-southeast-1) để giảm độ trễ và đáp ứng quy định về dữ liệu cá nhân; tên Region và tài nguyên đều đặt trong biến môi trường nên không phải sửa code.

### 4.2. Luồng dữ liệu (Data flow)

Số thứ tự trong bảng trùng với số trên các mũi tên ở Hình 1.

| # | Từ → Đến | Mô tả |
|---|---|---|
| 1 | User → CloudFront → S3 `imageguard-web` | Người dùng mở web qua HTTPS. CloudFront đọc web tĩnh từ bucket private qua **Origin Access Control (OAC)** |
| 2 | User ↔ Cognito | Đăng nhập bằng Managed login (Authorization code + PKCE), nhận **JWT token** |
| 3 | User → API Gateway | Web gọi `POST /upload-url` kèm token; **JWT Authorizer** kiểm tra token trước khi cho đi tiếp |
| 3a | API Gateway → Lambda `presign-upload` | API Gateway gọi Lambda tạo link upload |
| 3b | `presign-upload` → DynamoDB | Tạo bản ghi `PENDING` rồi trả về **Presigned URL** (link upload tạm thời, hết hạn sau 5 phút) cho `uploads/{userId}/{imageId}.jpg` |
| 4 | User → S3 `imageguard-images` | Trình duyệt upload ảnh **thẳng lên S3** bằng Presigned URL (ảnh không đi qua API Gateway/Lambda) |
| 5 | S3 → Lambda `process-image` | Sự kiện **ObjectCreated** (chỉ prefix `uploads/`) gọi bất đồng bộ Lambda xử lý |
| 6 | `process-image` → Rekognition | Gọi `DetectModerationLabels`; nếu ảnh hợp lệ mới gọi tiếp `DetectLabels` (tối đa 10 nhãn, độ tin cậy ≥ 80%) |
| 6a | Rekognition → S3 `imageguard-images` | Rekognition đọc ảnh trực tiếp từ S3 (Lambda không phải tải ảnh về) |
| 7 | `process-image` → DynamoDB | Cập nhật bản ghi thành `APPROVED` (kèm nhãn) hoặc `REJECTED` (kèm lý do, khi có nhãn bị cấm với độ tin cậy ≥ 60%) |
| 8 | `process-image` → SNS → Admin | Chỉ khi ảnh bị `REJECTED` **và** bước 7 đã ghi thành công: gửi email cảnh báo cho quản trị viên |
| 9 | `process-image` → SQS DLQ | Nếu Lambda vẫn lỗi sau 2 lần thử lại, sự kiện được đưa vào **Dead-Letter Queue** để xử lý lại |
| 10 | User → API Gateway | Web gọi `GET /images` kèm token (dùng chung đường mũi tên với bước 3) |
| 10a | API Gateway → Lambda `get-images` | API Gateway gọi Lambda đọc kết quả |
| 10b | `get-images` → DynamoDB | Truy vấn **chỉ theo `userId` lấy từ claim `sub` của token**, sắp xếp ảnh mới nhất trước; ảnh **APPROVED** được hiển thị qua Presigned URL GET ngắn hạn, không public |
| 10c | User → S3 `imageguard-images` | Trình duyệt tải ảnh đã duyệt trực tiếp từ S3 bằng Presigned GET URL (5 phút); ảnh bị chặn không có URL nên không bao giờ hiển thị |
| 11 | 3 Lambda → CloudWatch | Ghi log và metric (Embedded Metric Format) |
| 12 | CloudWatch → SNS | Alarm (lỗi Lambda, DLQ có message, API 5xx…) gửi email qua SNS |
| — | IAM → 3 Lambda | Mỗi Lambda có một **IAM execution role** riêng theo Least Privilege (mục 4.3) |

### 4.3. Thiết kế bảo mật (Security pillar)

| Nguyên tắc | Cách áp dụng trong ImageGuard |
|---|---|
| **Least Privilege** | Mỗi Lambda có Role riêng. `process-image` chỉ được `s3:GetObject` trên `uploads/*`, `rekognition:DetectModerationLabels` + `rekognition:DetectLabels`, `dynamodb:UpdateItem` **đúng 1 bảng**, `sns:Publish` **đúng 1 topic**. `presign-upload` chỉ được `s3:PutObject` trên `uploads/*` và `dynamodb:PutItem`. `get-images` chỉ được `dynamodb:Query` và `s3:GetObject` |
| **Giới hạn của Rekognition** | Các API phân tích ảnh của Rekognition **không hỗ trợ giới hạn theo tài nguyên (resource-level permission)**, nên bắt buộc dùng `"Resource": "*"`. Nhóm bù lại bằng cách chỉ cho phép **đúng 2 action** cần dùng, không dùng `rekognition:*` |
| **Không public tài nguyên** | Cả 2 bucket bật **Block Public Access**. Bucket web chỉ cho CloudFront đọc qua OAC. Bucket ảnh chỉ nhận/trả ảnh qua Presigned URL ngắn hạn |
| **Xác thực & cô lập dữ liệu** | Mọi API đều yêu cầu JWT từ Cognito. `userId` luôn lấy từ claim `sub` trong token, **không** lấy từ dữ liệu client gửi lên → người dùng không xem được dữ liệu của người khác |
| **Không hard-code credentials** | Lambda dùng IAM Role (credential tạm thời do AWS tự cấp). Tên bucket/bảng/topic đưa vào **Environment variables**. Repository GitHub không chứa access key; có `.gitignore` |
| **Mã hóa** | S3 và DynamoDB mã hóa khi lưu (SSE mặc định); mọi kết nối dùng HTTPS/TLS |
| **Bảo vệ đầu vào** | Presigned URL giới hạn `Content-Type` ảnh; Lambda kiểm tra kích thước ≤ 5 MB và định dạng trước khi gọi AI |
| **Quyền riêng tư** | Không dùng tính năng nhận diện khuôn mặt; không lưu dữ liệu sinh trắc học |

> **Vì sao không đặt Lambda trong VPC/Private Subnet?** Hệ thống không có cơ sở dữ liệu hay máy chủ nào cần nằm trong mạng riêng. Lambda gọi S3, DynamoDB, Rekognition, SNS qua HTTPS và được xác thực bằng IAM. Nếu đưa Lambda vào VPC thì phải trả thêm phí NAT Gateway hoặc Interface VPC Endpoint (khoảng vài chục USD/tháng) mà không tăng thêm bảo mật đáng kể cho kiến trúc này. Nhóm ghi nhận đây là hướng mở rộng nếu có yêu cầu tuân thủ.

### 4.4. Đối chiếu với AWS Well-Architected Framework

| Trụ cột | Áp dụng |
|---|---|
| Operational Excellence | CloudWatch Logs (lưu 14 ngày), Dashboard, Alarms; tài liệu triển khai lại được |
| Security | Như mục 4.3 |
| Reliability | Kiến trúc event-driven; Lambda tự retry 2 lần; DLQ giữ sự kiện lỗi; trạng thái `PENDING/APPROVED/REJECTED/FAILED` rõ ràng |
| Performance Efficiency | Upload thẳng lên S3 bằng Presigned URL; Rekognition đọc ảnh trực tiếp từ S3 (Lambda không phải tải ảnh về); DynamoDB truy vấn theo khóa |
| Cost Optimization | 100% serverless trả theo lượt dùng; **chỉ gọi `DetectLabels` khi ảnh đã qua kiểm duyệt**; S3 Lifecycle; Logs retention 14 ngày; AWS Budgets |
| Sustainability | Không có tài nguyên chạy không tải (idle); chỉ tốn tài nguyên khi có ảnh cần xử lý |

### 4.5. Lý do chọn Amazon Rekognition

Phương án ban đầu dùng **Amazon Bedrock** để xử lý hóa đơn. Khi thử nghiệm, quota Bedrock trên tài khoản của nhóm bằng 0 và yêu cầu tăng quota không được chấp thuận. Nhóm chuyển sang **Amazon Rekognition** (dịch vụ AI có sẵn mô hình, dùng được trên tài khoản hiện tại, đã thử thành công trên Console) và giữ nguyên phần lớn kiến trúc serverless. Chi tiết sự cố được ghi lại ở mục Troubleshooting của workshop.

## 5. Kế hoạch & Timeline

Thời gian thực tập: 14/09/2026 – 14/12/2026. Hạn nộp Workshop: **30/11/2026** (theo thông báo của FCAJ).

Mỗi thành viên phải hiểu toàn bộ kiến trúc và tự giải thích được tất cả các phần, không chỉ phần mình phụ trách.

### 5.1. Timeline theo tuần

| Tuần thực tập | Thời gian | Công việc | Đầu ra |
|---|---|---|---|
| Week 7 | 26/10 – 01/11 | Chốt hướng đề tài đầu tiên (SmartDoc), viết Proposal đầu tiên, dựng website báo cáo | Proposal SmartDoc |
| Week 8 | 02/11 – 08/11 | Thử Amazon Nova Lite trên Bedrock: quota bằng 0, yêu cầu tăng quota bị từ chối | Ghi nhận sự cố, cần đổi hướng |
| Week 9 | 09/11 – 15/11 | Thử nghiệm Amazon Rekognition, chuyển đề tài sang ImageGuard, viết lại Proposal và vẽ sơ đồ kiến trúc | Proposal ImageGuard, sơ đồ kiến trúc |
| Week 10 | 16/11 – 22/11 | Triển khai Step 1–4 trên AWS (S3, DynamoDB, SNS, SQS, IAM, 3 Lambda, Cognito, API Gateway, CloudFront, CloudWatch), dự toán chi phí, viết mục 5-Workshop song ngữ | Hệ thống chạy end-to-end, bản nháp Workshop |
| Week 11 | 23/11 – 29/11 | Kiểm thử (bảo mật, batch 12 ảnh, kịch bản lỗi), bật PITR, nâng cấp giao diện web, hoàn thiện giải thích mục 5, chuẩn bị bộ file nhóm (summary `.md`, architecture `.xml`), quay video demo | Bộ file nộp nhóm, video demo |
| Week 12 | 30/11 – 06/12 | **Nộp Workshop (hạn 30/11/2026)**; chỉnh sửa theo góp ý mentor (nếu có); sau khi chấm xong, dọn dẹp tài nguyên AWS theo mục 5.7 | Workshop được duyệt, không phát sinh chi phí |
| Sau tuần 12 | 07/12 – 14/12 | Hoàn thiện toàn bộ báo cáo thực tập; kết thúc kỳ thực tập ngày 14/12/2026 | Báo cáo hoàn chỉnh |

## 6. Dự toán chi phí (Cost Estimation)

**Kịch bản tải:** một diễn đàn/trang rao vặt nhỏ nhận khoảng **3.000 ảnh/tháng** (~100 ảnh/ngày), ảnh trung bình 1 MB, khoảng 3% ảnh vi phạm, khoảng 30.000 lượt xem mỗi tháng. Region **us-east-1**, giá on-demand, **chưa trừ Free Tier/credit**.

| Dịch vụ | Giả định | Chi phí ước tính (USD/tháng) |
|---|---|---|
| Amazon Rekognition | 3.000 lượt `DetectModerationLabels` + ~2.910 lượt `DetectLabels` × 0,001 USD/ảnh | 5,91 |
| AWS Lambda | 3 function arm64, 36.000 lượt chạy × 500 ms × 256 MB | 0,07 (nằm trong Free Tier) |
| Amazon API Gateway (HTTP API) | 33.000 request | 0,03 |
| Amazon DynamoDB (On-demand) | ~6.000 WRU + 30.000 RRU, < 1 GB | 0,01 |
| Amazon S3 | 3 GB (Lifecycle 30 ngày), 3.000 PUT, 30.000 GET | 0,10 |
| Amazon CloudWatch | 5 custom metric (EMF) 1,50 + 7 alarm 0,70 + 0,1 GB log 0,05; 1 dashboard | 2,25 (nằm trong Free Tier: 10 metric, 10 alarm, 3 dashboard) |
| Amazon CloudFront | ~2 GB truyền tải, 40.000 request | 0,00 (Always Free) |
| Amazon Cognito | < 10.000 MAU | 0,00 |
| Amazon SNS, Amazon SQS | Khoảng 100 email/tin nhắn | 0,00 |
| **Tổng** | | **≈ 8,37 USD/tháng (≈ 100 USD/năm)** |

Trong giai đoạn phát triển và demo (dự kiến < 300 ảnh), chi phí Rekognition chỉ khoảng 0,60 USD; toàn bộ nằm trong credit của tài khoản.

*Link AWS Pricing Calculator:* [https://calculator.aws/#/estimate?id=5fa9c30d042e143fc2fd1f9387af56c6709e22f9](https://calculator.aws/#/estimate?id=5fa9c30d042e143fc2fd1f9387af56c6709e22f9)

> **Cập nhật sau khi triển khai (20/11/2026):** bản dự toán đầu là 6,40 USD/tháng. Khi triển khai thật, nhóm bổ sung 7 CloudWatch Alarm và 5 custom metric (EMF) để giám sát, nên phần CloudWatch tăng từ 0,27 lên 2,25 USD. Với Free Tier của tài khoản, phần này gần như bằng 0. Data transfer out khi người dùng xem ảnh (~3 GB/tháng) nằm trong 100 GB miễn phí mỗi tháng.

### Chiến lược tối ưu chi phí

- Kiến trúc **100% serverless**: không có EC2, NAT Gateway hay tài nguyên chạy 24/7.
- **Kiểm duyệt trước, gắn nhãn sau:** ảnh vi phạm không gọi `DetectLabels`, tiết kiệm một lượt gọi API cho mỗi ảnh bị chặn.
- Rekognition **đọc ảnh trực tiếp từ S3** nên Lambda chạy ngắn (~2 giây) với bộ nhớ nhỏ (256 MB).
- **S3 Lifecycle Policy** xóa ảnh sau 30 ngày (có thể đổi sang S3 Glacier nếu cần giữ lâu).
- **CloudWatch Logs retention 14 ngày**, không để mặc định "Never expire".
- **HTTP API** thay vì REST API (rẻ hơn khoảng 70%).
- **AWS Budgets** cảnh báo khi chi phí vượt 10 USD; thực hiện **Clean-up** ngay sau khi chấm.
- Khi lưu lượng lớn hơn 1 triệu ảnh/tháng, giá Rekognition tự giảm theo bậc (tiered pricing).

## 7. Rủi ro & Phương án giảm thiểu

| Rủi ro | Ảnh hưởng | Phương án giảm thiểu |
|---|---|---|
| Rekognition chặn nhầm ảnh hợp lệ hoặc bỏ sót ảnh vi phạm | Trải nghiệm người dùng kém hoặc lọt nội dung xấu | Ngưỡng tin cậy và danh mục bị cấm đặt trong biến môi trường để tinh chỉnh; đo tỉ lệ đúng/sai trên bộ ảnh thử nghiệm |
| Quota/hạn mức dịch vụ của tài khoản mới (đã xảy ra với Bedrock) | Không gọi được AI | Đã kiểm tra Rekognition chạy được trên tài khoản; retry có backoff khi bị throttling |
| Vòng lặp kích hoạt S3 → Lambda → S3 (recursive trigger) | Tốn chi phí | Chỉ trigger trên prefix `uploads/`; Lambda không ghi ngược vào S3 |
| Lộ access key lên GitHub | Mất an toàn tài khoản | Chỉ dùng IAM Role cho Lambda; `.gitignore`; kiểm tra lại trước mỗi lần commit |
| Ảnh thử nghiệm vi phạm bản quyền hoặc quá phản cảm | Vấn đề pháp lý, đạo đức | Dùng ảnh nhóm tự chụp hoặc ảnh giấy phép miễn phí; thử kiểm duyệt bằng danh mục nhẹ (rượu bia, thuốc lá, vũ khí đồ chơi) |
| Phát sinh chi phí ngoài dự kiến | Tốn credit | AWS Budgets; checklist Clean-up |
| Thiếu thời gian (còn khoảng 2 tuần) | Không kịp nộp | Phạm vi tối giản (MVP) trước, tính năng phụ làm sau; mỗi tuần có đầu ra rõ ràng |
| Thành viên chưa vững AWS | Chậm tiến độ, không trả lời được khi mentor hỏi | Học song song với làm; review chéo; mỗi người tự giải thích lại toàn bộ kiến trúc |

## 8. Kết quả kỳ vọng

- Một ứng dụng web chạy thật: đăng nhập → upload ảnh → ảnh vi phạm bị chặn kèm email cảnh báo, ảnh hợp lệ được gắn nhãn và hiển thị trong danh sách ảnh của người dùng.
- Hệ thống giám sát gồm CloudWatch Dashboard, Alarms và email cảnh báo.
- Tài liệu workshop song ngữ, có thể triển khai lại từ đầu, kèm phần Testing, Troubleshooting và Clean-up.
- Nhóm nắm vững các kiến thức thực tế: kiến trúc event-driven serverless, IAM Least Privilege, dịch vụ AI của AWS, giám sát và tối ưu chi phí, cũng như cách xử lý khi một dịch vụ bị giới hạn quota.

## 9. Hướng phát triển

- **Nâng cao độ chính xác kiểm duyệt:** tách ngưỡng tin cậy theo từng danh mục (ví dụ hạ ngưỡng `Drugs & Tobacco` để tránh bỏ sót ảnh hút thuốc) và đánh giá lại trên tập 20–50 ảnh thử nghiệm.
- **Quy trình quản trị viên duyệt lại:** đưa các ảnh `REJECTED` vào hàng chờ xác nhận thủ công nhằm giảm tác động của cảnh báo nhầm (ví dụ đồ chơi hình vũ khí).
- **Mở rộng tính năng ứng dụng:** bổ sung tìm kiếm/lọc theo nhãn, hỗ trợ định dạng PNG và trang hiển thị cộng đồng cho các ảnh đã duyệt.
- **Hạ tầng dưới dạng mã (IaC):** chuyển đổi các script CLI sang AWS SAM hoặc CloudFormation kết hợp CI/CD để triển khai tự động.
- **Tăng cường bảo vệ lớp biên:** tích hợp AWS WAF vào CloudFront khi ứng dụng phục vụ lưu lượng người dùng thật.
- **Tối ưu cho người dùng Việt Nam:** chuyển sang Region Singapore (`ap-southeast-1`) để giảm độ trễ và đáp ứng yêu cầu lưu trữ dữ liệu cá nhân.
