# BÀI TẬP LỚN — PHÁT TRIỂN ỨNG DỤNG TRÊN NỀN WEB

<div align="center">

**TRƯỜNG ĐẠI HỌC KỸ THUẬT CÔNG NGHIỆP — ĐẠI HỌC THÁI NGUYÊN**  
**KHOA ĐIỆN TỬ — BỘ MÔN CÔNG NGHỆ THÔNG TIN**

### Đề tài: Xây dựng hạ tầng máy chủ Microservices, triển khai đa tên miền (Multi-domain Hosting) và phát triển tích hợp dịch vụ RESTful API với Docker Compose, Nginx, Node-RED, MariaDB, phpMyAdmin và Cloudflare Tunnel

</div>

---

## THÔNG TIN SINH VIÊN VÀ GIAO NHIỆM VỤ

| Hạng mục | Thông tin chi tiết |
| :--- | :--- |
| **Giảng viên hướng dẫn** | **ThS. Đỗ Duy Cốp** |
| **Sinh viên thực hiện** | **Vũ Thị Ánh Tuyết** |
| **Mã sinh viên (MSSV)** | `K235480106078` |
| **Lớp** | `K59.KMT.K01` |
| **Ngành học** | Kỹ thuật máy tính |
| **Tên học phần** | Lập trình Web (Phát triển ứng dụng trên nền Web) |
| **Tên dự án / Thư mục gốc** | `BTL_Web_VuThiAnhTuyet_K235480106078` |
| **Kho lưu trữ GitHub (Public)** | https://github.com/vutuyet04/BTL_Web_VuThiAnhTuyet_K235480106078 |
| **Năm thực hiện** | Thái Nguyên – 2026 |

### Nội dung yêu cầu chuyên môn

1. **Tên đề tài:** Xây dựng hạ tầng máy chủ Microservices, triển khai đa tên miền (Multi-domain Hosting) và phát triển tích hợp dịch vụ RESTful API với Docker Compose, Nginx, Node-RED, MariaDB, phpMyAdmin và Cloudflare Tunnel.
2. **Nội dung yêu cầu chuyên môn:**
   - **Bài tập 1 (Hạ tầng & Multi-domain Hosting):** Thiết lập môi trường hệ điều hành Linux (Ubuntu WSL2); cài đặt Docker và Docker Compose; khởi chạy đồng thời 05 dịch vụ (`nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`); cấu hình Nginx Virtual Host vận hành độc lập 02 website qua 02 tên miền phụ thực tế (`web1.vutuyet.id.vn` và `web2.vutuyet.id.vn`) có hiển thị đầy đủ thông tin cá nhân sinh viên.
   - **Bài tập 2 (Dịch vụ RESTful API & Tích hợp Frontend):** Kế thừa hạ tầng Bài tập 1; sử dụng Node-RED (`http in`, `function`, `http response`) xây dựng RESTful API (`/api/tacke`) kèm thuật toán xử lý dữ liệu tự thiết kế; cấu hình Nginx Reverse Proxy (`location /api/`, `proxy_pass`) tránh lỗi CORS và Mixed Content; lập trình JavaScript (Fetch API) nhúng vào HTML hiển thị kết quả trực quan lên giao diện.
3. **Sản phẩm báo cáo và chương trình:** Kho lưu trữ công khai (Public) trên GitHub (`BTL_Web_VuThiAnhTuyet_K235480106078`) chứa toàn bộ mã nguồn, tệp cấu hình, thư mục ảnh minh chứng `images/`, tài liệu `README.md` và bản in đóng quyển nộp trực tiếp.

---

## MỤC LỤC

- [LỜI MỞ DẦU](#lời-mở-đầu)
- [CHƯƠNG 1: TỔNG QUAN VỀ PHÁT TRIỂN ỨNG DỤNG TRÊN NỀN WEB](#chương-1-tổng-quan-về-phát-triển-ứng-dụng-trên-nền-web)
  - [1.1. Khái niệm ứng dụng web](#11-khái-niệm-ứng-dụng-web)
  - [1.2. Kiến trúc cơ bản của ứng dụng web hiện đại](#12-kiến-trúc-cơ-bản-của-ứng-dụng-web-hiện-đại)
  - [1.3. Các công nghệ sử dụng trong bài tập lớn](#13-các-công-nghệ-sử-dụng-trong-bài-tập-lớn)
- [CHƯƠNG 2: XÂY DỰNG HẠ TẦNG ĐA TÊN MIỀN VÀ TÍCH HỢP API VỚI DOCKER](#chương-2-xây-dựng-hạ-tầng-đa-tên-miền-và-tích-hợp-api-với-docker)
  - [2.1. Tổng quan kiến trúc và cấu trúc dự án](#21-tổng-quan-kiến-trúc-và-cấu-trúc-dự-án)
  - [2.2. Bài tập 1: Xây dựng hạ tầng máy chủ và triển khai đa tên miền (Multi-domain Hosting)](#22-bài-tập-1-xây-dựng-hạ-tầng-máy-chủ-và-triển-khai-đa-tên-miền-multi-domain-hosting)
  - [2.3. Bài tập 2: Xây dựng và tích hợp dịch vụ API (Kế thừa hạ tầng Bài tập 1)](#23-bài-tập-2-xây-dựng-và-tích-hợp-dịch-vụ-api-kế-thừa-hạ-tầng-bài-tập-1)
- [CHƯƠNG 3: KẾT LUẬN VÀ ĐỀ XUẤT](#chương-3-kết-luận-và-đề-xuất)
  - [3.1. Kết luận chung](#31-kết-luận-chung)
  - [3.2. Đề xuất cải tiến, mở rộng](#32-đề-xuất-cải-tiến-mở-rộng)
- [TÀI LIỆU THAM KHẢO](#tài-liệu-tham-khảo)
- [HƯỚNG DẪN TÁI TRIỂN KHAI DỰ ÁN](#hướng-dẫn-tái-triển-khai-dự-án)

---

## LỜI MỞ DẦU

Trong bối cảnh chuyển đổi số mạnh mẽ hiện nay, các ứng dụng chạy trên nền tảng Web đóng vai trò thiết yếu trong học tập, nghiên cứu, quản trị và kinh doanh. Học phần Lập trình Web (Phát triển ứng dụng trên nền Web) trang bị cho sinh viên kiến thức toàn diện từ thiết kế giao diện người dùng (Frontend), phát triển dịch vụ giao diện lập trình ứng dụng (Backend RESTful API), quản trị cơ sở dữ liệu cho đến đóng gói và triển khai hệ thống thực tế trên môi trường Linux với công nghệ container hóa.

Báo cáo Bài tập lớn này trình bày chi tiết quy trình nghiên cứu, thiết kế, cấu hình và vận hành thực tế toàn bộ hệ thống trên hạ tầng Linux (Ubuntu WSL2) kết hợp Docker Compose, Nginx, Node-RED, MariaDB, phpMyAdmin và Cloudflare Tunnel, đồng thời đảm bảo tính định danh cá nhân và xuất bản công khai ra Internet thông qua tên miền phụ thực tế.

Cụ thể, nội dung thực hiện gồm 02 bài tập chuyên môn có tính kế thừa chặt chẽ:

- **Bài tập 1 — Xây dựng hạ tầng máy chủ và triển khai đa tên miền (Multi-domain Hosting):** Thiết lập môi trường Linux WSL2, cài đặt Docker và Docker Compose, triển khai đồng thời 05 dịch vụ Microservices (`nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`) và cấu hình Nginx Virtual Host vận hành độc lập 02 website qua 02 tên miền phụ thực tế `web1.vutuyet.id.vn` và `web2.vutuyet.id.vn`.
- **Bài tập 2 — Xây dựng và tích hợp dịch vụ RESTful API (kế thừa hạ tầng Bài tập 1):** Phát triển Backend API (`/api/tacke`) bằng Node-RED kết hợp thuật toán phân loại, xếp hạng và lọc dữ liệu sinh viên; cấu hình Nginx Reverse Proxy định tuyến `/api/` tránh lỗi bảo mật CORS và Mixed Content; tích hợp Frontend sử dụng JavaScript Fetch API hiển thị dữ liệu trực quan.

Thông qua quá trình thực hiện bài tập lớn, sinh viên không chỉ nắm vững kiến thức chuyên môn về lập trình web và triển khai hạ tầng máy chủ hiện đại, mà còn tích lũy được nhiều kinh nghiệm thực tế quý báu trong việc phân tích, gỡ lỗi hệ thống mạng, quản lý phiên bản bằng Git/GitHub và biên soạn tài liệu kỹ thuật chuẩn mực.

---

## CHƯƠNG 1: TỔNG QUAN VỀ PHÁT TRIỂN ỨNG DỤNG TRÊN NỀN WEB

### 1.1. Khái niệm ứng dụng web

Ứng dụng web (Web Application) là phần mềm vận hành dựa trên giao thức HTTP/HTTPS, cho phép người dùng truy cập và tương tác trực tiếp thông qua trình duyệt web (Chrome, Microsoft Edge, Cốc Cốc, Firefox...) mà không cần cài đặt phần mềm chuyên dụng lên thiết bị đầu cuối. Ứng dụng web hiện đại hoạt động theo mô hình Khách – Chủ (Client – Server): phía Client chịu trách nhiệm hiển thị giao diện và thu nhận tương tác từ người dùng, trong khi phía Server thực hiện xử lý nghiệp vụ, tính toán, quản lý cơ sở dữ liệu và phản hồi dữ liệu (thường dưới định dạng JSON hoặc HTML) về cho Client.

### 1.2. Kiến trúc cơ bản của ứng dụng web hiện đại

Một hệ thống ứng dụng web hoàn chỉnh triển khai trong thực tế thường bao gồm 04 thành phần cốt lõi phối hợp chặt chẽ với nhau:

- **Front-end (Giao diện người dùng):** Được xây dựng bằng HTML5 (cấu trúc nội dung), CSS3 (trình bày bố cục, thẩm mỹ, đáp ứng đa màn hình) và JavaScript (xử lý tương tác động, gọi RESTful API bất đồng bộ bằng Fetch API).
- **Back-end & RESTful API:** Đảm nhiệm xử lý thuật toán nghiệp vụ, kiểm tra và chuyển đổi dữ liệu, cung cấp các điểm cuối (Endpoint) API trả về dữ liệu chuẩn JSON cho Front-end tiêu thụ.
- **Cơ sở dữ liệu (Database):** Lưu trữ dữ liệu bền vững có cấu trúc (ví dụ MariaDB, MySQL, PostgreSQL) kèm công cụ quản trị trực quan như phpMyAdmin.
- **Web Server, Reverse Proxy & Hạ tầng triển khai:** Tiếp nhận yêu cầu từ Internet, phân luồng đa tên miền (Virtual Host), định tuyến yêu cầu API sang dịch vụ nội bộ (Reverse Proxy) để ẩn cổng backend, phòng tránh lỗi CORS/Mixed Content và bảo mật kết nối bằng HTTPS (Nginx, Docker, Cloudflare Tunnel).

### 1.3. Các công nghệ sử dụng trong bài tập lớn

Trong khuôn khổ bài tập lớn học phần Lập trình Web, sinh viên áp dụng đồng bộ các công nghệ nguồn mở hiện đại sau:

- **Ubuntu Linux trên WSL2:** Môi trường hệ điều hành Linux ảo hóa gọn nhẹ ngay trên Windows, hỗ trợ đầy đủ nhân Linux để vận hành Docker Engine ổn định.
- **Docker và Docker Compose:** Công cụ đóng gói ứng dụng thành các container độc lập và điều phối đồng thời nhiều dịch vụ Microservices thông qua tệp cấu hình `docker-compose.yml`.
- **Nginx:** Máy chủ web hiệu năng cao đóng đồng thời hai vai trò: chạy đa tên miền độc lập (Virtual Host) và làm Reverse Proxy định tuyến yêu cầu API sang Node-RED.
- **Node-RED:** Nền tảng lập trình hướng luồng (Flow-based programming) trên nền Node.js giúp xây dựng nhanh các RESTful API thông qua các node `http in`, `function` và `http response`.
- **MariaDB và phpMyAdmin:** Hệ quản trị cơ sở dữ liệu quan hệ mã nguồn mở tương thích MySQL cùng giao diện web quản trị cơ sở dữ liệu trực quan.
- **Cloudflare Tunnel (`cloudflared`):** Giải pháp tạo đường hầm mã hóa kết nối từ máy chủ cục bộ lên mạng biên Cloudflare, xuất bản các tên miền phụ thật ra Internet với chứng chỉ SSL/TLS (HTTPS) tự động mà không cần mở cổng router.
- **HTML5, CSS3, JavaScript (Fetch API) và Git/GitHub:** Phát triển giao diện web hiện đại gọi API bất đồng bộ và quản lý, lưu trữ công khai mã nguồn cùng tài liệu báo cáo Markdown.

---

## CHƯƠNG 2: XÂY DỰNG HẠ TẦNG ĐA TÊN MIỀN VÀ TÍCH HỢP API VỚI DOCKER

### 2.1. Tổng quan kiến trúc và cấu trúc dự án

Toàn bộ mã nguồn, tệp cấu hình và ảnh minh chứng được tổ chức trong thư mục gốc định danh theo đúng quy cách của học phần: `BTL_Web_VuThiAnhTuyet_K235480106078`.

| Hạng mục | Thông tin chi tiết |
| :--- | :--- |
| **Họ và tên sinh viên** | Vũ Thị Ánh Tuyết |
| **Mã sinh viên** | `K235480106078` |
| **Lớp** | `K59.KMT.K01` |
| **Tên học phần** | Lập trình Web |
| **Tên dự án / Thư mục gốc** | `BTL_Web_VuThiAnhTuyet_K235480106078` |
| **Website 1 (Frontend & API Dashboard)** | `https://web1.vutuyet.id.vn` |
| **Endpoint RESTful API (Node-RED)** | `https://web1.vutuyet.id.vn/api/tacke` |
| **Endpoint Raw JSON** | `https://web1.vutuyet.id.vn/api/tacke?format=json` |
| **Website 2 (Multi-domain độc lập)** | `https://web2.vutuyet.id.vn` |
| **Kho lưu trữ GitHub (Public)** | `https://github.com/vutuyet04/BTL_Web_VuThiAnhTuyet_K235480106078` |

#### 2.1.1. Sơ đồ luồng xử lý hệ thống

Kiến trúc tổng thể hệ thống 05 dịch vụ Microservices:

```text
Người dùng (Internet / Trình duyệt HTTPS)
        │
        ├── https://web1.vutuyet.id.vn          (Website 1 - Student Dashboard)
        ├── https://web1.vutuyet.id.vn/api/...  (RESTful API - Node-RED)
        └── https://web2.vutuyet.id.vn          (Website 2 - Độc lập)
        │
        ▼
[ Cloudflare Edge + SSL/TLS HTTPS ]  (Encrypted QUIC Tunnel)
        │
        ▼
┌─────────────────── Docker Network: btl_vutuyet_net ───────────────────┐
│                                                                       │
│  [ btl_vutuyet_cloudflared ] ──▶ [ btl_vutuyet_nginx (:80) ]          │
│                                      ├── / (web1) ──▶ website1/       │
│                                      ├── / (web2) ──▶ website2/       │
│                                      └── /api/    ──▶ [ nodered:1880 ]│
│                                                                       │
│  [ btl_vutuyet_phpmyadmin (:8080) ] ───────────────▶ [ mariadb:3306 ] │
│                                                           │           │
│                                              Volume: mariadb_data     │
└───────────────────────────────────────────────────────────────────────┘
```

#### 2.1.2. Cấu trúc thư mục dự án

Cây thư mục chuẩn định danh `BTL_Web_VuThiAnhTuyet_K235480106078`:

```text
BTL_Web_VuThiAnhTuyet_K235480106078/
├── docker-compose.yml          # Định nghĩa đồng thời 05 dịch vụ Microservices
├── .env.example                # Mẫu biến môi trường (không chứa bí mật thật)
├── .gitignore                  # Loại trừ file .env và tệp tạm khi đẩy lên GitHub
├── README.md                   # Tài liệu báo cáo chi tiết (Markdown)
├── nginx/
│   └── conf.d/
│       └── websites.conf       # Cấu hình Virtual Host (2 tên miền) & Reverse Proxy (/api/)
├── nodered/
│   └── flows.json              # Mã nguồn Flow RESTful API (/api/tacke) trên Node-RED
├── website1/
│   └── index.html              # Giao diện Website 1 tích hợp Fetch API Dashboard
├── website2/
│   └── index.html              # Giao diện Website 2 độc lập
└── images/                     # Toàn bộ ảnh chụp màn hình minh chứng (19 ảnh)
```

![Hình 2.1: Cấu trúc thư mục dự án định danh BTL_Web_VuThiAnhTuyet_K235480106078](images/b0_cau_truc_thu_muc_du_an.png)

*Hình 2.1: Cấu trúc thư mục dự án định danh `BTL_Web_VuThiAnhTuyet_K235480106078`.*

---

### 2.2. Bài tập 1: Xây dựng hạ tầng máy chủ và triển khai đa tên miền (Multi-domain Hosting)

#### 2.2.1. Thiết lập môi trường hệ điều hành Linux (Ubuntu WSL2)

Hệ thống được triển khai trên môi trường ảo hóa Ubuntu Linux chạy trên nền tảng WSL2 (Windows Subsystem for Linux 2) của hệ điều hành Windows. Kiểm tra nhân Linux và phiên bản Ubuntu bằng câu lệnh:

```bash
uname -a && lsb_release -a
```

![Hình 2.2: Minh chứng kiểm tra môi trường hệ điều hành Linux (Ubuntu WSL2)](images/b1_01_ubuntu_wsl.png)

*Hình 2.2: Minh chứng kiểm tra môi trường hệ điều hành Linux (Ubuntu WSL2).*

#### 2.2.2. Cài đặt Docker và Docker Compose

Trên môi trường Ubuntu WSL2, tiến hành cài đặt hoàn chỉnh Docker Engine cùng plugin Docker Compose v2 để phục vụ việc đóng gói và điều phối đồng thời các dịch vụ. Kiểm tra phiên bản đã cài đặt bằng lệnh:

```bash
docker --version && docker compose version
```

![Hình 2.3: Minh chứng cài đặt thành công Docker và Docker Compose](images/b1_02_docker_compose_version.png)

*Hình 2.3: Minh chứng cài đặt thành công Docker và Docker Compose.*

#### 2.2.3. Triển khai đồng thời 05 dịch vụ Microservices

Hệ thống khởi chạy đồng thời 05 dịch vụ độc lập trong cùng mạng nội bộ `btl_vutuyet_net`, cho phép các container giao tiếp trực tiếp với nhau thông qua tên dịch vụ (Docker embedded DNS):

| STT | Dịch vụ | Tên Container | Image | Cổng | Vai trò |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | `nginx` | `btl_vutuyet_nginx` | `nginx:alpine` | `80:80` | Web Server đa tên miền & Reverse Proxy |
| 2 | `nodered` | `btl_vutuyet_nodered` | `nodered/node-red:latest` | `1880:1880` | Nền tảng phát triển Backend RESTful API |
| 3 | `mariadb` | `btl_vutuyet_mariadb` | `mariadb:latest` | `3306` (nội bộ) | Hệ quản trị cơ sở dữ liệu quan hệ |
| 4 | `phpmyadmin` | `btl_vutuyet_phpmyadmin` | `phpmyadmin:latest` | `8080:80` | Giao diện web quản trị MariaDB |
| 5 | `cloudflared` | `btl_vutuyet_cloudflared` | `cloudflare/cloudflared:latest` | Tunnel HTTPS | Xuất bản tên miền phụ thật ra Internet |

**Tệp cấu hình `docker-compose.yml`:**

```yaml
name: btl_web_vuthianhtuyet_k235480106078

services:
  # 1. Web Server & Reverse Proxy (Nginx)
  nginx:
    image: nginx:alpine
    container_name: btl_vutuyet_nginx
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./website1:/usr/share/nginx/website1:ro
      - ./website2:/usr/share/nginx/website2:ro
    depends_on:
      - nodered
    networks:
      - btl_vutuyet_net
    restart: unless-stopped

  # 2. Backend Low-code / RESTful API (Node-RED)
  nodered:
    image: nodered/node-red:latest
    container_name: btl_vutuyet_nodered
    ports:
      - "1880:1880"
    volumes:
      - ./nodered:/data
    networks:
      - btl_vutuyet_net
    restart: unless-stopped

  # 3. Hệ quản trị cơ sở dữ liệu (MariaDB)
  mariadb:
    image: mariadb:latest
    container_name: btl_vutuyet_mariadb
    environment:
      MARIADB_ROOT_PASSWORD: ${MARIADB_ROOT_PASSWORD}
      MARIADB_DATABASE: ${MARIADB_DATABASE}
      MARIADB_USER: ${MARIADB_USER}
      MARIADB_PASSWORD: ${MARIADB_PASSWORD}
    volumes:
      - mariadb_data:/var/lib/mysql
    networks:
      - btl_vutuyet_net
    restart: unless-stopped

  # 4. Công cụ quản trị CSDL trên web (phpMyAdmin)
  phpmyadmin:
    image: phpmyadmin:latest
    container_name: btl_vutuyet_phpmyadmin
    ports:
      - "8080:80"
    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306
    depends_on:
      - mariadb
    networks:
      - btl_vutuyet_net
    restart: unless-stopped

  # 5. Định tuyến tên miền công khai qua Internet (Cloudflare Tunnel)
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: btl_vutuyet_cloudflared
    environment:
      TUNNEL_TOKEN: ${TUNNEL_TOKEN}
    command: tunnel --no-autoupdate run
    depends_on:
      - nginx
    networks:
      - btl_vutuyet_net
    restart: unless-stopped

networks:
  btl_vutuyet_net:
    driver: bridge

volumes:
  mariadb_data:
```

**Tệp mẫu biến môi trường `.env.example` (tệp `.env` thật được ẩn trong `.gitignore`):**

```env
TUNNEL_TOKEN=your_cloudflare_tunnel_token_here
MARIADB_ROOT_PASSWORD=your_root_password
MARIADB_DATABASE=btl_web_vutuyet
MARIADB_USER=vutuyet
MARIADB_PASSWORD=your_user_password
```

**Lệnh khởi chạy và kiểm tra trạng thái 05 dịch vụ:**

```bash
cd /mnt/d/code_web/BTL_Web_VuThiAnhTuyet_K235480106078
docker compose up -d
docker compose ps
```

![Hình 2.4: Minh chứng khởi chạy thành công đồng thời 05 container dịch vụ ở trạng thái Up](images/b1_03_docker_compose_5_services.png)

*Hình 2.4: Minh chứng khởi chạy thành công đồng thời 05 container dịch vụ ở trạng thái `Up`.*

![Hình 2.5: Minh chứng log kết nối thành công Cloudflare Tunnel](images/b1_05_cloudflared_logs.png)

*Hình 2.5: Minh chứng log kết nối thành công Cloudflare Tunnel (`Registered tunnel connection` & `Environment is healthy`).*

![Hình 2.6: Kiểm tra hoạt động hệ quản trị CSDL MariaDB và cơ sở dữ liệu btl_web_vutuyet](images/b1_06_mariadb_check.png)

*Hình 2.6: Kiểm tra hoạt động hệ quản trị CSDL MariaDB và cơ sở dữ liệu `btl_web_vutuyet`.*

![Hình 2.7: Quản trị cơ sở dữ liệu MariaDB thành công qua giao diện phpMyAdmin](images/b1_07_phpmyadmin.png)

*Hình 2.7: Quản trị cơ sở dữ liệu MariaDB thành công qua giao diện phpMyAdmin (`http://localhost:8080`).*

![Hình 2.8: Dịch vụ Node-RED vận hành ổn định trên cổng 1880](images/b1_08_nodered_running.png)

*Hình 2.8: Dịch vụ Node-RED vận hành ổn định trên cổng 1880 (`http://localhost:1880`).*

#### 2.2.4. Cấu hình Nginx Virtual Host vận hành độc lập 02 website

Trong Bài tập 1, tệp cấu hình `nginx/conf.d/websites.conf` định nghĩa 02 khối `server` (Virtual Host) độc lập theo tên miền phụ `web1.vutuyet.id.vn` và `web2.vutuyet.id.vn`:

```nginx
# Virtual Host 1: Website 1 (web1.vutuyet.id.vn)
server {
    listen 80;
    server_name web1.vutuyet.id.vn;

    root /usr/share/nginx/website1;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

# Virtual Host 2: Website 2 (web2.vutuyet.id.vn)
server {
    listen 80;
    server_name web2.vutuyet.id.vn;

    root /usr/share/nginx/website2;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

**Kiểm tra cú pháp cấu hình Nginx trước khi vận hành:**

```bash
docker exec btl_vutuyet_nginx nginx -t && cat nginx/conf.d/websites.conf
```

![Hình 2.9: Minh chứng kiểm tra cú pháp cấu hình Nginx Virtual Host hợp lệ](images/b1_04_nginx_config_test.png)

*Hình 2.9: Minh chứng kiểm tra cú pháp cấu hình Nginx Virtual Host hợp lệ (`test is successful`).*

Cả hai website được thiết kế giao diện hoàn toàn tách biệt, hiển thị rõ ràng thông tin định danh cá nhân sinh viên (Họ và tên: **Vũ Thị Ánh Tuyết**, MSV: **K235480106078**, Lớp: **K59.KMT.K01**, Học phần: **Lập trình Web**) và hoạt động công khai trên Internet với chứng chỉ HTTPS qua Cloudflare Tunnel:

![Hình 2.10: Kết quả vận hành thực tế Website 1 qua tên miền phụ https://web1.vutuyet.id.vn](images/b1_09_website1_domain.png)

*Hình 2.10: Kết quả vận hành thực tế Website 1 qua tên miền phụ `https://web1.vutuyet.id.vn`.*

![Hình 2.11: Kết quả vận hành thực tế Website 2 qua tên miền phụ https://web2.vutuyet.id.vn](images/b1_10_website2_domain.png)

*Hình 2.11: Kết quả vận hành thực tế Website 2 qua tên miền phụ `https://web2.vutuyet.id.vn`.*

#### 2.2.5. Tổng kết và bài học kinh nghiệm — Bài tập 1

**Các lỗi kỹ thuật thực tế đã gặp và phương pháp khắc phục:**

- **Lỗi xung đột cổng (`80`, `1880`, `8080`) do container cũ tự khởi động lại:** Các container từ phiên thực hành trước có thuộc tính `restart: unless-stopped` tự chạy lại khi khởi động WSL và chiếm sẵn cổng. Cách khắc phục: kiểm tra bằng `docker ps -a`, dừng và gỡ bỏ container cũ (`docker rm -f ...`) trước khi chạy `docker compose up -d` trong thư mục dự án mới.
- **Lỗi `502 Bad Gateway` khi truy cập tên miền qua trình duyệt (trong khi `curl` từ WSL trả `HTTP/2 200`):** Qua kiểm tra header `CF-RAY` và danh sách tiến trình Windows (`tasklist | findstr /i cloudflared`), phát hiện dịch vụ `cloudflared.exe` cũ chạy ngầm dạng Windows Service dùng chung `TUNNEL_TOKEN` với container Docker. Khi trình duyệt và điện thoại đi qua cụm biên Singapore (`SIN`), Cloudflare đẩy lưu lượng về `cloudflared.exe` trên Windows vốn không phân giải được tên host nội bộ `http://nginx:80`, gây ra lỗi `502`. Khắc phục: mở `services.msc`, dừng (`Stop`) và vô hiệu hóa (`Disabled`) dịch vụ **Cloudflared agent** trên Windows để chỉ còn duy nhất container `btl_vutuyet_cloudflared` điều phối lưu lượng.
- **Vấn đề phân quyền lưu trữ MariaDB trên WSL2 (`/mnt/d`):** Bind-mount trực tiếp dữ liệu MariaDB lên phân vùng NTFS của Windows dễ gây lỗi quyền sở hữu tệp (`chown`) và khóa InnoDB. Khắc phục: sử dụng Docker Named Volume (`mariadb_data:/var/lib/mysql`) lưu trên hệ thống tệp gốc Linux của WSL2.
- **Bảo mật thông tin nhạy cảm khi đẩy mã nguồn công khai:** Tách `TUNNEL_TOKEN` và mật khẩu MariaDB vào tệp `.env`, đưa `.env` vào `.gitignore` và cung cấp `.env.example`.

**Kiến thức rút ra sau Bài tập 1:**

- Nắm vững kiến trúc triển khai Microservices với Docker Compose, quản lý mạng bridge nội bộ, phân giải DNS theo tên dịch vụ và lưu trữ bền vững bằng volumes.
- Hiểu rõ cơ chế Name-based Virtual Hosting trên Nginx để vận hành nhiều website độc lập trên cùng một cổng vật lý `80`.
- Thành thạo nguyên lý và kỹ thuật gỡ lỗi thực tế của Cloudflare Tunnel nhằm xuất bản dịch vụ cục bộ ra Internet an toàn với HTTPS mà không cần mở port NAT.

---

### 2.3. Bài tập 2: Xây dựng và tích hợp dịch vụ API (Kế thừa hạ tầng Bài tập 1)

#### 2.3.1. Phát triển Backend RESTful API trên Node-RED

Kế thừa trực tiếp hạ tầng 05 dịch vụ từ Bài tập 1, xây dựng dịch vụ RESTful API tại endpoint `GET /api/tacke` trong tệp `nodered/flows.json` bằng sự kết hợp của 03 node chuẩn:

- **Node `http in` (`GET /api/tacke`):** Tiếp nhận yêu cầu HTTP GET từ Nginx Reverse Proxy cùng các tham số truy vấn (`msg.req.query`) và header (`msg.req.headers`).
- **Node `function` (Thuật toán phân loại & thống kê SV):** Thực thi thuật toán phân loại 03 mức đóng góp (`Cao >= 400`, `Trung bình >= 250`, `Thấp < 250`), sắp xếp giảm dần theo số tiền và gắn thứ hạng `rank`, hỗ trợ lọc động theo tham số `?level=...`, tính toán thống kê tổng hợp (`summary`), đồng thời áp dụng kỹ thuật HTTP Content Negotiation (trả JSON thuần cho `fetch()`/`curl`/`?format=json` và hiển thị giao diện API Explorer trực quan khi mở trực tiếp trên trình duyệt).
- **Node `http response`:** Phản hồi mã trạng thái HTTP `200 OK` kèm `Content-Type` tương ứng.

**Đoạn mã thuật toán xử lý dữ liệu trong node `function` (`nodered/flows.json`):**

```javascript
// 1. Dữ liệu danh sách sinh viên đầu vào
let dssv = [
    { name: "Cốp", money: 123 },
    { name: "David", money: 456 },
    { name: "Vũ Thị Ánh Tuyết", money: 520 },
    { name: "Minh An", money: 310 },
    { name: "Quốc Bảo", money: 260 }
];

// 2. Thuật toán phân loại theo ngưỡng số tiền
dssv = dssv.map(function (sv) {
    let level = "Thấp";
    if (sv.money >= 400) { level = "Cao"; }
    else if (sv.money >= 250) { level = "Trung bình"; }
    return { name: sv.name, money: sv.money, level: level };
});

// 3. Sắp xếp giảm dần theo số tiền và gắn thứ hạng
dssv.sort((a, b) => b.money - a.money);
dssv.forEach((sv, index) => { sv.rank = index + 1; });

// 4. Hỗ trợ lọc theo tham số truy vấn ?level=...
const query = (msg.req && msg.req.query) ? msg.req.query : {};
const filterLevel = query.level ? String(query.level).trim() : "";
const filteredList = filterLevel
    ? dssv.filter(sv => sv.level.toLowerCase() === filterLevel.toLowerCase())
    : dssv;

// 5. Tính toán thống kê tổng hợp và đóng gói JSON phản hồi chuẩn
const totalMoney = filteredList.reduce((sum, sv) => sum + sv.money, 0);
const avgMoney = filteredList.length > 0 ? Math.round(totalMoney / filteredList.length) : 0;
const apiData = {
    ok: 1,
    msg: "thành công",
    author: { name: "Vũ Thị Ánh Tuyết", msv: "K235480106078", class: "K59.KMT.K01", course: "Lập trình Web" },
    filter: filterLevel || "Tất cả",
    summary: {
        total_students: filteredList.length,
        total_money: totalMoney,
        avg_money: avgMoney,
        high_count: filteredList.filter(sv => sv.level === "Cao").length,
        medium_count: filteredList.filter(sv => sv.level === "Trung bình").length,
        low_count: filteredList.filter(sv => sv.level === "Thấp").length
    },
    dssv: filteredList
};
```

**Định dạng dữ liệu JSON phản hồi chuẩn từ API `/api/tacke`:**

```json
{
  "ok": 1,
  "msg": "thành công",
  "author": {
    "name": "Vũ Thị Ánh Tuyết",
    "msv": "K235480106078",
    "class": "K59.KMT.K01",
    "course": "Lập trình Web"
  },
  "filter": "Tất cả",
  "summary": {
    "total_students": 5,
    "total_money": 1669,
    "avg_money": 334,
    "high_count": 2,
    "medium_count": 2,
    "low_count": 1
  },
  "dssv": [
    { "name": "Vũ Thị Ánh Tuyết", "money": 520, "level": "Cao", "rank": 1 },
    { "name": "David", "money": 456, "level": "Cao", "rank": 2 },
    { "name": "Minh An", "money": 310, "level": "Trung bình", "rank": 3 },
    { "name": "Quốc Bảo", "money": 260, "level": "Trung bình", "rank": 4 },
    { "name": "Cốp", "money": 123, "level": "Thấp", "rank": 5 }
  ]
}
```

![Hình 2.12: Sơ đồ luồng xử lý RESTful API trên Node-RED](images/b2_02_nodered_flow.png)

*Hình 2.12: Sơ đồ luồng xử lý RESTful API trên Node-RED (`http in` → `function` → `http response`).*

![Hình 2.13: Mã nguồn thuật toán phân loại, xếp hạng và thống kê sinh viên trong node Function](images/b2_03_nodered_function.png)

*Hình 2.13: Mã nguồn thuật toán phân loại, xếp hạng và thống kê sinh viên trong node Function.*

#### 2.3.2. Định tuyến API qua Nginx Reverse Proxy

Để giao diện Frontend tại `https://web1.vutuyet.id.vn` gọi API bằng JavaScript mà không gặp lỗi bảo mật CORS (khác tên miền/cổng) và Mixed Content (trang HTTPS gọi tài nguyên HTTP cổng `1880`), bổ sung khối `location /api/` với chỉ thị `proxy_pass http://nodered:1880` vào tệp cấu hình `nginx/conf.d/websites.conf`:

**Tệp cấu hình `nginx/conf.d/websites.conf` hoàn chỉnh (Bài tập 1 & Bài tập 2):**

```nginx
server {
    listen 80;
    server_name web1.vutuyet.id.vn;

    root /usr/share/nginx/website1;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Bài tập 2: Định tuyến API sang Node-RED qua Reverse Proxy
    # Cùng origin https://web1.vutuyet.id.vn -> tránh lỗi CORS & Mixed Content
    location /api/ {
        proxy_pass http://nodered:1880;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name web2.vutuyet.id.vn;

    root /usr/share/nginx/website2;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

![Hình 2.14: Kiểm tra cú pháp và nạp lại cấu hình Nginx Reverse Proxy cho đường dẫn /api/](images/b2_01_nginx_reverse_proxy.png)

*Hình 2.14: Kiểm tra cú pháp và nạp lại cấu hình Nginx Reverse Proxy cho đường dẫn `/api/`.*

![Hình 2.15: Kiểm thử dữ liệu Raw JSON trả về qua tên miền thật](images/b2_04_api_json_domain.png)

*Hình 2.15: Kiểm thử dữ liệu Raw JSON trả về qua tên miền thật `https://web1.vutuyet.id.vn/api/tacke?format=json`.*

![Hình 2.16: Giao diện API Explorer trực quan khi truy cập https://web1.vutuyet.id.vn/api/tacke trên trình duyệt](images/b2_06_website1_api_dashboard.png)

*Hình 2.16: Giao diện API Explorer trực quan khi truy cập `https://web1.vutuyet.id.vn/api/tacke` trên trình duyệt.*

![Hình 2.17: Kiểm thử thuật toán lọc theo tham số truy vấn https://web1.vutuyet.id.vn/api/tacke?level=Cao](images/b2_05_api_filter_cao.png)

*Hình 2.17: Kiểm thử thuật toán lọc theo tham số truy vấn `https://web1.vutuyet.id.vn/api/tacke?level=Cao`.*

#### 2.3.3. Tích hợp Frontend gọi API bằng JavaScript Fetch API

Trên trang `website1/index.html` (`https://web1.vutuyet.id.vn`), nhúng mã JavaScript bất đồng bộ (`async/await` kết hợp `fetch` API) gửi yêu cầu GET tới đường dẫn tương đối `/api/tacke` (cùng origin HTTPS), tiếp nhận dữ liệu JSON và hiển thị trực quan gồm: thanh định danh thông tin sinh viên, trạng thái API Online, 04 thẻ thống kê tổng hợp, bộ lọc trực tiếp theo phân loại, danh sách thẻ sinh viên và khung xem JSON phản hồi.

**Mã nguồn JavaScript gọi API trong `website1/index.html`:**

```javascript
async function loadStudents(level = "") {
    const apiUrl = level
        ? "/api/tacke?level=" + encodeURIComponent(level)
        : "/api/tacke";

    try {
        const response = await fetch(apiUrl, {
            method: "GET",
            headers: { "Accept": "application/json" }
        });

        if (!response.ok) {
            throw new Error("HTTP " + response.status + " - API không phản hồi");
        }

        const data = await response.json();
        const students = data.dssv || [];
        const summary = data.summary;

        document.getElementById("totalStudents").textContent = summary.total_students;
        document.getElementById("totalMoney").textContent = Number(summary.total_money).toLocaleString("vi-VN") + " đ";
        document.getElementById("avgMoney").textContent = Number(summary.avg_money).toLocaleString("vi-VN") + " đ";
        document.getElementById("highStudents").textContent = summary.high_count;
        document.getElementById("rawJson").textContent = JSON.stringify(data, null, 2);
        renderStudentCards(students);
    } catch (error) {
        console.error("Lỗi gọi API:", error);
    }
}

loadStudents();
```

![Hình 2.18: Giao diện Frontend Student Dashboard gọi thành công Node-RED API tại https://web1.vutuyet.id.vn](images/b2_08_website1_frontend_dashboard.png)

*Hình 2.18: Giao diện Frontend Student Dashboard gọi thành công Node-RED API tại `https://web1.vutuyet.id.vn`.*

![Hình 2.19: Kiểm chứng DevTools Network (Fetch/XHR) xác nhận GET https://web1.vutuyet.id.vn/api/tacke thành công](images/b2_07_website1_network_200.png)

*Hình 2.19: Kiểm chứng DevTools Network (`Fetch/XHR`) xác nhận `GET https://web1.vutuyet.id.vn/api/tacke` thành công, không lỗi CORS hay Mixed Content.*

#### 2.3.4. Tổng kết và bài học kinh nghiệm — Bài tập 2

**Các lỗi kỹ thuật đã gặp và phương pháp khắc phục:**

- **Phòng tránh lỗi CORS và Mixed Content khi gọi API:** Nếu gọi trực tiếp `http://<ip>:1880/api/tacke` từ trang HTTPS `https://web1.vutuyet.id.vn`, trình duyệt lập tức chặn yêu cầu. Sử dụng Nginx Reverse Proxy định tuyến `/api/` về `http://nodered:1880` trong mạng nội bộ Docker giúp hợp nhất origin và đảm bảo toàn bộ giao tiếp phía Client diễn ra trên HTTPS.
- **Xung đột định dạng phản hồi giữa trình duyệt và JavaScript Fetch API:** Áp dụng kỹ thuật HTTP Content Negotiation trong node `function` (kiểm tra `Accept` header và tham số `?format=json`) để thiết lập động `msg.headers['Content-Type']`, đồng thời để trống header cố định trên node `http response` nhằm không bị ghi đè.
- **Lưu ý khi khởi động lại Node-RED và xóa cache trình duyệt:** Lệnh `docker compose restart nodered` cần khoảng ~10 giây để dừng an toàn trước khi nạp flow mới (hoặc dùng cờ `-t 1` khi cần tải nhanh); khi kiểm tra DevTools Network cần đứng đúng trang Frontend (`https://web1.vutuyet.id.vn`) và tải lại bỏ qua cache bằng `Ctrl + Shift + R`.

**Kiến thức rút ra sau Bài tập 2:**

- Thành thạo thiết kế và triển khai RESTful API trên Node-RED với thuật toán xử lý, sắp xếp, phân loại và lọc dữ liệu linh hoạt theo query string.
- Hiểu sâu vai trò cốt lõi của Nginx Reverse Proxy trong kiến trúc web thực tế (ẩn cổng backend, giải quyết triệt để CORS và Mixed Content, chuyển tiếp đầy đủ header `X-Forwarded-*`).
- Nắm vững kỹ thuật lập trình bất đồng bộ JavaScript Fetch API (`async/await`) và sử dụng DevTools (Network) để kiểm chứng kết nối API.

---

## CHƯƠNG 3: KẾT LUẬN VÀ ĐỀ XUẤT

### 3.1. Kết luận chung

Qua quá trình thực hiện trọn vẹn Bài tập 1 và Bài tập 2 trên hạ tầng thực tế, hệ thống đã đáp ứng đầy đủ các yêu cầu chuyên môn cũng như tiêu chuẩn định danh và triển khai của học phần Lập trình Web:

- **Làm chủ hạ tầng máy chủ container hóa:** Thiết lập thành công môi trường Ubuntu Linux trên WSL2, điều phối đồng thời 05 dịch vụ Microservices (`nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`) bằng Docker Compose với mạng nội bộ `btl_vutuyet_net` và lưu trữ bền vững bằng named volume.
- **Triển khai Multi-domain Hosting công khai thực tế:** Cấu hình thành công 02 Virtual Host trên Nginx vận hành độc lập 02 website có đầy đủ thông tin cá nhân sinh viên tại `https://web1.vutuyet.id.vn` và `https://web2.vutuyet.id.vn` qua Cloudflare Tunnel có chứng chỉ HTTPS.
- **Xây dựng và tích hợp thành công RESTful API:** Phát triển hoàn chỉnh endpoint `/api/tacke` trên Node-RED với thuật toán phân loại, xếp hạng, lọc theo tham số và thống kê tổng hợp; định tuyến an toàn qua Nginx Reverse Proxy loại bỏ hoàn toàn lỗi CORS và Mixed Content; tích hợp giao diện Student Dashboard sử dụng JavaScript Fetch API hiển thị dữ liệu trực quan.
- **Chuẩn hóa quy trình quản lý dự án và báo cáo kỹ thuật:** Đóng gói sạch sẽ toàn bộ mã nguồn, cấu hình bảo mật (`.env`, `.gitignore`), lưu trữ công khai trên GitHub cùng hệ thống ảnh minh chứng và tài liệu báo cáo Markdown/Word đầy đủ.

### 3.2. Đề xuất cải tiến, mở rộng

Từ nền tảng hạ tầng và dịch vụ đã xây dựng, hệ thống có thể tiếp tục phát triển mở rộng theo các hướng thực tiễn sau:

- **Kết nối trực tiếp Node-RED API với cơ sở dữ liệu MariaDB:** Cài đặt node `node-red-node-mysql` trên Node-RED để lưu trữ danh sách sinh viên trong bảng MariaDB, hỗ trợ đầy đủ các thao tác thêm, sửa, xóa, tìm kiếm (CRUD) thông qua các phương thức RESTful (`GET`, `POST`, `PUT`, `DELETE`).
- **Tăng cường bảo mật ứng dụng và xác thực API:** Bổ sung cơ chế xác thực người dùng bằng JSON Web Token (JWT) hoặc API Key cho các endpoint ghi dữ liệu, cấu hình giới hạn tần suất truy cập (Rate Limiting) trên Nginx và kiểm soát chặt dữ liệu đầu vào để phòng chống XSS và SQL Injection.
- **Nâng cấp giao diện Frontend và trực quan hóa dữ liệu:** Tích hợp thêm biểu đồ thống kê (Chart.js) hoặc phát triển theo kiến trúc Single Page Application (React/Vue) kèm biểu mẫu nhập liệu trực tiếp từ trình duyệt.
- **Tự động hóa triển khai (CI/CD) và giám sát hệ thống:** Ứng dụng GitHub Actions để tự động kiểm tra cú pháp cấu hình (`nginx -t`, `docker compose config`) mỗi khi cập nhật mã nguồn, kết hợp cơ chế sao lưu định kỳ volume cơ sở dữ liệu MariaDB.

Tóm lại, bài tập giúp sinh viên hiểu được toàn bộ quy trình phát triển, triển khai và quản lý ứng dụng web hiện đại, từ môi trường lập trình, backend Node-RED, web server Nginx, đến container hóa với Docker. Việc mở rộng theo các hướng trên sẽ giúp ứng dụng chuyên nghiệp, bảo mật và có khả năng mở rộng thực tế, phù hợp với môi trường phát triển web công nghiệp.

---

## TÀI LIỆU THAM KHẢO

1. **Docker Inc.** *Docker Engine & Docker Compose Documentation.* Truy cập tại: https://docs.docker.com/compose/
2. **Nginx Inc.** *Nginx HTTP Server & Reverse Proxy Documentation.* Truy cập tại: https://nginx.org/en/docs/
3. **OpenJS Foundation.** *Node-RED User Guide — Creating HTTP Endpoints.* Truy cập tại: https://nodered.org/docs/
4. **MariaDB Foundation.** *MariaDB Knowledge Base & Official Docker Image Documentation.* Truy cập tại: https://mariadb.com/kb/en/
5. **phpMyAdmin Development Team.** *phpMyAdmin Official Documentation.* Truy cập tại: https://docs.phpmyadmin.net/
6. **Cloudflare Inc.** *Cloudflare Zero Trust — Cloudflare Tunnel Documentation.* Truy cập tại: https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/
7. **Mozilla Developer Network (MDN).** *HTML, CSS, JavaScript & Fetch API Web Docs.* Truy cập tại: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API
8. **OWASP Foundation.** *OWASP Top 10 — Web Application Security Risks.* Truy cập tại: https://owasp.org/www-project-top-ten/
9. **Git & GitHub.** *Git Reference Manual & GitHub Docs.* Truy cập tại: https://docs.github.com/

---

## HƯỚNG DẪN TÁI TRIỂN KHAI DỰ ÁN

```bash
# 1. Sao chép kho lưu trữ
git clone https://github.com/vutuyet04/BTL_Web_VuThiAnhTuyet_K235480106078.git
cd BTL_Web_VuThiAnhTuyet_K235480106078

# 2. Tạo tệp biến môi trường từ mẫu và điền TUNNEL_TOKEN + mật khẩu MariaDB
cp .env.example .env

# 3. Khởi chạy toàn bộ 05 dịch vụ Microservices
docker compose up -d

# 4. Kiểm tra trạng thái container và cấu hình Nginx
docker compose ps
docker exec btl_vutuyet_nginx nginx -t
```
