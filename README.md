# Viplens

Viplens là ứng dụng Flutter giúp tạo mindmap, tổ chức ghi chú theo chủ đề và ôn tập bằng thẻ ghi nhớ theo lịch lặp lại ngắt quãng. Dữ liệu được lưu cục bộ trên thiết bị; ứng dụng có chức năng sao lưu và khôi phục để người dùng chủ động quản lý dữ liệu.

## Tính năng chính

- Tạo và quản lý mindmap, chủ đề, thư mục và nội dung ghi chú.
- Biên tập nội dung mindmap theo cấu trúc outline.
- Ôn tập flashcard và theo dõi tiến độ học.
- Nhận nhắc nhở ôn tập; mở phiên ôn tập từ thông báo.
- Sao lưu, xuất và khôi phục dữ liệu từ tệp.
- Hỗ trợ Android, Web, Windows và Linux. Mã nguồn Flutter cũng có cấu hình iOS/macOS; cần tự xác minh trên thiết bị/nền tảng tương ứng.

## Yêu cầu

- Flutter SDK (phiên bản CI/release hiện cấu hình: `3.24.0`) và Dart đi kèm.
- Android: Android SDK và Java 17.
- Windows: Visual Studio với workload **Desktop development with C++**.
- Linux: Clang, CMake, Ninja, pkg-config, GTK 3 và blkid development headers. Trên Ubuntu/Debian:

  ```sh
  sudo apt-get install clang cmake ninja-build pkg-config libgtk-3-dev libblkid-dev
  ```

## Chạy ứng dụng

```sh
git clone https://github.com/Pabhassaracitto/viplens.git
cd viplens
flutter pub get
flutter run
```

Chọn thiết bị/kết nối phù hợp bằng `flutter devices` hoặc chỉ định với `flutter run -d <device-id>`.

## Kiểm tra và build

```sh
flutter analyze
flutter test
flutter build apk --release --no-tree-shake-icons
flutter build web --release
flutter build windows --release
flutter build linux --release
```

Build desktop phải thực hiện trên hệ điều hành tương ứng. Web được tạo trong `build/web`; APK Android trong `build/app/outputs/flutter-apk/`. Các build Windows/Linux cần được đóng gói cùng runtime/dependency cần thiết theo hướng dẫn phát hành.

## Phát hành

Tạo và đẩy tag phiên bản theo mẫu `vX.Y.Z` để kích hoạt workflow GitHub Actions:

```sh
git tag vX.Y.Z
git push origin vX.Y.Z
```

Workflow tạo APK Android, Web ZIP, Windows x64 ZIP và Linux x64 tar.gz rồi đính kèm vào GitHub Release. Kiểm tra [release checklist](docs/RELEASE_CHECKLIST.md) trước khi phát hành. Bản build iOS Simulator, nếu có workflow tương ứng, chỉ dùng để thử trên Simulator và **không thể cài trực tiếp lên iPhone vật lý**.

## Đóng góp

1. Cài Flutter và các công cụ theo nền tảng.
2. Chạy `flutter pub get`, `flutter analyze` và `flutter test`.
3. Mô tả rõ thay đổi và kết quả kiểm tra trong pull request.

## Giấy phép

Kiểm tra thông tin giấy phép của dự án và các phụ thuộc trước khi phân phối lại.
