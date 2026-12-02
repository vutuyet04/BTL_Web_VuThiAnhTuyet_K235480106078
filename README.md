# BÁO CÁO BÀI TẬP LỚN — HỌC PHẦN LẬP TRÌNH WEB

> **Chủ đề:** Xây dựng hạ tầng máy chủ Microservices, triển khai đa tên miền (Multi-domain Hosting) và tích hợp dịch vụ RESTful API với Docker Compose, Nginx, Node-RED, MariaDB, phpMyAdmin và Cloudflare Tunnel.

---

## THÔNG TIN SINH VIÊN THỰC HIỆN

| Hạng mục | Thông tin chi tiết |
| :--- | :--- |
| **Họ và tên** | **Vũ Thị Ánh Tuyết** |
| **Mã sinh viên** | `K235480106078` |
| **Lớp** | `K59.KMT.K01` |
| **Tên học phần** | Lập trình Web |
| **Tên dự án / Thư mục gốc** | `BTL_Web_VuThiAnhTuyet_K235480106078` |
| **Website 1 (Frontend & API Dashboard)** | `https://web1.vutuyet.id.vn` |
| **Endpoint RESTful API (Node-RED)** | `https://web1.vutuyet.id.vn/api/tacke` |
| **Endpoint Raw JSON** | `https://web1.vutuyet.id.vn/api/tacke?format=json` |
| **Website 2 (Multi-domain độc lập)** | `https://web2.vutuyet.id.vn` |

---

## MỤC LỤC

1. [Tổng quan kiến trúc và cấu trúc dự án](#tổng-quan-kiến-trúc-và-cấu-trúc-dự-án)
2. [Bài tập 1: Xây dựng hạ tầng máy chủ và triển khai đa tên miền (Multi-domain Hosting)](#bài-tập-1-xây-dựng-hạ-tầng-máy-chủ-và-triển-khai-đa-tên-miền-multi-domain-hosting)
   - [1.1. Thiết lập môi trường hệ điều hành Linux (Ubuntu WSL2)](#11-thiết-lập-môi-trường-hệ-điều-hành-linux-ubuntu-wsl2)
   - [1.2. Cài đặt Docker và Docker Compose](#12-cài-đặt-docker-và-docker-compose)
   - [1.3. Triển khai đồng thời 05 dịch vụ Microservices](#13-triển-khai-đồng-thời-05-dịch-vụ-microservices)
   - [1.4. Cấu hình Nginx Virtual Host cho 02 website độc lập](#14-cấu-hình-nginx-virtual-host-cho-02-website-độc-lập)
   - [1.5. Tổng kết và bài học kinh nghiệm — Bài tập 1](#15-tổng-kết-và-bài-học-kinh-nghiệm--bài-tập-1)
3. [Bài tập 2: Xây dựng và tích hợp dịch vụ API (Kế thừa hạ tầng Bài tập 1)](#bài-tập-2-xây-dựng-và-tích-hợp-dịch-vụ-api-kế-thừa-hạ-tầng-bài-tập-1)
   - [2.1. Phát triển Backend RESTful API trên Node-RED](#21-phát-triển-backend-restful-api-trên-node-red)
   - [2.2. Định tuyến API qua Nginx Reverse Proxy](#22-định-tuyến-api-qua-nginx-reverse-proxy)
   - [2.3. Tích hợp Frontend gọi API bằng JavaScript Fetch API](#23-tích-hợp-frontend-gọi-api-bằng-javascript-fetch-api)
   - [2.4. Tổng kết và bài học kinh nghiệm — Bài tập 2](#24-tổng-kết-và-bài-học-kinh-nghiệm--bài-tập-2)
4. [Hướng dẫn tái triển khai dự án](#hướng-dẫn-tái-triển-khai-dự-án)

---

## TỔNG QUAN KIẾN TRÚC VÀ CẤU TRÚC DỰ ÁN

### Sơ đồ luồng xử lý hệ thống

```text
Người dùng (Internet / Trình duyệt HTTPS)
        │
        ├── https://web1.vutuyet.id.vn          (Website 1 - Student Dashboard)
        ├── https://web1.vutuyet.id.vn/api/...  (RESTful API - Node-RED)
        └── https://web2.vutuyet.id.vn          (Website 2 - Độc lập)
        │
        ▼
[ Cloudflare Edge + SSL/TLS HTTPS ]
        │  (Encrypted QUIC Tunnel)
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

### Cấu trúc thư mục dự án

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

**Ảnh minh chứng cấu trúc thư mục dự án định danh (`BTL_Web_VuThiAnhTuyet_K235480106078`):**

![Cấu trúc thư mục dự án BTL_Web_VuThiAnhTuyet_K235480106078](images/b0_cau_truc_thu_muc_du_an.png)

---

## BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN (MULTI-DOMAIN HOSTING)

### 1.1. Thiết lập môi trường hệ điều hành Linux (Ubuntu WSL2)

Hệ thống được triển khai trên môi trường ảo hóa **Ubuntu Linux chạy trên nền tảng WSL2 (Windows Subsystem for Linux 2)** của hệ điều hành Windows.

Lệnh kiểm tra nhân Linux và phiên bản Ubuntu đã cài đặt:

```bash
uname -a && lsb_release -a
```

**Ảnh minh chứng môi trường hệ điều hành Linux (Ubuntu WSL2):**

![Kiểm tra môi trường Ubuntu WSL2](images/b1_01_ubuntu_wsl.png)

---

### 1.2. Cài đặt Docker và Docker Compose

Trên môi trường Ubuntu WSL2, tiến hành cài đặt hoàn chỉnh **Docker Engine** cùng plugin **Docker Compose v2** để phục vụ việc đóng gói và điều phối đồng thời các dịch vụ.

Lệnh kiểm tra phiên bản Docker và Docker Compose:

```bash
docker --version && docker compose version
```

**Ảnh minh chứng cài đặt thành công Docker và Docker Compose:**

![Kiểm tra phiên bản Docker và Docker Compose](images/b1_02_docker_compose_version.png)

---

### 1.3. Triển khai đồng thời 05 dịch vụ Microservices

Hệ thống khởi chạy đồng thời **05 dịch vụ độc lập** trong cùng mạng nội bộ `btl_vutuyet_net`:

| STT | Tên dịch vụ | Tên Container | Image | Cổng | Vai trò |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | `nginx` | `btl_vutuyet_nginx` | `nginx:alpine` | `80:80` | Web Server đa tên miền & Reverse Proxy |
| 2 | `nodered` | `btl_vutuyet_nodered` | `nodered/node-red:latest` | `1880:1880` | Nền tảng phát triển Backend RESTful API |
| 3 | `mariadb` | `btl_vutuyet_mariadb` | `mariadb:latest` | `3306` (nội bộ) | Hệ quản trị cơ sở dữ liệu quan hệ |
| 4 | `phpmyadmin` | `btl_vutuyet_phpmyadmin` | `phpmyadmin:latest` | `8080:80` | Giao diện web quản trị MariaDB |
| 5 | `cloudflared` | `btl_vutuyet_cloudflared` | `cloudflare/cloudflared:latest` | Tunnel HTTPS | Xuất bản tên miền phụ thật ra Internet |

#### Tệp cấu hình `docker-compose.yml`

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

#### Tệp mẫu biến môi trường `.env.example`

```env
TUNNEL_TOKEN=your_cloudflare_tunnel_token_here
MARIADB_ROOT_PASSWORD=your_root_password
MARIADB_DATABASE=btl_web_vutuyet
MARIADB_USER=vutuyet
MARIADB_PASSWORD=your_user_password
```

*(Tệp `.env` chứa token và mật khẩu thật được loại trừ trong `.gitignore` nhằm đảm bảo an toàn bảo mật khi công khai mã nguồn trên GitHub.)*

#### Khởi chạy và kiểm chứng 05 dịch vụ

```bash
cd /mnt/d/code_web/BTL_Web_VuThiAnhTuyet_K235480106078
docker compose up -d
docker compose ps
```

**Ảnh minh chứng khởi chạy thành công đồng thời 05 dịch vụ (`Up`):**

![Trạng thái 05 dịch vụ Docker Compose](images/b1_03_docker_compose_5_services.png)

**Ảnh minh chứng kết nối Cloudflare Tunnel (`Registered tunnel connection` & `Environment is healthy`):**

```bash
docker logs --tail 25 btl_vutuyet_cloudflared
```

![Log kết nối Cloudflare Tunnel](images/b1_05_cloudflared_logs.png)

**Ảnh minh chứng hệ quản trị cơ sở dữ liệu MariaDB hoạt động và khởi tạo database `btl_web_vutuyet`:**

```bash
docker exec btl_vutuyet_mariadb mariadb -uvutuyet -p*** -e "SHOW DATABASES;"
```

![Kiểm tra MariaDB](images/b1_06_mariadb_check.png)

**Ảnh minh chứng quản trị MariaDB thông qua phpMyAdmin (`http://localhost:8080`):**

![Giao diện phpMyAdmin](images/b1_07_phpmyadmin.png)

**Ảnh minh chứng dịch vụ Node-RED vận hành ổn định (`http://localhost:1880`):**

![Giao diện Node-RED đang chạy](images/b1_08_nodered_running.png)

---

### 1.4. Cấu hình Nginx Virtual Host cho 02 website độc lập

Trong Bài tập 1, cấu hình tệp `nginx/conf.d/websites.conf` với 02 khối `server` (Virtual Host) tách biệt theo `server_name` để vận hành độc lập 02 website tương ứng với 02 tên miền phụ thực tế `web1.vutuyet.id.vn` và `web2.vutuyet.id.vn`:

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

Kiểm tra cú pháp cấu hình Nginx trước khi chạy:

```bash
docker exec btl_vutuyet_nginx nginx -t
cat nginx/conf.d/websites.conf
```

**Ảnh minh chứng kiểm tra cấu hình Virtual Host trên Nginx (`syntax is ok` / `test is successful`):**

![Kiểm tra cấu hình Nginx Virtual Host](images/b1_04_nginx_config_test.png)

#### Kết quả vận hành thực tế 02 website qua tên miền thật trên Internet

Cả 02 website đều được thiết kế giao diện riêng biệt, thể hiện rõ thông tin định danh cá nhân sinh viên (**Vũ Thị Ánh Tuyết – K235480106078 – Lớp K59.KMT.K01 – Học phần Lập trình Web**) và được cấp chứng chỉ HTTPS tự động qua Cloudflare Tunnel:

**1. Website 1 — `https://web1.vutuyet.id.vn`:**

![Website 1 chạy thực tế qua tên miền web1.vutuyet.id.vn](images/b1_09_website1_domain.png)

**2. Website 2 — `https://web2.vutuyet.id.vn`:**

![Website 2 chạy thực tế qua tên miền web2.vutuyet.id.vn](images/b1_10_website2_domain.png)

---

### 1.5. Tổng kết và bài học kinh nghiệm — Bài tập 1

#### Các lỗi kỹ thuật đã gặp và phương pháp khắc phục

1. **Lỗi xung đột cổng (`80`, `1880`, `8080`) do container cũ tự khởi động lại:**
   - *Hiện tượng:* Khi triển khai thư mục dự án mới, các container cũ từ phiên thực hành trước đó (có thuộc tính `restart: unless-stopped`) tự động chạy khi WSL khởi động, chiếm sẵn cổng `80`, `1880` và `8080`.
   - *Khắc phục:* Kiểm tra toàn bộ container bằng `docker ps -a`, dừng và gỡ bỏ các container cũ (`docker rm -f ...`) trước khi khởi chạy `docker compose up -d` trong dự án mới.

2. **Lỗi `502 Bad Gateway` khi truy cập tên miền công khai trên trình duyệt (dù `curl` từ WSL trả `HTTP/2 200`):**
   - *Nguyên nhân:* Phân tích `CF-RAY` và tiến trình hệ thống (`tasklist | findstr /i cloudflared`) phát hiện có một dịch vụ **`cloudflared.exe` cũ chạy ngầm dưới dạng Windows Service** dùng chung `TUNNEL_TOKEN` với container `btl_vutuyet_cloudflared`. Khi trình duyệt/điện thoại đi qua cụm biên **Singapore (`SIN`)**, Cloudflare định tuyến vào `cloudflared.exe` trên Windows — vốn không nằm trong Docker network nên không phân giải được host `http://nginx:80`, sinh ra lỗi `502 Bad Gateway`. Trong khi đó, yêu cầu `curl` từ WSL đi qua **Hong Kong (`HKG`)** lại trúng container Docker nên trả `200 OK`.
   - *Khắc phục:* Mở `services.msc` trên Windows, dừng (`Stop`) và vô hiệu hóa (`Disabled`) dịch vụ **Cloudflared agent** để chỉ còn duy nhất container `btl_vutuyet_cloudflared` bên trong mạng `btl_vutuyet_net` đảm nhận định tuyến Tunnel. Sau khi tắt, cả hai tên miền `https://web1.vutuyet.id.vn` và `https://web2.vutuyet.id.vn` hoạt động ổn định `200 OK` trên mọi thiết bị.

3. **Vấn đề phân quyền lưu trữ MariaDB trên WSL2 (`/mnt/d`):**
   - *Nguyên nhân:* Bind-mount thư mục dữ liệu MariaDB trực tiếp lên phân vùng NTFS của Windows (`/mnt/d/...`) dễ gây xung đột quyền sở hữu tệp (`chown`) và khóa tệp InnoDB.
   - *Khắc phục:* Sử dụng **Docker Named Volume (`mariadb_data:/var/lib/mysql`)** để lưu dữ liệu trên hệ thống tệp gốc Linux của WSL2, đảm bảo hiệu năng cao và không lỗi quyền.

4. **Bảo vệ bí mật cấu hình khi chia sẻ mã nguồn công khai:**
   - *Khắc phục:* Tách `TUNNEL_TOKEN` và mật khẩu MariaDB sang tệp `.env`, cấu hình `.gitignore` không theo dõi `.env`, đồng thời cung cấp `.env.example` để người khác vẫn tái triển khai được dễ dàng.

#### Kiến thức rút ra
- Nắm vững kiến trúc triển khai **Microservices** bằng Docker Compose, cách quản lý mạng nội bộ (`bridge network`), cơ chế phân giải DNS theo tên dịch vụ (`nginx`, `nodered`, `mariadb`) và lưu trữ bền vững bằng `volumes`.
- Hiểu rõ cơ chế **Name-based Virtual Hosting** trong Nginx để chạy nhiều website độc lập trên cùng một cổng vật lý `80`.
- Hiểu nguyên lý hoạt động và kỹ thuật gỡ lỗi thực tế của **Cloudflare Tunnel** (xuất bản dịch vụ cục bộ ra Internet có HTTPS mà không cần mở port NAT trên router).

---

## BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API (KẾ THỪA HẠ TẦNG BÀI TẬP 1)

### 2.1. Phát triển Backend RESTful API trên Node-RED

Kế thừa trực tiếp hạ tầng 05 dịch vụ từ Bài tập 1, tiến hành xây dựng RESTful API tại endpoint **`GET /api/tacke`** bằng sự kết hợp của 03 node chuẩn trong Node-RED (`nodered/flows.json`):

1. **`http in`** (`GET /api/tacke`): Tiếp nhận yêu cầu HTTP GET từ Nginx Reverse Proxy (bao gồm cả tham số truy vấn `msg.req.query` và `msg.req.headers`).
2. **`function`** (*Thuật toán phân loại & thống kê SV*): Thực hiện thuật toán xử lý dữ liệu tự thiết kế:
   - **Phân loại sinh viên** theo ngưỡng số tiền đóng góp (`money >= 400`: `"Cao"`, `money >= 250`: `"Trung bình"`, còn lại: `"Thấp"`).
   - **Sắp xếp giảm dần** theo `money` và tự động gắn thứ hạng `rank` (`1, 2, 3, ...`).
   - **Hỗ trợ lọc linh hoạt** theo query string `?level=Cao`, `?level=Trung bình`, `?level=Thấp`.
   - **Tính toán thống kê tổng hợp** (`summary`): tổng số sinh viên, tổng số tiền, mức trung bình/SV và số lượng từng phân loại.
   - **Hỗ trợ HTTP Content Negotiation**: tự động trả về **JSON thuần** (`application/json; charset=utf-8`) cho các lời gọi `fetch()` / `curl` / `?format=json`, đồng thời hiển thị **giao diện API Explorer trực quan** khi người dùng mở trực tiếp endpoint bằng trình duyệt.
3. **`http response`**: Phản hồi kết quả HTTP `200 OK` kèm header `Content-Type` phù hợp.

#### Đoạn mã thuật toán xử lý trong node `function` (`nodered/flows.json`)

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
    if (sv.money >= 400) {
        level = "Cao";
    } else if (sv.money >= 250) {
        level = "Trung bình";
    }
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

// 5. Tính toán thống kê tổng hợp
const totalMoney = filteredList.reduce((sum, sv) => sum + sv.money, 0);
const avgMoney = filteredList.length > 0 ? Math.round(totalMoney / filteredList.length) : 0;

// 6. Đóng gói cấu trúc JSON phản hồi chuẩn
const apiData = {
    ok: 1,
    msg: "thành công",
    author: {
        name: "Vũ Thị Ánh Tuyết",
        msv: "K235480106078",
        class: "K59.KMT.K01",
        course: "Lập trình Web"
    },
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

#### Định dạng JSON phản hồi mẫu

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

**Ảnh minh chứng sơ đồ luồng xử lý (Flow) trên Node-RED (`http in` → `function` → `http response`):**

![Sơ đồ Flow API trên Node-RED](images/b2_02_nodered_flow.png)

**Ảnh minh chứng mã nguồn thuật toán trong node `function` của Node-RED:**

![Mã nguồn thuật toán trong node Function](images/b2_03_nodered_function.png)

---

### 2.2. Định tuyến API qua Nginx Reverse Proxy

Để giao diện Frontend tại `https://web1.vutuyet.id.vn` có thể gọi API bằng JavaScript mà **không gặp lỗi CORS** (khác nguồn gốc tên miền/cổng) và **không gặp lỗi Mixed Content** (trang HTTPS gọi tới HTTP cổng `1880`), bổ sung khối `location /api/` với chỉ thị `proxy_pass http://nodered:1880;` vào tệp `nginx/conf.d/websites.conf`:

```nginx
# Virtual Host 1: Website 1 + Reverse Proxy tới Node-RED API
server {
    listen 80;
    server_name web1.vutuyet.id.vn;

    root /usr/share/nginx/website1;
    index index.html;

    # Phục vụ giao diện Frontend Website 1
    location / {
        try_files $uri $uri/ =404;
    }

    # Bài tập 2: Định tuyến API sang dịch vụ Node-RED (Reverse Proxy)
    # Giúp Frontend gọi /api/... cùng origin (tránh lỗi CORS & Mixed Content)
    location /api/ {
        proxy_pass http://nodered:1880;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# Virtual Host 2: Website 2 chạy độc lập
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

Nạp lại cấu hình Nginx không làm gián đoạn dịch vụ:

```bash
docker exec btl_vutuyet_nginx nginx -t && docker exec btl_vutuyet_nginx nginx -s reload
```

**Ảnh minh chứng kiểm tra cấu hình Reverse Proxy `location /api/` trên Nginx:**

![Kiểm tra cấu hình Nginx Reverse Proxy](images/b2_01_nginx_reverse_proxy.png)

#### Kiểm thử Endpoint API công khai qua tên miền thật

**1. Phản hồi Raw JSON chuẩn (`https://web1.vutuyet.id.vn/api/tacke?format=json`):**

![Kết quả Raw JSON từ API qua tên miền thật](images/b2_04_api_json_domain.png)

**2. Giao diện API Explorer trực quan (`https://web1.vutuyet.id.vn/api/tacke`):**

![Giao diện trực quan API /api/tacke](images/b2_06_website1_api_dashboard.png)

**3. Kiểm chứng thuật toán lọc theo tham số truy vấn (`https://web1.vutuyet.id.vn/api/tacke?level=Cao`):**

![Kiểm thử bộ lọc mức Cao của API](images/b2_05_api_filter_cao.png)

---

### 2.3. Tích hợp Frontend gọi API bằng JavaScript Fetch API

Trên tệp `website1/index.html` (`https://web1.vutuyet.id.vn`), lập trình JavaScript bất đồng bộ (`async/await` kết hợp `fetch()`) gọi tới đường dẫn tương đối `/api/tacke` (cùng origin với trang web), phân tích dữ liệu JSON nhận về và cập nhật động lên giao diện:
- Hiển thị thông tin cá nhân sinh viên thực hiện (**Vũ Thị Ánh Tuyết – K235480106078 – K59.KMT.K01 – Lập trình Web**).
- Hiển thị trạng thái kết nối API (`API Online (HTTP 200 • ok=1)`), 4 thẻ thống kê tổng hợp (`Tổng sinh viên`, `Tổng số tiền`, `Trung bình / SV`, `Số SV mức Cao`).
- Hỗ trợ các nút lọc gọi trực tiếp API kèm query string (`Tất cả`, `Mức Cao`, `Trung bình`, `Thấp`) và render thẻ sinh viên kèm huy hiệu phân loại.

#### Đoạn mã JavaScript tiêu biểu trong `website1/index.html`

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

        // Cập nhật 4 thẻ thống kê
        document.getElementById("totalStudents").textContent = summary.total_students;
        document.getElementById("totalMoney").textContent =
            Number(summary.total_money).toLocaleString("vi-VN") + " đ";
        document.getElementById("avgMoney").textContent =
            Number(summary.avg_money).toLocaleString("vi-VN") + " đ";
        document.getElementById("highStudents").textContent = summary.high_count;

        // Render danh sách thẻ sinh viên và khung JSON phản hồi
        document.getElementById("rawJson").textContent = JSON.stringify(data, null, 2);
        renderStudentCards(students);
    } catch (error) {
        console.error("Lỗi gọi API:", error);
    }
}

// Tự động gọi API ngay khi mở trang
loadStudents();
```

#### Minh chứng kết quả tích hợp Frontend trên trình duyệt qua tên miền thật

**1. Giao diện Frontend Student Dashboard hiển thị dữ liệu lấy từ Node-RED API (`https://web1.vutuyet.id.vn`):**

![Giao diện Frontend gọi API thành công](images/b2_08_website1_frontend_dashboard.png)

**2. Kiểm chứng qua DevTools → Tab `Network` (`Fetch/XHR`) xác nhận `GET https://web1.vutuyet.id.vn/api/tacke` thành công, không phát sinh lỗi CORS hay Mixed Content:**

![Kiểm chứng gọi Fetch API thành công trên DevTools Network](images/b2_07_website1_network_200.png)

---

### 2.4. Tổng kết và bài học kinh nghiệm — Bài tập 2

#### Các lỗi kỹ thuật đã gặp và phương pháp khắc phục

1. **Nguy cơ lỗi bảo mật CORS và Mixed Content khi gọi API giữa Frontend và Node-RED:**
   - *Phân tích:* Nếu gọi trực tiếp `http://<ip>:1880/api/tacke` từ trang HTTPS `https://web1.vutuyet.id.vn`, trình duyệt sẽ chặn ngay lập tức do vi phạm chính sách **Same-Origin Policy (CORS)** và **Mixed Content** (nhúng tài nguyên HTTP không mã hóa trong trang HTTPS).
   - *Khắc phục:* Sử dụng **Nginx Reverse Proxy** định tuyến `/api/` về `http://nodered:1880` trong mạng nội bộ Docker. Trình duyệt chỉ gọi `fetch("/api/tacke")` trên cùng giao thức HTTPS và cùng tên miền `web1.vutuyet.id.vn`, giải quyết triệt để cả hai lỗi.

2. **Xung đột định dạng phản hồi khi vừa cần trả JSON cho JavaScript vừa muốn giao diện trực quan trên trình duyệt:**
   - *Phân tích:* Nếu node `http response` cấu hình cứng header `Content-Type: application/json`, mọi phản hồi đều bị ép kiểu JSON; ngược lại nếu chỉ trả HTML thì `await response.json()` trên Frontend sẽ gặp lỗi parse JSON.
   - *Khắc phục:* Áp dụng chuẩn **HTTP Content Negotiation** trong node `function` — kiểm tra `Accept` header và tham số `?format=json` để thiết lập động `msg.headers["Content-Type"]` (trả JSON thuần cho `fetch()`/`curl`/`?format=json`, trả giao diện HTML trực quan khi mở trực tiếp bằng trình duyệt), đồng thời để trống phần `headers` cố định trên node `http response`.

3. **Lưu ý khi khởi động lại Node-RED và kiểm tra trên DevTools:**
   - Khi cập nhật `nodered/flows.json`, `docker compose restart nodered` cần khoảng ~10 giây để dừng an toàn trước khi nạp lại flow mới (hoặc dùng `docker compose restart -t 1 nodered` khi cần tải lại nhanh).
   - Khi kiểm tra `Fetch/XHR` trên DevTools cần đứng đúng trang Frontend (`https://web1.vutuyet.id.vn`) và dùng `Ctrl + Shift + R` để tránh cache phiên bản HTML cũ.

#### Kiến thức rút ra
- Thành thạo quy trình xây dựng một **RESTful API hoàn chỉnh** trên Node-RED với thuật toán xử lý, phân loại, sắp xếp và lọc dữ liệu theo query parameter.
- Hiểu sâu vai trò cốt lõi của **Reverse Proxy (Nginx)** trong kiến trúc web hiện đại: ẩn cổng backend nội bộ, hợp nhất origin để tránh CORS/Mixed Content và chuyển tiếp đầy đủ thông tin client qua các header `X-Forwarded-*`.
- Nắm vững kỹ thuật lập trình bất đồng bộ phía Client với **JavaScript `fetch` API (`async/await`)**, xử lý lỗi mạng an toàn và sử dụng **Chrome/Cốc Cốc DevTools (Network)** để kiểm chứng API thực tế.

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

---

*Báo cáo được hoàn thiện phục vụ học phần **Lập trình Web** — Sinh viên thực hiện: **Vũ Thị Ánh Tuyết (`K235480106078`)** — Lớp **K59.KMT.K01**.*
