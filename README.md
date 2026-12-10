# ERO-Invite-Merger (Trộn Thư Mời AI · PDF-First)

- Phiên bản hiện tại: <!-- ero-invite-merger:version:start -->`1.0.2`<!-- ero-invite-merger:version:end -->
- Gói cài đặt Windows MSI chuẩn: <!-- ero-invite-merger:package:start -->`ERO-Invite-Merger-1.0.2-windows-amd64.msi`<!-- ero-invite-merger:package:end -->
- Kênh cập nhật Zero-Code công khai: `https://github.com/phongdoingoai/ERO-Invite-Merger-Releases`

Phần mềm Windows trộn danh sách đơn vị/doanh nghiệp từ Excel (`.xlsx`, `.xlsm`, `.csv`) hoặc Word (`.docx`) vào thư mời PDF hoàn chỉnh (đã ký tên, đóng dấu đỏ, QR code), xuất mỗi đơn vị thành **1 tệp `.pdf` riêng biệt** với định dạng **Hanging-Indent Centered Block**.

## Cài đặt & Phát hành Windows

- **Bộ cài đặt Windows MSI (`perUser`, không cần quyền Admin):** `ERO-Invite-Merger-1.0.0-windows-amd64.msi` (cài đặt ứng dụng và 2 tài liệu Word hướng dẫn trong thư mục `Manuals/`).
- **Bản chạy độc lập Portable (`--onefile`):** `ERO-Invite-Merger-1.0.0-windows-amd64-portable.exe` (chạy trực tiếp không cần cài đặt).
- **Kiểm tra phiên bản dòng lệnh:** `ERO-Invite-Merger.exe --version` (xuất `ERO-Invite-Merger 1.0.0`, mã thoát `0`).
- **Tài liệu hướng dẫn Word kèm theo:** `Huong-dan-cai-dat-1.0.0.docx` và `Huong-dan-su-dung-1.0.0.docx`.

## Kiến trúc & Nguyên lý cốt lõi

1. **PDF-First Overlay (`core/`)**: Bảo toàn 100% đồ họa gốc, chữ ký, mộc đỏ và các trang sau của PDF mẫu; chỉ chèn lớp chữ `Kính gửi:  <Tên đơn vị>` bằng PyMuPDF `TextWriter` với font Unicode `Times New Roman`.
2. **Hanging-Indent Centered Block**: Toàn khối `[Kính gửi:  + Hộp tên]` được căn giữa theo trục ngang khe trống; khi tên dài xuống 2 dòng, dòng 2 thẳng lề trái với dòng 1 của phần tên (không thụt về dưới chữ `Kính gửi:`).
3. **Cổng chống tràn (`OVERFLOW_BLOCKED`)**: Mặc định giới hạn tối đa `2` dòng ở cỡ `13pt`. Nếu vượt giới hạn dòng hoặc khung an toàn, bản ghi bị gắn cờ `OVERFLOW_BLOCKED` và loại khỏi đợt xuất trừ khi người dùng chủ động chỉnh tay hoặc bật co chữ.
4. **An toàn tên tệp Windows**: Chuẩn hóa Unicode `NFC`, thay ký tự cấm (`<>:"/\|?*`) bằng `-`, cắt dấu chấm cuối tên (tránh lỗi `..pdf`) và chống trùng tên bằng hậu tố `_(2)`.

## Cài đặt môi trường

```powershell
pip install -r requirements.txt
```

## Kiểm thử tự động

```powershell
& "C:\Users\Admin\AppData\Local\Programs\Python\Python313\python.exe" -m unittest discover -s tests -v
```

## Chế độ vận hành (2 Kênh)

- **Kênh 1 — Anti Pro (MCP + Skill)**: Server JSON-RPC 2.0 qua stdio (`--mcp`) cho phép AI phân tích nguồn dữ liệu, kiểm tra ảnh vùng trống và chạy xuất hàng loạt không tốn phí API ngoài.
- **Kênh 2 — Windows Desktop App (`run.bat`)**: Giao diện `pywebview` (Editorial Studio Liquid Glass) hỗ trợ kéo-thả phân màu, API Gemini mã hóa qua Windows DPAPI, cầu nối Copy-Paste GG AI Pro Web `0đ` và chế độ Thủ công.
