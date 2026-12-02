# Bài làm DevOps – ShopLite

Họ tên:Đinh Trọng An
Mã sinh viên:PTIT_HN_037
Lớp:CNTT1
Repository:[text](https://github.com/An256122006/PTIT_CNTT1_DGNL_DEVOPS_DINHTRONGAN)

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | App không kết nối được PostgreSQL; cấu hình trong `junior/docker-compose.yml`. | Service database tên `db`, nhưng app đặt `DB_HOST: postgres`, hostname `postgres` không tồn tại trong mạng Compose. | Đặt `DB_HOST: db` để trùng tên service. | `docker compose -f junior/docker-compose.yml logs app db`; sau khi sửa và chạy stack, kiểm tra `curl -i http://localhost:8080/actuator/health`. |
| 2 | Proxy Nginx có thể không khởi động hoặc không chuyển tiếp request; cấu hình trong `junior/nginx/default.conf`. | `proxy_pass` trỏ tới `shop-app:8080`, trong khi service Compose tên là `app`. | Đổi upstream thành `http://app:8080`. | `docker compose -f junior/docker-compose.yml logs proxy`; sau khi sửa và chạy stack, gọi `curl -i http://localhost:8080/actuator/health`. |
| 3 | PostgreSQL hoặc app thiếu mật khẩu khi khởi động; cấu hình ở `junior/docker-compose.yml` và `junior/.env.example`. | Compose yêu cầu cả `POSTGRES_PASSWORD` và `DB_PASSWORD`, nhưng `.env.example` chỉ khai báo `DB_PASSWORD`. | Khai báo hai biến trong `.env` với cùng mật khẩu; không commit `.env` chứa mật khẩu thật. | `docker compose -f junior/docker-compose.yml config` để kiểm tra cấu hình và cảnh báo biến; xem log bằng `docker compose -f junior/docker-compose.yml logs db app`. |
| 4 | App đôi khi khởi động trước khi PostgreSQL sẵn sàng. | `depends_on` dạng ngắn chỉ bảo đảm thứ tự khởi động container, không chờ database nhận kết nối. | Thêm healthcheck cho PostgreSQL và để service app phụ thuộc điều kiện `service_healthy`. | Khởi động stack rồi xem `docker compose -f junior/docker-compose.yml ps` và `docker compose -f junior/docker-compose.yml logs db app`; kiểm tra endpoint health sau khi các service sẵn sàng. |

### Pipeline phát hành (release.yml): lỗi phát hiện và hướng sửa

| Lỗi/thiếu sót trong file hiện tại | Hướng sửa đề xuất | Ảnh hưởng |
|---|---|---|
| Trigger đang lắng nghe branch `release-*`, không phải tag `release-*`. | Dùng `on.push.tags: ['release-*']`. Tag cần trỏ tới commit đã push lên `main`; push tag để kích hoạt workflow. | Push tag sẽ không kích hoạt cấu hình hiện tại vì trigger chỉ nhận branch. |
| Cấu hình Java là 11 thay vì 17. | Đổi `java-version` thành `'17'`. | Không khớp yêu cầu phiên bản Java của dự án. |
| `./gradlew test` chạy ở thư mục gốc, trong khi Gradle wrapper nằm trong `app`. | Đặt `defaults.run.working-directory: app` hoặc đổi lệnh test thành `cd app && ./gradlew test`. | Lệnh hiện tại không tìm thấy wrapper ở thư mục làm việc mặc định. |
| Thiếu `permissions` cho workflow; đăng nhập dùng `${{ secrets.REGISTRY_TOKEN_GITHUB }}`, secret này có thể không tồn tại. | Khai báo `permissions: contents: read, packages: write`; dùng `${{ secrets.GITHUB_TOKEN }}` làm password. | Nếu secret không được cấu hình, bước login thất bại; workflow cũng chưa khai báo quyền publish package cần thiết. |
| Build context là `.` dù Dockerfile ở `app/Dockerfile`; image đang mang tên `shoplite-km`. | Dùng `context: ./app`; đổi image thành `ghcr.io/${{ github.repository_owner }}/shoplite:${{ github.ref_name }}`. | Build có thể không tìm thấy Dockerfile ở context mặc định; tên image không đúng yêu cầu. |
| Chưa đẩy tag `latest`; chưa truyền `APP_VERSION`, nên `/api/version` có thể dùng giá trị mặc định `dev`. | Bản nâng cao: thêm tag `latest` và `build-args: APP_VERSION=${{ github.ref_name }}`. Để giá trị build arg có hiệu lực lúc chạy, cần khai báo `ARG`/`ENV APP_VERSION` trong Dockerfile; file hiện tại chưa có. | Hiện tại chưa tạo image `latest` và chưa đảm bảo endpoint trả tag release. |

Sau khi các lỗi trên được sửa, tạo tag trên commit đã push lên `main`, rồi push tag để kích hoạt workflow:

```bash
git switch main
git pull --ff-only origin main
git tag release-v1.0.0
git push origin release-v1.0.0
```

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Kiểm tra `.github/workflows/release.yml` theo yêu cầu build và publish image release. | Nêu các điểm chưa đúng: trigger branch thay vì tag, Java 11, sai thư mục Gradle, thiếu permission, dùng secret riêng, sai build context và tên image; gợi ý bổ sung tag `latest` và truyền phiên bản. | Chỉ ghi nhận lỗi và hướng sửa trong bài làm theo yêu cầu; không sửa workflow hoặc Dockerfile. |
| 2 | Rà soát cấu hình hệ thống trong `junior/` để tìm nguyên nhân Compose không chạy ổn định. | Đối chiếu tên service với `DB_HOST` và Nginx upstream, kiểm tra biến môi trường mật khẩu, đồng thời lưu ý `depends_on` không đợi PostgreSQL healthy. | Ghi lại các nguyên nhân, cách khắc phục và lệnh kiểm chứng; chỉ cập nhật tài liệu, không sửa cấu hình. |
