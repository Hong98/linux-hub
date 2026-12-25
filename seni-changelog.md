# Changelog

## v0.26.2 — 2026-12-25 20:29 +07
- Chuyển thanh tiến trình tải **Docker Image** sang **popup** chỉ mở khi bấm tải image (hoặc khi có tiến trình đang chạy), gỡ thanh trạng thái cố định trên bảng **Danh sách Images** để không còn tự hiện lại sau khi bấm **Ẩn / Đóng**.

## v0.26.1 — 2026-12-25 20:26 +07
- Sửa cột **Ngày tải** trong danh sách **Docker Images** để hiển thị đúng thời điểm tải / gắn tag image trên máy chủ thay vì ngày build của image: lấy từ `Metadata.LastTagTime` qua `docker image inspect` kết hợp lịch sử pull do Seni tự lưu tại `/var/lib/seni/docker_pull_times.json` (chỉ fallback sang `created_at` nếu không có dữ liệu).

## v0.26.0 — 2026-12-25 20:13 +07
- **Tiến trình tải Docker Image trực tiếp (Live Pull Progress):**
  - Bổ sung backend [docker_pull.go](internal/sysadmin/docker_pull.go) và endpoint `POST /api/docker/images/pull/start`, `GET /api/docker/images/pull/status` kết nối trực tiếp Docker Engine Unix socket (`/var/run/docker.sock`) để đọc tiến độ từng layer theo thời gian thực (tự fallback sang `docker pull` CLI nếu không mở được socket).
  - Hiển thị thanh tiến trình `%`, dung lượng đã tải / tổng (`formatBytes`), số layer hoàn tất và nhật ký trực tiếp ngay trong hộp thoại **Tìm & Tải Image** lẫn phía trên bảng **Danh sách Images**.

## v0.25.9 — 2026-12-25 20:10 +07
- Bổ sung cột **Ngày tải** trong danh sách **Docker Images** (lấy trường `CreatedAt` từ `docker images` và định dạng `dd/MM/yyyy HH:mm` theo giờ địa phương).

## v0.25.8 — 2026-12-25 20:07 +07
- Việt hóa chuỗi trạng thái và thời gian tương đối trả về từ Docker CLI trong mục **Docker** (ví dụ `Up 4 days` → `Đang chạy 4 ngày`, `Exited (0) 2 hours ago` → `Đã dừng (0) 2 giờ trước`, `4 days ago` → `4 ngày trước`, `running(2)` → `Đang chạy (2)`).

## v0.25.7 — 2026-12-25 20:05 +07
- Đổi nhãn thao tác `Dòng lệnh (Console)` thành `Console` cho gọn trong mục **Docker**.

## v0.25.6 — 2026-12-25 20:03 +07
- Việt hóa toàn bộ các nhãn tiếng Anh trong mục **Docker**: thao tác Container (`Khởi động`, `Dòng lệnh (Console)`, `Khởi động lại`, `Dừng`, `Sửa (Tạo lại)`, `Nhật ký`), thao tác Compose (`Khởi chạy`, `Khởi động lại`, `Dừng (Down)`, `Nhật ký`), tiêu đề cột (`Cổng`, `Điểm gắn`, `Phạm vi`), biểu mẫu tạo/sửa Container, chi tiết Image, tìm & tải Image từ Docker Hub và hộp thoại Dọn dẹp Docker.

## v0.25.5 — 2026-12-25 19:54 +07
- Gỡ nhãn **Live** ở thẻ **Mạng (Network)** trong tab **Tổng quan**.

## v0.25.4 — 2026-12-25 19:51 +07
- Chuyển mục **Cập nhật OS** vào bên trong **Cài đặt**, đặt phía trên **Cập nhật Seni** (đồng thời hỗ trợ chuyển hướng tự động nếu phiên trước đang lưu tab `updates`).

## v0.25.3 — 2026-12-25 19:37 +07
- Áp dụng nền công nghệ Linux phiên bản tối giản (lưới kỹ thuật mờ và ánh sáng nền `emerald`/`cyan` dịu nhẹ, không kèm text 4 góc hay scanline) cho toàn bộ **Dashboard**, kết hợp hiệu ứng mờ nhẹ (`backdrop-blur-md`) trên `sidebar` và `header` để đồng bộ với màn hình **Đăng nhập** mà vẫn dễ đọc dữ liệu.

## v0.25.2 — 2026-12-25 19:33 +07
- Thiết kế lại nền màn hình **Đăng nhập** mang phong cách công nghệ Linux: lưới kỹ thuật mờ, ánh sáng nền xanh terminal (`emerald`/`cyan`), họa tiết scanline dịu mắt ở chế độ tối, dòng lệnh hệ thống (`uname`, `systemctl`, `ss`, `ufw`) cùng thanh trạng thái terminal `seni@linux:~$ ./login --secure`.

## v0.25.1 — 2026-12-25 19:31 +07
- Bổ sung nút hiển thị / ẩn mật khẩu (biểu tượng mắt) trong ô nhập mật khẩu ở màn hình **Đăng nhập**.

## v0.25.0 — 2026-12-25 18:05 +07
- **Cài đặt HTTPS (TLS) & Địa chỉ Bind:** Bổ sung cấu hình `bind_addr`, `tls_cert`, `tls_key` ngay trong tab **Cài đặt** (kèm kiểm tra cặp chứng chỉ/khóa X.509 và nút nhanh `Bind 127.0.0.1`).
- **Cảnh báo Telegram Đăng nhập Web UI:** Thêm tùy chọn `notify_auth_events` gửi thông báo bất đồng bộ khi đăng nhập thành công hoặc bị khóa tạm do rate-limit.
- **Docker Cập nhật & Recreate (1 chạm):** Bổ sung endpoint `POST /api/docker/images/update-recreate` và thao tác trên menu image để tự động pull bản mới & Recreate các container dùng image đó (giữ nguyên dữ liệu/cấu hình).
- **Cron Chạy ngay & Xem Output:** Bổ sung endpoint `POST /api/cron/run` (giới hạn 60 giây, output tối đa 32 KB), nút **Chạy ngay** và **Log** để xem kết quả lần chạy gần nhất bằng `LogsDialog`.
- **Chống quét cổng — Chặn IP thủ công:** Bổ sung endpoint `POST /api/firewall/portscan/ban` và biểu mẫu thêm IP vào danh sách chặn thủ công (hỗ trợ lý do & thời hạn phút hoặc vĩnh viễn).

## v0.24.11 — 2026-12-25 07:15 +07
- Sắp xếp lại thẻ thông tin máy chủ ở tab **Tổng quan**: đưa **Thời gian hoạt động** & **Cổng truy cập** lên trước và chuyển ô **Địa chỉ IP** xuống cuối.

## v0.24.10 — 2026-12-25 07:08 +07
- Tối ưu bố cục thẻ thông tin máy chủ trên di động ở tab **Tổng quan**: cho ô **Địa chỉ IP** chiếm trọn hàng (`col-span-2 lg:col-span-1`) kèm `whitespace-nowrap` để cả 2 IP cùng kích thước `text-sm` hiển thị thẳng hàng, không bị ngắt số; đưa **Thời gian hoạt động** và **Cổng truy cập** nằm cân đối cùng hàng bên dưới.

## v0.24.9 — 2026-12-24 20:32 +07
- Đồng bộ kích thước chữ (`text-sm font-semibold`) giữa **IP Public** và **IP Nội bộ** trên tab **Tổng quan**.

## v0.24.8 — 2026-12-24 19:44 +07
- Cải thiện hiển thị **Địa chỉ IP** trong tab **Tổng quan**:
  - Lọc bỏ các interface ảo (`docker*`, `br-*`, `veth*`, `cni*`, `flannel*`, `virbr*`, `podman*`, `tun*`, `tap*`) để không còn hiện IP cầu nối Docker (`172.17.0.1`).
  - Bổ sung lấy **IP Public** bất đồng bộ kèm cache 30 phút (qua `api.ipify.org` / `ifconfig.me/ip`), hiển thị rõ nhãn **Public** và **Nội bộ** trên từng dòng riêng (không trùng lặp khi IP trùng nhau).

## v0.24.7 — 2026-12-24 19:41 +07
- Hiển thị mỗi **Địa chỉ IP** trên một dòng riêng ở thẻ thông tin máy chủ trong tab **Tổng quan** (bỏ `truncate`) để không bị ẩn khi máy chủ có từ 2 IP trở lên.

## v0.24.6 — 2026-12-24 19:39 +07
- Sửa lỗi đăng nhập trên **Seni dev server** (`Yêu cầu bị từ chối do nguồn gốc (Origin) không hợp lệ`): đổi cấu hình Vite proxy trong `frontend/vite.config.ts` sang `changeOrigin: false` và bật `xfwd: true` để giữ nguyên header `Host` gốc và chuyển tiếp `X-Forwarded-*` (tương thích kiểm tra CSRF & WebSocket mà không giảm bảo mật backend).

## v0.24.5 — 2026-12-24 19:22 +07
- **Gia cố Bảo mật Vòng 3:**
  - Siết quyền lưu `docker-compose.yml` về `0600` trong thư mục `0700` và tệp nén tạo bởi `CompressFileEntry` (`.zip` / `.tar.gz`) về `0600`.
  - Bổ sung ghi **Audit Log** cho các thao tác đặc quyền: `process.kill`, `firewall.allow` / `delete`, `files.delete`, `cron.add` / `delete`, `ssh.key.add` / `delete`, `user.*`, `settings.telegram` và `system.reboot`.
  - Chống timing side-channel ở `handleLogin` (luôn chạy so sánh `bcrypt` giả khi sai username).
  - Bỏ qua symlink khi `ChmodFileEntry` chạy đệ quy; gọi `filepath.EvalSymlinks` khi đọc log Nginx để đảm bảo tệp thực nằm trong `/var/log/`.
  - Bổ sung `script-src 'self'` vào header `CSP`, giới hạn đọc `checkLatestFromAPTRepo` (2 MiB) và lấy dòng cuối cùng khác rỗng làm `newID` trong `RecreateContainer`.

## v0.24.4 — 2026-12-24 13:43 +07
- Bổ sung chức năng **Sửa (Recreate) Container Docker** an toàn ngay trên tab **Docker → Containers**:
  - Thêm API `GET /api/docker/inspect` và `POST /api/docker/recreate` đọc đầy đủ cấu hình hiện tại (`name`, `image`, `command`, `ports`, `volumes`, `env`, `restart`, `network`).
  - Bảo toàn dữ liệu trong toàn bộ **Volumes** (cả named volume và anonymous volume) & **Bind mounts**, đồng thời giữ nguyên cấu hình mạng (`network_mode` / networks).
  - Kiểm tra hợp lệ cấu hình mới trước khi dừng container cũ; đổi tên bản cũ làm dự phòng trước khi tạo lại, **tự động khôi phục (rollback)** bản cũ nếu tạo mới thất bại và chỉ xóa container dự phòng không kèm `-v` khi thành công.
  - Thêm nút **Sửa (Recreate)** vào menu thao tác từng container trên giao diện kèm ghi chú rõ ràng và nhật ký Audit (`docker.recreate`).

## v0.24.3 — 2026-12-24 08:06 +07
- Bổ sung ô **Command / Args** trong hộp thoại **Tạo Container mới** (mục **Docker**), cho phép truyền tham số khởi chạy sau tên image (ví dụ `-tou-accept -email ... -pass "..." -device ...`); tách tham số an toàn không qua shell, hỗ trợ dấu nháy đơn / nháy kép và ký tự thoát.

## v0.24.2 — 2026-12-24 07:22 +07
- **Gia cố Bảo mật Vòng 2:**
  - Chống bypass **Rate Limit** qua giả mạo `X-Forwarded-For`: ưu tiên `X-Real-IP` từ proxy tin cậy và duyệt ngược từ cuối `X-Forwarded-For` để lấy IP công khai thực.
  - Chặn newline injection (`\r\n`) và nâng mật khẩu tối thiểu lên **8 ký tự** khi tạo / đổi mật khẩu tài khoản Linux (`chpasswd`).
  - Tự động sinh lại `SessionKey` 32 byte nếu tệp cấu hình bị thiếu / rỗng; validate địa chỉ DNS bằng `net.ParseIP`.
  - Bổ sung `--` cho `docker rm` / `docker rmi`, chống DNS rebinding trong `fetchBearerFromWWWAuth` bằng `DialContext` kiểm tra IP thực trước khi kết nối, giới hạn kích thước đọc `ReadEnvFile` (1 MiB).
  - Ghi nhật ký Audit khi đổi port Web UI và yêu cầu xác nhận mật khẩu hiện tại khi bật 2FA TOTP (đồng bộ giao diện `SettingsTab.tsx`).

## v0.24.1 — 2026-12-23 19:48 +07
- Nâng cấp chức năng **Chỉnh Múi giờ (Timezone)** trong **Tiện ích Hệ thống → Hostname, Múi giờ & DNS**: hiển thị giờ máy chủ hiện tại kèm độ lệch múi giờ (`UTC offset`), danh sách chọn đầy đủ từ `timedatectl list-timezones` (nhóm múi giờ phổ biến ở đầu), nút chọn nhanh (`+7 Hồ Chí Minh`, `UTC`, `+8 Singapore`, `+9 Tokyo`), fallback symlink `/etc/localtime` khi không có `timedatectl`, bổ sung `--` và ghi nhật ký Audit khi cập nhật; đồng thời sửa gợi ý nhập DNS cách nhau bởi dấu phẩy.

## v0.24.0 — 2026-12-23 18:53 +07
- **Gia cố Xác thực & Phiên đăng nhập:**
  - Chặn **CSWSH** trên `/api/ws/terminal`: kiểm tra chặt `Origin` khớp `Host` và bắt buộc one-time ticket qua `POST /api/ws/ticket` trước khi mở WebSocket.
  - Bổ sung **Rate Limiting** (5 lần sai khóa 5 phút theo IP), ghi nhật ký Audit khi đăng nhập / đổi mật khẩu / tắt 2FA thất bại, chống **TOTP Replay** bằng so sánh hằng thời gian, yêu cầu mật khẩu hiện tại khi tắt 2FA và nâng độ dài mật khẩu tối thiểu lên **8 ký tự**.
  - Thu hồi token phía server khi đăng xuất; tự động xoay vòng `SessionKey` khi đổi hoặc reset mật khẩu (đăng xuất mọi phiên cũ); hỗ trợ `Secure` cookie qua HTTPS / Reverse Proxy và ẩn `username` khi chưa đăng nhập.
- **Bảo mật HTTP, TLS & Secrets:**
  - Thêm Security Headers (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `CSP`, `HSTS`), kiểm tra `Origin`/`Referer` cho mọi request thay đổi dữ liệu và giới hạn body (`MaxBytesReader`).
  - Hỗ trợ tùy chọn `bind_addr` và TLS (`--bind`, `--tls-cert`, `--tls-key` hoặc trong `config.json`), cảnh báo khi chạy HTTP công khai trên `0.0.0.0`.
  - Che (mask) `bot_token` Telegram và mật khẩu Redis trong `GET /api/settings`; hỗ trợ `seni password --stdin`; bỏ nhánh fallback cố định trong `GenerateRandomPassword`.
- **Phòng chống Injection, Giải nén an toàn & Hardening:**
  - Siết regex loại bỏ dấu `-` ở đầu và bổ sung `--` cho các lệnh hệ thống (`systemctl`, `docker`, `ping`, `traceroute`, `tracepath`, `rclone`, `tail`); kiểm tra đầu vào cho Uptime và chặn `\r\n` khi sinh file `.service`.
  - Giới hạn dung lượng giải nén (chống Zip/Tar Bomb), loại bỏ bit **Setuid / Setgid / Sticky**, kiểm tra chống symlink traversal khi giải nén / upload / restore; chuyển Basic Auth Nginx từ SHA-1 sang **SHA-512 crypt (`$6$`) / bcrypt**.
  - Chặn SSRF trong `fetchBearerFromWWWAuth`, bật lại xác thực TLS cho Uptime HTTP check, gia cố Redis (`SCAN`, giới hạn buffer RESP, hỗ trợ TLS).
  - Siết quyền tệp log / cache (`0600` / `0700`), bỏ `sh -c` trong `StartSeniUpdate`, mặc định bind `127.0.0.1` cho `seni dev on` (thêm `--public` khi cần mở ra ngoài).
  - Tạo & xác minh `SHA256SUMS.txt` khi tự cập nhật và cài đặt qua `install.sh`; ghim phiên bản `garble@v0.18.0` và `nfpm@v2.49.2` trong `Makefile` và GitHub Actions.
  - Dọn bộ nhớ `psSeenLog`, tính động vị trí chèn rule trong `SENI_PORTSCAN`, giới hạn `BanMinutes` và escape Markdown khi gửi cảnh báo Telegram.

## v0.23.6 — 2026-12-23 14:48 +07
- Đổi công tắc bật/tắt **Chống quét cổng** sang nút bấm rõ ràng (**Bật bảo vệ** / **Tắt bảo vệ**).

## v0.23.5 — 2026-12-23 14:42 +07
- Thêm mục con **Danh sách Rules** và **Chống quét cổng** vào submenu bên trái của **Tường lửa**, đồng bộ hai chiều với thanh tab ngang.

## v0.23.4 — 2026-12-23 14:39 +07
- Tối ưu màn hình **Đăng nhập** trên di động: chuyển sang `h-dvh` (`fixed inset-0 overscroll-none`) để không bị cuộn dư khi nội dung đã vừa màn hình (chỉ cuộn khi bàn phím mở hoặc màn hình quá thấp), đồng thời bổ sung nền gradient màu nhẹ dịu cho cả chế độ Sáng và Tối.

## v0.23.3 — 2026-12-23 12:00 +07
- Bổ sung tính năng **Chống quét cổng (Anti-Port-Scan)** thành tab con trong mục **Tường lửa**: dùng chain riêng `SENI_PORTSCAN` trên `iptables` (module `conntrack` & `recent`) để bắt gói quét bất thường (`NULL`, `XMAS`, `FIN`, `SYN-FIN`) và kết nối dồn dập vượt ngưỡng; hỗ trợ Whitelist IP/CIDR, tự động chặn/gỡ chặn theo thời hạn, gỡ chặn thủ công, lưu nhật ký vào Redis/RAM và cảnh báo Telegram.

## v0.23.2 — 2026-12-23 11:50 +07
- Cố định thang đo `0% – 100%` (các mốc `0%`, `25%`, `50%`, `75%`, `100%`) cho tất cả biểu đồ phần trăm tài nguyên ở **Tổng quan** và **Lịch sử Tài nguyên**.

## v0.23.1 — 2026-12-23 11:45 +07
- Giới hạn phần nhật ký thay đổi (Changelog) trong **Cài đặt → Cập nhật Seni** chỉ hiển thị **2 phiên bản gần nhất**.

## v0.23.0 — 2026-12-23 11:27 +07
- **Giám sát & Nhật ký Hệ thống:**
  - Bổ sung mục **Nhật ký & Giám sát** với 3 tab con: **Nhật ký Hệ thống** (`journalctl`, `dmesg`, `auth.log`, `syslog`, `kern.log` kèm lọc unit, mức độ, thời gian, từ khóa), **Giám sát Uptime** (HTTP/TCP/Ping tự động mỗi 60 giây, cảnh báo Telegram khi đổi trạng thái, biểu đồ lịch sử 20 lần kiểm tra) và **Lịch sử Tài nguyên** (biểu đồ CPU/RAM/Disk và mạng 24h / 7 ngày / 30 ngày, ưu tiên lưu Redis hạn chế ghi SSD).
- **Dọn dẹp & Tối ưu Lưu trữ:**
  - Bổ sung tab **Phân tích Ổ đĩa** (duyệt dung lượng thư mục kiểu `ncdu`) và **Dọn rác Hệ thống** 1 chạm (APT cache, `journalctl` > 7 ngày, `/tmp` > 7 ngày, Docker prune) trong **Tiện ích Hệ thống**.
- **Tự động hóa & Dịch vụ Nền:**
  - Nâng cấp **Sao lưu (Backup)** với lịch tự động định kỳ, xoay vòng giữ N bản mới nhất, thông báo Telegram và đẩy lên Cloud qua `rclone` (S3/R2/Drive).
  - Nâng cấp **Dịch vụ (Systemd)** cho phép tạo mới, chỉnh sửa file `.service` (`daemon-reload`, `enable`/`start`) và xóa service tùy chỉnh trực tiếp trên web.
  - Bổ sung mục **SSL & `.env`** theo dõi thời hạn chứng chỉ SSL toàn máy chủ (`/etc/letsencrypt/live`, `/etc/nginx/ssl`) và quản lý tập trung các tệp `.env` (lưu quyền `0600`).

## v0.22.8 — 2026-12-22 20:02 +07
- Sửa lỗi xung đột khóa APT (`Could not get lock /var/lib/apt/lists/lock`) khi kiểm tra và nâng cấp hệ thống đồng thời: khóa tuần tự `apt-get update` bằng `aptCheckMu`, bỏ qua khi đang nâng cấp OS, tự chờ tiến trình `apt`/`dpkg` khác giải phóng lock và bổ sung `-o DPkg::Lock::Timeout=120`.

## v0.22.7 — 2026-12-22 19:58 +07
- Sửa lỗi **Cập nhật OS** làm gián đoạn `dpkg` (`half-configured`) khi `apt-get upgrade` nâng cấp chính gói `seni`: tách tiến trình nâng cấp hệ thống chạy độc lập qua `systemd-run --no-block` (kèm fallback `Setsid`) và lưu nhật ký/trạng thái ra file để không bị tắt khi `seni.service` khởi động lại.

## v0.22.6 — 2026-12-22 18:19 +07
- Sửa lỗi mục **Cập nhật OS (`apt-get`)**: bổ sung cờ `--with-new-pkgs` để nâng cấp được các gói kernel mới (không bị `kept back` như `linux-oracle`), đồng thời phát hiện và báo cảnh báo chính xác nếu vẫn còn gói `not upgraded` thay vì báo thành công sai.

## v0.22.5 — 2026-12-22 18:13 +07
- Tăng cỡ chữ gốc trên giao diện di động từ `14px` lên `15px` (`frontend/src/index.css`), giữ nguyên `18px` trên màn hình PC.

## v0.22.4 — 2026-12-22 18:12 +07
- Sửa lỗi nhận diện và xóa rule `iptables` có thêm tùy chọn như `-m state --state NEW` hoặc `--comment` (ví dụ rule Port 22 SSH mặc định) trong mục **Tường lửa**.

## v0.22.3 — 2026-12-22 18:08 +07
- Gộp khung mở cổng và hiển thị bảng **Tường lửa** thành các hàng ngang đồng bộ trên cả PC và di động.

## v0.22.2 — 2026-12-22 18:03 +07
- Thiết kế lại giao diện **Tường lửa**: phân tách rõ **Cổng / Mục tiêu**, **Giao thức** (`TCP`/`UDP`), **Hành động** (`Cho phép`/`Chặn`/`Giới hạn`), **Nguồn**, nhãn dịch vụ phổ biến (`SSH`, `HTTP`, `HTTPS`...), thêm ô tìm kiếm/lọc rule, hiển thị dạng thẻ gọn trên di động và gom nút xóa vào menu **3 chấm (`⋮`)**.

## v0.22.1 — 2026-12-22 17:59 +07
- Gom các nút thao tác (`Start`, `Restart`, `Stop`, `Logs`) trong mục **Dịch vụ Hệ thống (Systemd)** vào menu **3 chấm (`⋮`)** nằm cùng hàng bên phải trên cả PC và di động.

## v0.22.0 — 2026-12-22 17:28 +07
- Bổ sung tích hợp **Redis Cache & Log** (thuần Go RESP client, không thêm dependency ngoài) nhằm **giảm ghi xuống SSD**:
  - Chuyển lưu **Audit Log** (`seni:audit:logs`), báo cáo **Docker Image Updates** (`seni:docker:updates`) và cache **Docker Status** (`seni:docker:status`) sang Redis / RAM (tự fallback RAM khi mất kết nối Redis, không ghi dồn xuống SSD).
  - Bổ sung khung cấu hình **Redis Cache & Log** trong **Cài đặt → Cấu hình** (bật/tắt, địa chỉ, mật khẩu, DB, kiểm tra kết nối `PING`, xem bộ nhớ & số key, xóa cache `seni:*`).

## v0.21.1 — 2026-12-22 17:18 +07
- Tối ưu tốc độ chuyển tab tức thì: áp dụng cơ chế **`keep-alive`** (ẩn bằng `hidden` thay vì hủy component khi chuyển tab, giữ nguyên phiên Terminal và thư mục File Manager), cache bất đồng bộ `docker stats` (TTL 10 giây) để tránh chặn `/api/docker`, và chỉ gọi API đúng theo sub-tab đang mở trong **Bảo mật & Users** và **Tiện ích Hệ thống**.

## v0.21.0 — 2026-12-22 16:46 +07
- **Nâng cấp Docker:** hiển thị `CPU / RAM` từng container đang chạy (`docker stats`), bổ sung nút **Dọn dẹp (Prune)**, **Console (`exec`)** trực tiếp trong popup Terminal và nút **Gán Domain** nhanh sang Reverse Proxy.
- **Nâng cấp Reverse Proxy (Nginx):** hỗ trợ xem **Access / Error Log**, chỉnh sửa trực tiếp file `.conf` (tự kiểm tra `nginx -t` & hoàn tác nếu lỗi), cấu hình **HTTP Basic Auth**, hiển thị hạn chứng chỉ SSL và nút **Gia hạn SSL** (`certbot renew`).
- **Bảo mật & Users:** bổ sung quản lý **Fail2ban** (xem Jail, danh sách IP bị chặn, gỡ chặn, cài nhanh), **Cấu hình SSH** (`/etc/ssh/sshd_config` kèm `sshd -t`), **Nhật ký thao tác (Audit Log)** và **Xác thực 2 bước (2FA TOTP)** cho tài khoản Admin Seni.
- **Sao lưu & Cảnh báo Telegram mở rộng:** thêm mục **Sao lưu (Backup)** `.tar.gz` (tạo, tải về, khôi phục, xóa) và mở rộng cảnh báo Telegram cho Container dừng đột ngột, Systemd lỗi, Docker Image có bản mới và SSL sắp hết hạn (`< 14` ngày).
- **Tiện ích Hệ thống:** bổ sung **Công cụ Mạng** (`ping`, `dns`, `traceroute`, kiểm tra TCP Port) và **Tối ưu Kernel** (bật/tắt `TCP BBR`, chỉnh `vm.swappiness`).

## v0.20.2 — 2026-12-22 12:08 +07
- Thêm tên miền `seni-dev.cui.vn` vào `server.allowedHosts` trong cấu hình Vite dev (`frontend/vite.config.ts`).

## v0.20.1 — 2026-12-22 11:58 +07
- Bổ sung hiển thị **Changelog** trực tiếp trong mục **Cài đặt → Cập nhật Seni**: tự động xuất bản kèm `seni-changelog.md` sang kho công khai `Hong98/linux-hub` trong workflow phát hành và đọc các mục thay đổi tương ứng trên Web UI.

## v0.20.0 — 2026-12-22 11:43 +07
- Bổ sung mục **Reverse Proxy (Nginx)** trong nhóm **Quản trị**:
  - Hỗ trợ cài đặt nhanh Nginx & Certbot nếu máy chủ chưa có.
  - Thêm/sửa/bật/tắt/xóa cấu hình gán Domain cho Docker hoặc dịch vụ nội bộ, tự chọn nhanh từ các Listening Ports đang mở, hỗ trợ WebSocket và kiểm tra `nginx -t` trước khi reload.
  - Tích hợp cấp/gia hạn chứng chỉ **SSL (HTTPS)** miễn phí qua Let's Encrypt (`certbot --nginx`).

## v0.19.0 — 2026-12-21 18:25 +07
- Bổ sung tính năng **tự động kiểm tra cập nhật Docker Images mỗi ngày**: tự động đối chiếu digest từ Registry (`HEAD /v2/.../manifests/...`) theo chu kỳ 24 giờ, lưu cache kết quả, hiển thị huy hiệu **Có bản mới**, nút **Kiểm tra cập nhật** thủ công và tùy chọn **Cập nhật (Pull bản mới)** trong menu 3 chấm của Image.

## v0.18.3 — 2026-12-21 16:13 +07
- Gom toàn bộ nút thao tác trong các bảng **Docker** (`Containers`, `Images`, `Volumes`, `Compose`) vào menu **3 chấm (`⋮`)** nằm cùng hàng bên phải trên cả PC và di động.

## v0.18.2 — 2026-12-21 15:59 +07
- Tự động đọc danh sách `ExposedPorts` của Docker Image khi bấm **Cài đặt** để điền sẵn vào ô **Port Mapping** (dạng `<port>:<port>`) trong hộp thoại **Tạo Container**.

## v0.18.1 — 2026-12-21 15:44 +07
- Bổ sung popup **Chi tiết Docker Hub Image** khi bấm vào tên Image trong kết quả tìm kiếm (hiển thị mô tả, số sao, lượt tải, danh sách phiên bản/tags kèm dung lượng, kiến trúc và nút **Pull** từng tag) thay vì chuyển trang sang Docker Hub.

## v0.18.0 — 2026-12-21 15:35 +07
- Bổ sung tính năng **xem chi tiết Docker Image**: bấm vào tên Image trong danh sách để mở hộp thoại hiển thị đầy đủ thông số (`docker image inspect`: ID, OS/Kiến trúc, Dung lượng, WorkingDir, Entrypoint, Cmd, Exposed Ports, Volumes, Env, Labels) kèm nút **Cài đặt**; bấm vào tên Image ở kết quả tìm kiếm để mở trang Docker Hub.

## v0.17.9 — 2026-12-21 15:21 +07
- Đặt nút **Pull** nằm cùng hàng ngang với tên Image trong danh sách kết quả tìm kiếm Docker Hub.

## v0.17.8 — 2026-12-21 15:12 +07
- Tinh gọn hộp thoại **Tìm & Tải Docker Image**: bỏ nút **Chọn** và khung nhập **Tên Image cần Pull** ở phía dưới, giữ lại nút **Pull** trực tiếp trên từng kết quả tìm kiếm.

## v0.17.7 — 2026-12-21 15:11 +07
- Cải thiện trải nghiệm nút **Chọn** trong hộp thoại **Tìm & Tải Docker Image**: tự động focus vào ô **Tên Image cần Pull** và hiển thị thông báo toast xác nhận.

## v0.17.6 — 2026-12-21 14:57 +07
- Sửa lỗi vỡ khung (tràn chiều ngang) trên màn hình di động ở hộp thoại **Tìm & Tải Docker Image**.

## v0.17.5 — 2026-12-21 14:55 +07
- Sửa lỗi màn hình trắng sau khi đăng nhập trên môi trường dev do đặt `useEffect` khóa cuộn Mobile Drawer sau câu lệnh `return` sớm theo trạng thái `auth`.

## v0.17.4 — 2026-12-21 14:52 +07
- Sửa lỗi không thể cuộn thanh điều hướng bên trái khi danh sách menu dài vượt chiều cao màn hình (bổ sung `overflow-y-auto overscroll-contain` và khóa cuộn trang nền khi mở Mobile Drawer).

## v0.17.3 — 2026-12-21 14:42 +07
- Nâng cấp mục **Docker Images**: thêm hộp thoại **Tìm & Pull Image** hỗ trợ tìm kiếm trực tiếp trên Docker Hub trước khi tải, đồng thời bổ sung nút **Cài đặt** ngay trên từng Image đã pull để mở nhanh form tạo Container.

## v0.17.2 — 2026-12-21 14:37 +07
- Sửa lỗi lệch tên trường JSON ở mục **Tiện ích Hệ thống** (`Chẩn đoán`, `Swap & Ổ đĩa`, `Cấu hình & Nguồn`) khiến cột Hạng mục, Chi tiết và thông tin Swap/phân vùng không hiển thị.

## v0.17.1 — 2026-12-21 14:15 +07
- Gom toàn bộ các nút thao tác từng dòng trong **Quản lý Tệp (File Manager)** vào menu **3 chấm (`⋮`)** gọn gàng hơn.

## v0.17.0 — 2026-12-21 14:08 +07
- Nâng cấp toàn diện **Quản lý Tệp (File Manager)**: bổ sung **Sao chép**, **Di chuyển**, **Phân quyền (Chmod)** (hỗ trợ đệ quy cho thư mục), **Xem chi tiết** (`owner:group`, quyền bát phân, kích thước, thời gian sửa đổi), **Nhảy nhanh theo đường dẫn**, và **Chọn nhiều mục** để sao chép/di chuyển/xóa hàng loạt.

## v0.16.4 — 2026-12-21 13:23 +07
- Sửa lỗi nút đóng `X` trên Mobile Drawer đè lên huy hiệu `Linux` ở đầu thanh điều hướng bên trái.

## v0.16.3 — 2026-12-21 13:21 +07
- Gỡ bỏ khung trạng thái `Agent đang hoạt động` ở cuối thanh điều hướng bên trái.

## v0.16.2 — 2026-12-21 13:20 +07
- Đổi tên mục **Cấu hình & Cảnh báo** trong sub menu **Cài đặt** thành **Cấu hình**.

## v0.16.1 — 2026-12-21 13:18 +07
- Tách mục **Cập nhật Seni** thành sub menu riêng trong nhóm **Cài đặt** (`Cấu hình & Cảnh báo` và `Cập nhật Seni`), đồng bộ cả menu trái và thanh ReUI Line Tabs ngang.

## v0.16.0 — 2026-12-21 12:59 +07
- Bổ sung **Quản lý Người dùng Linux** (`Bảo mật & Users`): liệt kê tài khoản (`UID >= 1000` & `root`), tạo tài khoản mới, đổi mật khẩu, bật/tắt quyền `sudo`, khóa/mở khóa và xóa tài khoản.
- Bổ sung **Tiện ích Hệ thống** (`Chẩn đoán`, `Swap & Ổ đĩa`, `Cấu hình & Nguồn`): kiểm tra nhanh sức khỏe máy chủ (System Doctor), xem danh sách ổ đĩa `lsblk`, tạo/xóa `/swapfile`, chỉnh sửa Hostname/Timezone/DNS và khởi động lại máy chủ.
- Nâng cấp **Quản lý Tệp (File Manager)**: hỗ trợ tìm kiếm nhanh trong thư mục, nén tệp/thư mục sang `.zip` hoặc `.tar.gz` và giải nén `.zip` / `.tar.gz` / `.tgz`.
- Tăng cường bảo vệ mã nguồn khi biên dịch: tích hợp `garble` (`-literals -tiny`) kết hợp `-trimpath -ldflags="-s -w"` để làm rối tên hàm/package, mã hóa chuỗi ký tự và xóa đường dẫn build khỏi binary Go; tắt `sourcemap` ở Vite production build.

## v0.15.1 — 2026-12-20 09:17 +07
- Sửa lỗi HTTP 404 khi kiểm tra cập nhật Seni trên Web UI (do repo `Hong98/seni` ở chế độ Private) bằng cách đọc phiên bản mới nhất trực tiếp từ kho APT công khai (`hong98.github.io/linux-hub`).

## v0.15.0 — 2026-12-20 09:04 +07
- Bổ sung mục **Phiên bản & Cập nhật Seni** trên trang **Cài đặt & Cảnh báo**: hiển thị phiên bản hiện tại, kiểm tra bản phát hành mới nhất từ GitHub và tự động cập nhật Seni trực tiếp qua Web UI kèm theo dõi nhật ký.

## v0.14.0 — 2026-12-20 08:58 +07
- Bổ sung **Quản lý Tệp (File Manager)**: duyệt thư mục, xem/sửa trực tiếp tệp cấu hình, tạo mới, đổi tên, xóa, tải lên và tải xuống.
- Bổ sung **Quản lý Cron Jobs**: xem, thêm (kèm mẫu lịch nhanh), sửa, bật/tắt và xóa tác vụ `crontab`.
- Bổ sung **Cập nhật OS (`apt` / `dnf` / `yum` / `apk`)**: kiểm tra gói có bản cập nhật và nâng cấp hệ thống ngay trên Web UI kèm log trực tiếp.
- Bổ sung **Nhật ký & SSH**: xem `journalctl` lọc theo mức độ/unit, quản lý SSH Public Key (`/root/.ssh/authorized_keys`) và lịch sử đăng nhập (`last`), đồng bộ submenu trái với ReUI Line Tabs ngang.

## v0.13.2 — 2026-12-20 08:44 +07
- Đổi tên mục điều hướng và tiêu đề trang `Web Terminal` thành `Terminal`.

## v0.13.1 — 2026-12-20 07:52 +07
- Tăng tỉ lệ hiển thị gốc trên màn hình PC (`>= 768px`) lên `18px` cho to rõ, dễ nhìn hơn; giữ nguyên `14px` trên di động.

## v0.13.0 — 2026-12-20 07:42 +07
- Bổ sung quản lý **Docker Compose** (Stacks): tạo/sửa file `docker-compose.yml` tại `/var/lib/seni/compose/<name>`, chạy `Up (-d)`, `Restart`, `Down`, xem `Logs` và `Xóa` stack; đồng bộ cả ở submenu trái và thanh **Line Tabs** ngang.

## v0.12.7 — 2026-12-20 07:39 +07
- Bỏ giới hạn chiều cao cuộn riêng bên trong các bảng ở **Tiến trình**, **Dịch vụ Systemd** và **Tường lửa** để hiển thị toàn trang tự nhiên.

## v0.12.6 — 2026-12-20 07:33 +07
- Tự động cuộn căn giữa tab đang chọn trong `TabsList` (`tabs.tsx`) để các tab ở rìa như `Networks` không bị khuất khi chọn trên màn hình nhỏ.

## v0.12.5 — 2026-12-20 07:31 +07
- Đồng bộ cả hai chiều giữa submenu bên trái và **Line Tabs** ngang ở trang **Tiến trình** & **Docker** (chọn ở tab ngang hay menu trái đều đồng bộ tức thì).
- Thêm `.no-scrollbar` ẩn thanh cuộn cho thanh tab ngang nhưng vẫn cho phép vuốt/cuộn mượt trên màn hình nhỏ.

## v0.12.4 — 2026-12-20 07:28 +07
- Đưa 4 mục của **Docker** (`Containers`, `Images`, `Volumes`, `Networks`) thành submenu xổ xuống ở menu trái; tự động mở rộng khi đang chọn mục con và đóng gọn khi chuyển sang tab khác.

## v0.12.3 — 2026-12-20 07:25 +07
- Tự động đóng submenu **Tiến trình** ở menu trái khi chuyển sang các tab khác không thuộc submenu này; chỉ giữ mở khi đang xem `Tiến trình hệ thống` hoặc `Listening Ports`.

## v0.12.2 — 2026-12-20 06:33 +07
- Chuyển thanh tab **Docker** sang kiểu **ReUI Line Tabs** (`variant="line"` kèm icon + badge đếm trên 1 hàng ngang có gạch chân nổi bật) và sửa selector `data-[state=active]` trong `tabs.tsx` cho Tailwind v4.

## v0.12.1 — 2026-12-20 06:28 +07
- Sửa lỗi layout `Tabs` trong `tabs.tsx` khiến thanh tab và nội dung bị xếp ngang cạnh nhau, đồng thời chia tab `Docker` thành lưới 2x2 cân đối trên di động và 1 hàng ngang gọn trên PC.

## v0.12.0 — 2026-12-20 06:25 +07
- Mở rộng toàn diện chức năng **Quản lý Docker**: thêm **Tạo Container** (`docker run -d` với Tên, Image, Port, Volume, Biến môi trường, Chính sách Restart), **Xóa Container**, **Pull / Xóa Image**, **Xóa Volume** và xem danh sách **Networks** theo dạng 4 tab (`Containers`, `Images`, `Volumes`, `Networks`).

## v0.11.1 — 2026-12-20 06:06 +07
- Tối ưu hiệu năng khi mở popup (`AlertDialog`, `Dialog`, mobile drawer): bỏ hiệu ứng `backdrop-blur` gây nặng GPU, bỏ `animate-ping` chạy liên tục ở nền và bọc `React.memo` cho các tab con để tránh re-render theo chu kỳ 2.5s của `fetchStats()`.

## v0.11.0 — 2026-12-20 06:04 +07
- Thay thế toàn bộ hộp thoại `confirm()` / `alert()` mặc định của trình duyệt bằng **Popup xác nhận (`AlertDialog` / `ConfirmDialog`)** và **Toast thông báo (`Sonner`)** đồng bộ theo chuẩn ReUI / shadcn trên tất cả các trang quản trị (`Tiến trình`, `Dịch vụ Systemd`, `Tường lửa`, `Docker`, `Cài đặt & Cảnh báo`).

## v0.10.0 — 2026-12-19 09:51 +07
- Bổ sung chức năng **Cài đặt Docker** / **Khởi động Docker** trực tiếp trên Web UI kèm khung theo dõi nhật ký cài đặt theo thời gian thực (`/api/docker/install`, `/api/docker/install/status`).
- Sửa lại đường dẫn điều khiển Docker container (`/api/docker/control`) và tham số lấy log (`lines`) trên giao diện `DockerTab` cho khớp với backend.

## v0.9.12 — 2026-12-19 09:46 +07
- Lưu tab hiện tại vào `sessionStorage` để giữ nguyên tab khi tải lại trang (F5/Reload); tự động mở tab **Tổng quan** khi mở phiên mới hoặc đăng nhập mới.

## v0.9.11 — 2026-12-19 09:42 +07
- Sửa lỗi **Web Terminal** ngắt kết nối ngay: sửa đúng đường dẫn `/api/ws/terminal`, gửi dữ liệu bàn phím trực tiếp thay vì bọc JSON, và xử lý `ArrayBuffer` (`Uint8Array`) cho luồng dữ liệu nhị phân từ PTY.

## v0.9.10 — 2026-12-19 09:35 +07
- Cho phép bấm vào tên máy chủ trên thanh header hoặc logo `Seni` để quay nhanh về tab **Tổng quan**.

## v0.9.9 — 2026-12-19 09:28 +07
- Giữ nguyên các nhóm menu trái (`Giám sát`, `Quản trị`, `Hệ thống`) như cũ và chuyển mục **Tiến trình** thành submenu xổ xuống gồm 2 mục con: **Tiến trình hệ thống** & **Listening Ports**.

## v0.9.8 — 2026-12-19 09:26 +07
- Chuyển các nhóm điều hướng ở menu trái (`Giám sát`, `Quản trị`, `Hệ thống`) sang dạng **submenu xổ xuống** có hiệu ứng đóng/mở mượt mà và đường kẻ nhánh phân cấp.

## v0.9.7 — 2026-12-19 09:21 +07
- Tăng lại cỡ chữ gốc lên `16px` trên màn hình PC (`>= 768px`) và giữ nguyên `14px` trên di động.

## v0.9.6 — 2026-12-19 09:14 +07
- Bổ sung hướng dẫn lệnh `seni dev on | off | status` vào `README.md`.

## v0.9.5 — 2026-12-19 07:42 +07
- Bổ sung lệnh CLI `seni dev on | off | status` giúp tự động bật/tắt Vite dev server (cổng `4321`), tự proxy `/api` về port Seni hiện tại và tự mở/đóng port tường lửa tương ứng.

## v0.9.4 — 2026-12-19 07:40 +07
- Bổ sung cấu hình dev server trên cổng `4321` kèm proxy `/api` (hỗ trợ WebSocket) về backend Seni trong `frontend/vite.config.ts` để test nóng (HMR).

## v0.9.3 — 2026-12-19 07:36 +07
- Thiết kế lại danh sách rule trên trang **Quản lý Tường lửa** bằng `Frame` + `Table` (cột số thứ tự, nội dung rule, thao tác căn phải) đồng bộ với trang **Tiến trình**.

## v0.9.2 — 2026-12-19 07:34 +07
- Đổi tên mục điều hướng và tiêu đề trang `Tiến trình & Port` thành `Tiến trình`.

## v0.9.1 — 2026-12-19 07:32 +07
- Tối ưu bố cục danh sách và nút thao tác trên trang **Dịch vụ Systemd** & **Docker**: hiển thị dạng thẻ gọn trên điện thoại, căn 1 hàng ngang kèm icon trên máy tính và chỉ hiển thị nút phù hợp với trạng thái (`Start` khi dừng; `Restart` + `Stop` khi đang chạy).

## v0.9.0 — 2026-12-19 07:15 +07
- Tích hợp chính thức hệ thống component **ReUI (`@reui`)** và **shadcn/ui** (`Frame`, `FramePanel`, `Badge`, `Alert`, `Tabs`, `Skeleton`, `Separator`, `Dialog`, `Table`, `Switch`, `Progress`, `Button`, `Input`) qua `components.json` và `tw-animate-css`.
- Thiết kế lại toàn bộ các trang quản trị (Đăng nhập, Tổng quan, Tiến trình & Port, Dịch vụ Systemd, Tường lửa, Docker, Web Terminal, Cài đặt) theo phong cách hiện đại với hiệu ứng chuyển cảnh mượt mà.

## v0.8.2 — 2026-12-19 06:32 +07
- Bổ sung hiệu ứng chuyển cảnh mượt mà khi chuyển tab, đóng/mở hộp thoại nhật ký, trượt menu mobile, phản hồi nút bấm (`active:scale`), biểu đồ chuyển động mượt, skeleton loading và chỉ báo trạng thái Live.

## v0.8.1 — 2026-12-19 06:30 +07
- Thu nhỏ cỡ chữ gốc (`14px`) và tinh chỉnh khoảng cách Card, Table, Sidebar, Header cho gọn gàng, mật độ hiển thị cân đối hơn.

## v0.8.0 — 2026-12-19 06:18 +07
- Thiết kế lại toàn bộ giao diện Web UI theo phong cách **Vercel / Linear** tối giản, độ tương phản cao (Sáng `#FAFAFA`/`#FFFFFF`/`#09090B` và Tối `#09090B`/`#111113`/`#FAFAFA`), dùng `tabular-nums` cho số liệu realtime và bảng màu biểu đồ sắc nét.

## v0.7.0 — 2026-12-19 03:10 +07
- Thiết kế lại toàn bộ giao diện Web UI theo phong cách tối giản tông giấy ấm (nền `#F5F4EF`, thẻ trắng viền mảnh `#E6E3DA`, điểm nhấn cam đất `#C86D51`, thanh tiến trình mảnh và badge dạng pill) kèm chế độ Tối tông ấm đồng bộ.
- Gom khối thông số máy chủ trên trang Tổng quan thành bảng thông số liền mạch với đường kẻ phân tách mảnh.

## v0.6.1 — 2026-12-18 23:52 +07
- Hỗ trợ hiển thị nút **Xóa** rule tường lửa trên Web UI cho cả `iptables` và `firewalld` (trước đó chỉ nhận diện định dạng của `ufw`).

## v0.6.0 — 2026-12-18 12:35 +07
- Chuyển toàn bộ giao diện Web UI sang **React + Tailwind CSS** kết hợp **ReUI & shadcn** (Radix UI, Lucide Icons, Chart.js, xterm.js) đóng gói trực tiếp vào binary Go không phụ thuộc CDN.
- Cập nhật quy trình build trên `Makefile` và GitHub Actions tự động biên dịch frontend trước khi build binary và gói `.deb` / `.rpm`.

## v0.5.4 — 2026-12-18 12:25 +07
- Bỏ hiển thị port khỏi thanh header và chuyển xuống mục `Tổng quan Hệ thống`.

## v0.5.3 — 2026-12-18 12:05 +07
- Chuẩn hóa toàn bộ giao diện Web UI sang thành phần gốc của **DaisyUI** (`card`, `stats`, `navbar`, `breadcrumbs`, `menu`, `join`, `table-zebra`, `modal`) và loại bỏ CSS tùy chỉnh.

## v0.5.2 — 2026-12-18 12:03 +07
- Thiết kế lại menu trái bằng thành phần `menu` của **DaisyUI** kết hợp bộ icon **Lucide**, phân nhóm rõ ràng (`Giám sát`, `Quản trị`, `Hệ thống`).

## v0.5.1 — 2026-12-18 12:01 +07
- Hiển thị thông báo chi tiết hơn trong `seni update` (phiên bản hiện tại, đang ở bản mới nhất hay đã cập nhật từ phiên bản cũ lên phiên bản mới).

## v0.5.0 — 2026-12-18 11:56 +07
- Thiết kế lại giao diện Web UI theo phong cách **Cloudflare Dashboard** (tông sáng tinh gọn, điểm nhấn cam `#F38020`, biểu đồ dạng vùng và nút chuyển đổi Sáng / Tối).

## v0.4.0 — 2026-12-18 11:48 +07
- Nâng cấp toàn bộ giao diện Web UI sang **Tailwind CSS + DaisyUI** với thanh điều hướng đa tab và biểu đồ realtime (Chart.js).
- Bổ sung trang quản lý **Tiến trình & Port** (Kill process, Listening ports), **Dịch vụ Systemd** (Start/Stop/Restart/Logs), **Web Terminal** (`xterm.js` + WebSocket PTY), **Tường lửa**, **Docker** và **Cảnh báo Telegram**.

## v0.3.0 — 2026-12-18 11:33 +07
- Bổ sung các lệnh CLI: `seni top` (`ps`), `seni doctor`, `seni firewall`, `seni enable`, `seni disable`, `seni reset` và hiển thị `seni help` trong hướng dẫn.

## v0.2.1 — 2026-12-18 11:30 +07
- Đổi lệnh CLI `seni passwd` thành `seni password`.

## v0.2.0 — 2026-12-18 11:18 +07
- Mở rộng bộ lệnh CLI: `seni start`, `seni stop`, `seni restart`, `seni logs`, `seni info`, `seni url`.
- Bổ sung lệnh `seni update` tự động cập nhật qua kho APT / DNF hoặc tải binary mới nhất từ GitHub Releases.

## v0.1.10 — 2026-12-18 11:15 +07
- Nhắc người dùng chạy kèm `sudo` khi thực thi `seni status`, `seni port`, `seni passwd` bằng tài khoản không có quyền root.

## v0.1.9 — 2026-12-18 11:00 +07
- Đồng bộ phép đo % CPU tổng và từng nhân trong cùng một chu kỳ lấy mẫu (`collectCPU`).
- Loại trừ các hệ thống tệp ảo (`efivarfs`, `bpf`, `securityfs`, `nsfs`) khỏi danh sách Ổ lưu trữ.

## v0.1.8 — 2026-12-18 10:50 +07
- Tự động xóa rule port cũ khỏi tường lửa (`ufw`, `firewalld`, `iptables`) khi đổi port trên Dashboard, qua CLI `seni port` hoặc khi gỡ cài đặt `seni uninstall`.

## v0.1.7 — 2026-12-18 09:50 +07
- Chuẩn hóa lệnh thêm kho APT & DNF trong `README.md` thành lệnh nối `&&` kèm `--yes` để tránh lỗi khi copy–paste qua SSH.

## v0.1.6 — 2026-12-18 09:24 +07
- Đổi đường dẫn kho gói APT & DNF sang `Linux Hub` (`Hong98/linux-hub`, `https://hong98.github.io/linux-hub`).

## v0.1.5 — 2026-12-18 09:16 +07
- Cập nhật đường dẫn kho gói APT & DNF sang `Hong98/linux` (`https://hong98.github.io/linux`).

## v0.1.4 — 2026-12-18 09:15 +07
- Tự động đẩy gói `.deb` & `.rpm` kèm chữ ký GPG lên kho gói GitHub Pages (`Hong98/seni-repo`) trong workflow Release.

## v0.1.3 — 2026-12-18 08:06 +07
- Bổ sung hướng dẫn cài đặt từ file `.deb` / `.rpm` và cách thêm kho gói APT / DNF Repo vào `README.md`.

## v0.1.2 — 2026-12-18 07:52 +07
- Thiết lập đóng gói chuẩn `.deb` (Ubuntu/Debian) & `.rpm` (AlmaLinux/RHEL) bằng `nFPM` kèm script `postinstall` và `preremove`.
- Cập nhật GitHub Actions workflow tự động build binary, `.deb` và `.rpm` khi phát hành bản mới.

## v0.1.1 — 2026-12-18 07:20 +07
- Mở rộng `install.sh` hỗ trợ đa distro Linux (Debian, Rocky, CentOS, Fedora, Arch, openSUSE, Alpine) và OpenRC bên cạnh `systemd`.
- Bổ sung mở port firewall tự động qua `iptables` khi hệ thống không sử dụng `ufw` hoặc `firewalld`.

## v0.1.0 — 2026-12-18 06:55 +07
- Khởi tạo ứng dụng giám sát hệ thống Linux (`seni`) viết bằng Go, hỗ trợ Ubuntu & AlmaLinux.
- Tích hợp giao diện Web UI xem thông số Host, CPU, RAM & Swap, Ổ lưu trữ và Mạng realtime.
- Tự động cấp port 4 số ngẫu nhiên, đăng nhập tài khoản `Admin` với mật khẩu ngẫu nhiên và cho phép đổi Port & Mật khẩu trên Dashboard.
- Bổ sung `install.sh` tự kiểm tra hệ thống, cài đặt `systemd` service và mở port firewall (`ufw` / `firewalld`).
