# BÀI TẬP LỚN - LẬP TRÌNH WEB

## Thông tin sinh viên

| Nội dung | Giá trị |
|---|---|
| Họ và tên | **Nguyễn Văn Thanh** |
| Mã sinh viên | **K235480106064** |
| Lớp | **K59KTP** |
| Tên học phần | **Lập trình Web** |
| Tên dự án | **BTL_Web_NguyenVanThanh** |

## Mục lục

- [1. Tổng quan kiến trúc](#1-tổng-quan-kiến-trúc)
- [2. Bài tập 1 - Hạ tầng máy chủ và đa tên miền](#2-bài-tập-1---hạ-tầng-máy-chủ-và-đa-tên-miền)
- [3. Bài tập 2 - Dịch vụ API và tích hợp Frontend](#3-bài-tập-2---dịch-vụ-api-và-tích-hợp-frontend)
- [4. Cách chạy lại dự án](#4-cách-chạy-lại-dự-án)
- [5. Tổng kết và bài học kinh nghiệm](#5-tổng-kết-và-bài-học-kinh-nghiệm)

---

## 1. Tổng quan kiến trúc

Dự án được triển khai trên **WSL2 (Ubuntu 26.04.1 LTS)** bằng **Docker + Docker Compose**, sử dụng **Cloudflare Tunnel** để đưa các sub-domain thật ra Internet.

```
Internet
   │
   ▼
Cloudflare (DNS + Tunnel)
   │  HTTPS
   ▼
cloudflared (container)
   │  http://nginx:80
   ▼
┌─────────────────────────────────────────────┐
│                   NGINX                      │
│  web1.thanhdayne.id.vn  →  /usr/share/nginx/html/site1
│  web2.thanhdayne.id.vn  →  /usr/share/nginx/html/site2
│  web1.../api/           →  http://nodered:1880/
└─────────────────────────────────────────────┘
          │                         │
          ▼                         ▼
     Node-RED :1880            MariaDB :3306
                                    ▲
                                    │
                             phpMyAdmin :8080
```

Các dịch vụ chạy đồng thời:

| Container | Image | Chức năng |
|---|---|---|
| `nginx` | `nginx:alpine` | Reverse proxy / virtual host cho 2 website |
| `nodered` | `nodered/node-red:latest` | Backend REST API `/api/tacke` |
| `mariadb` | `mariadb:latest` | Hệ quản trị CSDL |
| `phpmyadmin` | `phpmyadmin/phpmyadmin` | Giao diện quản trị CSDL |
| `cloudflare` | `cloudflare/cloudflared:latest` | Tunnel đưa domain ra Internet |

---

## 2. Bài tập 1 - Hạ tầng máy chủ và đa tên miền

### 2.1. Môi trường hệ điều hành và công cụ

- Windows 11 + **WSL2**, distro **Ubuntu 26.04.1 LTS** (kernel `6.18.33.2-microsoft-standard-WSL2`).
- **Docker 29.8.1**, **Docker Compose v5.5.1**.
- Thư mục dự án: `/home/thanhmau/BTL_Web_NguyenVanThanh` (tên project Docker giữ là `baitap` để không mất volume dữ liệu).

![Môi trường hệ thống và các container đang chạy](images/01-moi-truong-he-thong.png)

### 2.2. Cấu trúc thư mục dự án

```
BTL_Web_NguyenVanThanh/
├── .env                  # Chứa token Cloudflare Tunnel (không commit)
├── .gitignore
├── docker-compose.yml
├── nginx.conf
├── site1/
│   └── index.html        # Website 1 + gọi API Node-RED
├── site2/
│   └── index.html        # Website 2
└── images/               # Ảnh minh chứng
```

![Cấu trúc thư mục dự án](images/02-cau-truc-du-an.png)

### 2.3. Cấu hình `docker-compose.yml`

```yaml
name: baitap

services:
  nginx:
    image: nginx:alpine
    container_name: nginx
    restart: always
    ports:
      - "80:80"
    volumes:
      - ./site1:/usr/share/nginx/html/site1
      - ./site2:/usr/share/nginx/html/site2
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro

  nodered:
    image: nodered/node-red:latest
    container_name: nodered
    restart: always
    ports:
      - "1880:1880"
    volumes:
      - nodered_data:/data

  mariadb:
    image: mariadb:latest
    container_name: mariadb
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: app_db
    volumes:
      - db_data:/var/lib/mysql

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: phpmyadmin
    restart: always
    ports:
      - "8080:80"
    environment:
      PMA_HOST: mariadb

  cloudflare:
    image: cloudflare/cloudflared:latest
    container_name: cloudflare
    restart: always
    command: tunnel --no-autoupdate run --token ${CLOUDFLARE_TUNNEL_TOKEN}

volumes:
  nodered_data:
  db_data:
```

> Token Cloudflare được đặt trong file `.env` (đã thêm vào `.gitignore`) để **không bị lộ khi push GitHub**:
>
> ```env
> CLOUDFLARE_TUNNEL_TOKEN=<token-cua-ban>
> ```

![docker-compose.yml - phần 1](images/03-docker-compose-1.png)

![docker-compose.yml - phần 2](images/03-docker-compose-2.png)

### 2.4. Cấu hình Nginx (Virtual Host + Reverse Proxy)

```nginx
# Website 1: Tích hợp API Node-RED
server {
    listen 80;
    server_name web1.thanhdayne.id.vn;

    location / {
        root /usr/share/nginx/html/site1;
        index index.html;
    }

    # Proxy kết nối /api/ sang Node-RED
    location /api/ {
        proxy_pass http://nodered:1880/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

# Website 2: Website thứ hai chạy song song
server {
    listen 80;
    server_name web2.thanhdayne.id.vn;

    location / {
        root /usr/share/nginx/html/site2;
        index index.html;
    }
}
```

![Cấu hình nginx.conf](images/04-nginx-config.png)

### 2.5. Cloudflare Tunnel

- Tunnel ID: `51199efe-5103-4716-8801-3e99494a02f2`.
- Public Hostname được cấu hình trên Cloudflare:

| Sub-domain | Service |
|---|---|
| `web1.thanhdayne.id.vn` | `http://nginx:80` |
| `web2.thanhdayne.id.vn` | `http://nginx:80` |

Cloudflared trong Docker đăng ký thành công 4 kết nối tới Cloudflare và nhận đúng cấu hình ingress:

![Cloudflared đăng ký tunnel và nhận cấu hình](images/09-cloudflare-tunnel.png)

> **Lưu ý quan trọng:** trên máy từng tồn tại **service Windows `Cloudflared`** chạy cùng tunnel. Service này không phân giải được hostname `nginx` của Docker nên trả lỗi **502**, đồng thời giữ kết nối khiến connector Docker không nhận được request. Đã khắc phục bằng cách dừng service Windows:
>
> ```powershell
> Stop-Service Cloudflared -Force
> Set-Service Cloudflared -StartupType Manual
> ```

### 2.6. Kết quả vận hành

**Website 1:** <https://web1.thanhdayne.id.vn>

![Website 1 chạy qua tên miền thật](images/06-web1.png)

**Website 2:** <https://web2.thanhdayne.id.vn>

![Website 2 chạy qua tên miền thật](images/07-web2.png)

**phpMyAdmin:** <http://localhost:8080>

![Giao diện phpMyAdmin](images/10-phpmyadmin.png)

### 2.7. Tổng kết Bài tập 1

- Đã dựng thành công môi trường WSL2 + Docker + Docker Compose.
- Nginx phục vụ độc lập 2 website theo `server_name` (virtual host).
- Cloudflare Tunnel đưa 2 sub-domain thật ra Internet qua HTTPS, không cần mở port trên router.
- Bài học: khi vừa có cloudflared chạy dạng service Windows vừa có container Docker dùng **cùng một tunnel**, request sẽ bị chia/định tuyến sai. Cần đảm bảo chỉ một connector phù hợp (Docker) hoạt động, hoặc cấu hình origin đúng theo môi trường của connector.

---

## 3. Bài tập 2 - Dịch vụ API và tích hợp Frontend

### 3.1. Xây dựng API bằng Node-RED

Flow gồm 3 node: **`http in` (GET `/tacke`)** → **`function` (tạo JSON)** → **`http response`**.

![Flow Node-RED](images/05-node-red-flow.png)

Nội dung node `function`:

```javascript
msg.payload = {
    "ok": 1,
    "msg": "thành công",
    "dssv": [
        { "name": "Thanh", "NoPro": 123 },
        { "name": "Thenk", "NoPro": 456 }
    ]
};
return msg;
```

### 3.2. Định tuyến API qua Nginx

Trong `nginx.conf`, request `/api/...` của website 1 được chuyển tới Node-RED:

```nginx
location /api/ {
    proxy_pass http://nodered:1880/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

Nhờ đó trình duyệt gọi **cùng origin** `https://web1.thanhdayne.id.vn/api/tacke`, tránh hoàn toàn lỗi **CORS** và **Mixed Content**.

### 3.3. Endpoint và dữ liệu trả về

**Endpoint:** <https://web1.thanhdayne.id.vn/api/tacke>

```json
{
  "ok": 1,
  "msg": "thành công",
  "dssv": [
    { "name": "Thanh", "NoPro": 123 },
    { "name": "Thenk", "NoPro": 456 }
  ]
}
```

![Kết quả gọi API trả JSON](images/08-api-tacke.png)

### 3.4. Tích hợp Frontend bằng JavaScript `fetch`

Trong `site1/index.html`, dữ liệu được tải tự động khi mở trang và hiển thị lên giao diện:

```javascript
window.addEventListener('DOMContentLoaded', loadData);

async function loadData() {
    document.getElementById('msg').innerText = "Đang kết nối API...";
    try {
        // Gọi API tới /api/tacke qua Reverse Proxy Nginx
        const response = await fetch('/api/tacke');
        const data = await response.json();

        if (data.ok === 1) {
            document.getElementById('msg').innerText = "Trạng thái: " + data.msg;
            const list = document.getElementById('student-list');
            list.innerHTML = "";

            data.dssv.forEach(student => {
                const li = document.createElement('li');
                li.innerHTML = `<b>Họ tên:</b> ${student.name} | <b>NoPro:</b> ${student.NoPro}`;
                list.appendChild(li);
            });
        }
    } catch (err) {
        console.error(err);
        document.getElementById('msg').innerText = "Lỗi khi gọi API!";
    }
}
```

Kết quả hiển thị trên Website 1 (trạng thái "thành công", danh sách Thanh/Thenk):

![Website 1 hiển thị dữ liệu từ API](images/06-web1.png)

### 3.5. Tổng kết Bài tập 2

- Xây dựng được REST API đơn giản bằng Node-RED (`http in` → `function` → `http response`).
- Nginx đóng vai trò reverse proxy, đưa API về cùng origin với website nên không gặp CORS/Mixed Content.
- Frontend dùng `fetch` bất đồng bộ, xử lý JSON và render danh sách ra DOM.
- Bài học: nên dùng đường dẫn tương đối (`/api/...`) thay vì URL tuyệt đối để tránh lỗi bảo mật và thuận tiện khi đổi môi trường.

---

## 4. Cách chạy lại dự án

```bash
# 1. Di chuyển vào thư mục dự án
cd /home/thanhmau/BTL_Web_NguyenVanThanh

# 2. Tạo file .env chứa token tunnel (không commit)
echo "CLOUDFLARE_TUNNEL_TOKEN=<token-cua-ban>" > .env

# 3. Khởi chạy toàn bộ dịch vụ
docker compose up -d

# 4. Kiểm tra trạng thái
docker compose ps
docker logs cloudflare --tail 20
```

Trên Windows, đảm bảo service `Cloudflared` không chạy trùng tunnel:

```powershell
Stop-Service Cloudflared -Force
Set-Service Cloudflared -StartupType Manual
```

---

## 5. Tổng kết và bài học kinh nghiệm

### Lỗi 1: Sub-domain trả về HTTP 530
- **Nguyên nhân:** token tunnel cũ đã hết hiệu lực/ tunnel bị xoá, cloudflared báo `Unauthorized: Tunnel not found`.
- **Khắc phục:** tạo tunnel mới, cập nhật token, cấu hình lại Public Hostname.

### Lỗi 2: Sub-domain trả về HTTP 502 dù tunnel đã kết nối
- **Nguyên nhân:** service Windows `Cloudflared` chạy song song, giữ tunnel nhưng không phân giải được `nginx` (hostname chỉ tồn tại trong mạng Docker).
- **Khắc phục:** dừng service Windows để connector Docker nhận request.

### Lỗi 3: Ảnh chụp màn hình bị trắng phần nội dung web
- **Nguyên nhân:** Chrome tăng tốc phần cứng/ DirectComposition khiến vùng nội dung không được GDI chụp lại.
- **Khắc phục:** chạy Chrome với `--disable-gpu --disable-direct-composition` khi chụp minh chứng.

### Kiến thức rút ra
- Hiểu rõ mô hình **reverse proxy / virtual host** của Nginx và cách `proxy_pass` chuyển tiếp API.
- Biết cách dùng **Cloudflare Tunnel** để public dịch vụ local an toàn, không mở port.
- Phân biệt lỗi **530** (tunnel không tồn tại) và **502** (connector/origin không phản hồi đúng).
- Biết cách tổ chức dự án Docker Compose, tách cấu hình nhạy cảm (token) ra `.env`.

---

## Liên kết

- Mã nguồn: <https://github.com/thenhdaynee/baitapthaycop>
- Website 1: <https://web1.thanhdayne.id.vn>
- Website 2: <https://web2.thanhdayne.id.vn>
- API: <https://web1.thanhdayne.id.vn/api/tacke>
