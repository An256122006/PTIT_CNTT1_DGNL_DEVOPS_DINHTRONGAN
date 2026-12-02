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

### Pipeline phát hành (release.yml): lỗi và cách xử lý

| Lỗi/thiếu sót ban đầu | Cách xử lý | Kết quả / việc cần làm |
|---|---|---|
| Workflow nghe push branch `release-*`, không nghe tag. | Đổi sang `on.push.tags: ['release-*']`. | Push tag `release-1` mới kích hoạt workflow. |
| Java cấu hình là 11, không đúng yêu cầu Java 17. | Chuyển `java-version` sang `'17'`. | Test/build dùng đúng Java của dự án. |
| Lệnh `./gradlew test` chạy từ thư mục gốc, nhưng wrapper nằm trong `app`. | Đặt `defaults.run.working-directory: app`. | Test chạy ở đúng thư mục dự án. |
| Thiếu quyền publish package; password dùng secret `REGISTRY_TOKEN_GITHUB` có thể không tồn tại. | Khai báo `permissions: contents: read, packages: write`; đăng nhập bằng `${{ secrets.GITHUB_TOKEN }}`. | Workflow dùng token tích hợp để publish lên GHCR. |
| Dockerfile nằm trong `app/` nhưng build context là `.`. | Đổi context sang `./app`; lấy tag từ output chuẩn hóa owner: `ghcr.io/${{ steps.normalize-owner.outputs.owner }}/shoplite-km:${{ github.ref_name }}`. | Image có tên `shoplite-km:<tag>`; test chạy trước bước publish. |
| Owner `An256122006` có chữ hoa nên tên image GHCR bị Docker từ chối vì repository phải viết thường. | Chuyển `GITHUB_REPOSITORY_OWNER` sang chữ thường và xuất qua `GITHUB_OUTPUT` ở step `normalize-owner`. | Tag image trở thành hợp lệ, ví dụ `ghcr.io/an256122006/shoplite-km:release-1`. |
| GHCR package phải được đặt public sau khi publish lần đầu. | Trong GitHub, mở **Packages > shoplite-km > Package settings > Change visibility > Public**. | Cần quyền quản lý package; chưa xác nhận thao tác này nếu chưa đăng nhập GitHub. |

Tạo tag `release-1` trên commit đã push lên `main`, rồi push tag để kích hoạt workflow:

```bash
git switch main
git pull --ff-only origin main
git tag release-1
git push origin release-1
```

Sau khi workflow chạy xanh và package được đặt public, chạy thử image:

```bash
docker run -e SPRING_PROFILES_ACTIVE=local -p 8080:8080 ghcr.io/<owner>/shoplite-km:release-1
```

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Kiểm tra và thử hoàn thiện `.github/workflows/release.yml` theo tiêu chí phát hành image `shoplite-km`. | Đổi trigger sang tag, Java 17, chạy test trong `app`, cấp quyền GHCR, đăng nhập bằng `GITHUB_TOKEN`, build từ `./app` và chuẩn hóa owner thành chữ thường. | Áp dụng các chỉnh sửa trong workflow; giữ tên image `shoplite-km` theo đề. Cần push commit/tag và đặt package public trên GitHub để xác nhận toàn bộ quy trình. |
| 2 | Rà soát cấu hình hệ thống trong `junior/` để tìm nguyên nhân Compose không chạy ổn định. | Đối chiếu tên service với `DB_HOST` và Nginx upstream, kiểm tra biến môi trường mật khẩu, đồng thời lưu ý `depends_on` không đợi PostgreSQL healthy. | Ghi lại các nguyên nhân, cách khắc phục và lệnh kiểm chứng; chỉ cập nhật tài liệu, không sửa cấu hình. |
