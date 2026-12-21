---
title: "Xây luồng đăng nhập OTP"
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
aliases: ["/5-workshop/5.4-s3-onprem/5.4.1-prepare/"]
---

## Giới hạn người có thể đăng nhập

1. Tạo dự án Supabase riêng, bật nhà cung cấp Email trong Authentication. Trong Users, tạo một người dùng bằng hộp thư bạn kiểm soát và xác nhận tài khoản thử nghiệm. Tắt đăng ký công khai và đăng nhập ẩn danh. Mọi tài khoản email đã xác nhận trong dự án này đều đọc được cùng sổ tay.
2. Lấy **Project URL** và **Publishable key** ở trang kết nối dự án. Điền vào `SUPABASE_URL` và `SUPABASE_PUBLISHABLE_KEY` trong `api/.env`. Chỉ dùng [khóa công khai](https://supabase.com/docs/guides/getting-started/api-keys) cho giao diện.
3. Trong mẫu email **Magic Link or OTP**, thêm dòng bên dưới để thư chứa mã mà người nhận có thể nhập trên trang web. Nếu cho phép người mới đăng ký về sau, cập nhật cả mẫu xác nhận đăng ký.

```html
<p>OTP {{ .Token }}</p>
```

## Đưa Resend vào luồng gửi thư

Trong Resend, thêm tên miền gửi và công bố các bản ghi DNS theo bảng hướng dẫn của tên miền. Khi trạng thái là Verified, tạo khóa chỉ có quyền gửi thư. Trong [Custom SMTP của Supabase](https://supabase.com/docs/guides/auth/auth-smtp), bật máy chủ riêng và điền bảng sau.

| Trường | Giá trị |
|---|---|
| Host | `smtp.resend.com` |
| Port | `465` |
| Username | `resend` |
| Password | Khóa gửi thư Resend |
| Sender email | Địa chỉ thuộc tên miền vừa xác minh |

Khi thử với hộp thư thành viên nhóm Supabase, bạn có thể dùng dịch vụ gửi thư mặc định với giới hạn của dự án. Để gửi cho người khác, hãy cấu hình SMTP riêng.

## Nối bước đăng nhập với API

Trong mục 5.4.4, trình duyệt gọi `signInWithOtp` cho người đã có tài khoản rồi `verifyOtp` để nhận mã phiên. Trong mục tiếp theo, FastAPI gửi mã phiên tới Supabase để xác thực trước khi tìm tài liệu. Xem [hướng dẫn OTP qua email](https://supabase.com/docs/guides/auth/auth-email-passwordless).

**Tiếp theo** · [5.4.2 · Viết FastAPI và triển khai Lambda]({{< relref "/5-Workshop/5.4-Deployment/5.4.2-Lambda" >}})
