# Checklist phát hành Viplens

## Trước khi tạo tag

- [ ] Xác nhận phiên bản, changelog và nội dung release notes.
- [ ] Chạy `flutter pub get` và kiểm tra thay đổi `pubspec.lock` có chủ đích.
- [ ] Chạy `flutter analyze` và toàn bộ `flutter test`; xử lý mọi lỗi trước khi phát hành.
- [ ] Kiểm tra luồng tạo/sửa/xóa mindmap, lưu trữ sau khi khởi động lại, ôn tập, thông báo và backup/restore.
- [ ] Kiểm tra các quyền file, dữ liệu backup sai/không tương thích, file rỗng/lớn và thông báo lỗi thân thiện.
- [ ] Xác nhận cấu hình bí mật, signing key và dữ liệu người dùng không bị commit vào repository.

## Build và kiểm thử theo nền tảng

- [ ] Android: build APK release và cài thử trên thiết bị/emulator; kiểm tra cài mới và nâng cấp.
- [ ] Web: build release; mở bản deploy thử, kiểm tra routing, tải/lưu dữ liệu và giao diện responsive.
- [ ] Windows x64: build trên Windows, giải nén ZIP trên máy thử và chạy executable với các DLL/assets đi kèm.
- [ ] Linux x64: build trên Linux, giải nén tar.gz trên môi trường sạch tương thích và chạy executable; xác nhận các thư viện runtime hệ thống được ghi rõ.
- [ ] Chỉ đánh dấu nền tảng đã xác minh khi artifact tương ứng thực sự chạy được; workflow build thành công không thay thế kiểm thử cài đặt/chạy.
- [ ] Nếu tạo iOS Simulator artifact, ghi rõ đây không phải gói cài đặt cho iPhone vật lý. Phân phối iOS thực tế cần signing/provisioning và quy trình riêng.

## Phát hành GitHub

- [ ] Đẩy tag `vX.Y.Z` để kích hoạt `.github/workflows/build-release.yml`.
- [ ] Kiểm tra toàn bộ job Android/Web, Windows, Linux và job publish đều thành công.
- [ ] Tải từng artifact từ GitHub Release, kiểm tra tên, kích thước, giải nén và chạy thử.
- [ ] Ghi rõ giới hạn/nền tảng chưa được kiểm thử trong release notes; không quảng bá artifact Simulator là bản cài iOS.
- [ ] Lưu lại URL workflow và kết quả kiểm tra sau phát hành.
