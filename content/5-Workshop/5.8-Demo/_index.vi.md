---
title: "Video demo"
date: 2026-11-20
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

**Sản phẩm đang chạy (Production):** <https://d2tm9q0ah83pvf.cloudfront.net/>

**Video demo (2 phút):** <https://nhuttan-may.github.io/fcj-workshop/videos/imageguard-demo.mp4>

<video controls preload="metadata" width="100%" style="max-width:960px;border-radius:8px">
  <source src="/fcj-workshop/videos/imageguard-demo.mp4" type="video/mp4">
  Trình duyệt không phát được video, vui lòng mở link MP4 ở trên.
</video>

## Nội dung trình bày trong video

| Mốc thời gian | Diễn biến demo |
|---|---|
| `0:00` | Mở trang chủ ImageGuard qua CloudFront (giao diện tiếng Anh) |
| `0:04` | Chuyển hướng sang Cognito Managed Login, đăng ký tài khoản mới bằng email với mật khẩu đạt chuẩn |
| `0:40` | Nhập mã xác nhận từ email để kích hoạt tài khoản |
| `0:52` | Đăng nhập thành công, quay lại giao diện web gồm bảng thống kê, khung tải ảnh và thư viện trống |
| `1:00` | Chọn ảnh xe máy `xe.jpg` và tải thẳng lên S3 qua Presigned URL |
| `1:20` | Sau vài giây ảnh chuyển **APPROVED**, hiển thị các nhãn (`Machine`, `Wheel`, `Motorcycle`, `Transportation`, `Vehicle`, `Scooter`) cùng thông báo nổi |
| `1:28` | Tải tiếp ảnh con dao `dao.jpg`; thư viện hiển thị trạng thái *"Đang kiểm duyệt…"* |
| `1:40` | Ảnh chuyển **REJECTED** thuộc danh mục **Violence**; hệ thống không hiển thị ảnh vi phạm |
| `1:44` | Mở Gmail kiểm tra email cảnh báo từ Amazon SNS gồm `userId`, `imageId`, `s3Key` và `blockedCategories` |
| `1:52` | Quay lại ứng dụng web: thống kê cập nhật 2 ảnh (1 đã duyệt, 1 bị chặn), thời gian hoàn tất trung bình ~3 giây |

> **Lưu ý bảo mật:** Đường dẫn hủy đăng ký (unsubscribe) của SNS trong ảnh/video email đã được làm mờ để tránh người lạ dùng link đó tắt thông báo cảnh báo của quản trị viên.

Các nội dung không xuất hiện trong video 2 phút đã được trình bày chi tiết bằng văn bản và ảnh chụp tại các mục tương ứng: kiến trúc & giải thích thiết kế ([5.3](../5.3-architecture/)), cấu hình từng dịch vụ ([5.4](../5.4-lab-guide/)), dữ liệu DynamoDB, CloudWatch, kiểm thử bảo mật & kịch bản lỗi ([5.5](../5.5-testing/)), chi phí ([5.6](../5.6-cost/)) và dọn dẹp tài nguyên ([5.7](../5.7-cleanup/)).
