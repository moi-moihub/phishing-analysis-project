# Phishing Analysis Report - Email 1

## Thông tin chung
- Subject: [KHẨN CẤP] Phát hiện đăng nhập bất thường - Tài khoản sẽ bị khóa sau 2 giờ
- From: "Microsoft 365 Security" <security-alert@microsoft.com>
- Reply-To: support@m365-account-verify.com
- Date: Fri, 11 Dec 2026 08:14:18 +0000
- Kết luận: **Phishing (High Confidence)**

## Phân tích Header
- SPF: Fail
- DKIM: None
- DMARC: Fail (header.from=microsoft.com)
- Máy chủ gửi: mail.vps-node44.xyz (198.51.100.42)
- Nhận xét: Email không được xác thực, gửi từ VPS không liên quan đến Microsoft. From và Reply-To không khớp.

## Phân tích URL
- URL: hxxps://login.microsoftonline.com.m365-account-verify.com/auth?user=nv.an
- Domain thực: m365-account-verify.com
- Kỹ thuật: Subdomain spoofing (giả mạo login.microsoftonline.com)
- Nhận xét: Domain giả mạo Microsoft 365, dùng cảm giác khẩn cấp để lừa click.

## IOCs
- Domain: m365-account-verify.com, vps-node44.xyz
- IP: 198.51.100.42
- URL: (như trên)

## MITRE ATT&CK
- T1566.002 - Spearphishing Link
- T1204.001 - User Execution: Malicious Link

## Khuyến nghị
- Block domain m365-account-verify.com và IP 198.51.100.42
- Cảnh báo người dùng về email giả mạo Microsoft
- Không click link, không nhập thông tin đăng nhập