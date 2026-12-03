---
title: "Security Lab"
description: "A personal vulnerable web app for practicing offensive and defensive security"
date: 2026-12-03
draft: false
showToc: true
tags: ["security", "lab", "docker"]
---

## Mục tiêu

Security Lab là một ứng dụng web blog/diễn đàn có lỗ hổng do chính tôi thiết kế, dùng để luyện cả kỹ năng tấn công lẫn phòng thủ. Mỗi lỗ hổng đều có phiên bản an toàn để so sánh, giúp hiểu rõ nguyên nhân và cách khắc phục.

Lab được thiết kế theo hướng tham khảo DVWA và OWASP Juice Shop, với công tắc mức bảo mật Low/Medium/High.

## Công nghệ

- Node.js / Express
- EJS
- PostgreSQL
- Docker Compose

## Lộ trình

Lab được xây theo sáu phase. Trạng thái được cập nhật khi tiến độ thay đổi.

### Phase 1: Thiết lập môi trường
Dựng ứng dụng bằng Docker Compose, kết nối Express với PostgreSQL và xây khung blog/diễn đàn.
**Trạng thái:** chưa bắt đầu

### Phase 2: Tấn công injection
Các lỗ hổng SQL injection, XSS và command injection có chủ đích, kèm phiên bản đã sửa để so sánh.
**Trạng thái:** chưa bắt đầu

### Phase 3: Xác thực và bảo mật phiên
Đăng nhập, quản lý session và các lỗi thường gặp trong phần này.
**Trạng thái:** chưa bắt đầu

### Phase 4: Kiểm soát truy cập
Phân quyền người dùng và các lỗi kiểm soát truy cập (broken access control).
**Trạng thái:** chưa bắt đầu

### Phase 5: Gia cố (hardening)
Sửa các lỗi đã biết, áp dụng cấu hình an toàn và đánh giá mức cải thiện.
**Trạng thái:** chưa bắt đầu

### Phase 6: Thử thách CTF tích hợp
Mỗi phase giấu một flag. Các flag nối thành một chuỗi thử thách, người chơi phải hoàn thành phase trước để mở phase sau.
**Trạng thái:** chưa bắt đầu