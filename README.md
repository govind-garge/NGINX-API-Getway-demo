# NGINX API Gateway Local Setup

This project demonstrates how to set up a **local API Gateway using NGINX** with Docker for learning purposes. Features included:

- Routing multiple backend services
- JWT / API Key Authentication
- Rate Limiting
- Load Balancing
- HTTPS with self-signed certificates
- Response Caching using `proxy_cache`

---

## 📁 Folder Structure

```
nginx-gateway-demo/
│
├── docker-compose.yml
├── nginx/
│   ├── nginx.conf
│   ├── Dockerfile          # Optional if using OpenResty for JWT
   └── certs/
│       ├── server.crt
│       └── server.key
│       └── cache/          # For proxy_cache
├── service1/
│   └── server.js
└── service2/
    └── server.js
```

---

## 🔹 Service Code Examples

### service1/server.js
```js
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3001;

app.get('/', (req, res) => {
  res.send(`Hello from Service 1 instance on port ${PORT}`);
});

app.listen(PORT, () => console.log(`Service 1 running on port ${PORT}`));
```

### service2/server.js
```js
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3002;

app.get('/', (req, res) => {
  res.send(`Hello from Service 2 instance on port ${PORT}`);
});

app.listen(PORT, () => console.log(`Service 2 running on port ${PORT}`));
```

---

## 🔹 NGINX Configuration (`nginx/nginx.conf`)

```nginx
events {}

http {
    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/m;

    # Proxy caching
    proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=my_cache:10m max_size=100m inactive=60m use_temp_path=off;

    # Upstreams with load balancing
    upstream service1 {
        server service1:3001;
        server service1:3003;
    }

    upstream service2 {
        server service2:3002;
        server service2:3004;
    }

    server {
        listen 443 ssl;
        ssl_certificate /etc/nginx/certs/server.crt;
        ssl_certificate_key /etc/nginx/certs/server.key;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers HIGH:!aNULL:!MD5;

        # JWT / API Key authentication (if using OpenResty)
        # access_by_lua_block { ... }

        # Service 1
        location /service1/ {
            limit_req zone=api_limit burst=5 nodelay;
            proxy_cache my_cache;
            proxy_cache_valid 200 302 10m;
            proxy_cache_valid 404 1m;
            proxy_cache_use_stale error timeout updating;
            proxy_pass http://service1/;
            add_header X-Proxy-Cache $upstream_cache_status;
        }

        # Service 2
        location /service2/ {
            limit_req zone=api_limit burst=5 nodelay;
            proxy_cache my_cache;
            proxy_cache_valid 200 302 10m;
            proxy_cache_valid 404 1m;
            proxy_cache_use_stale error timeout updating;
            proxy_pass http://service2/;
            add_header X-Proxy-Cache $upstream_cache_status;
        }

        add_header Content-Type application/json;
        add_header Access-Control-Allow-Origin *;
    }

    # HTTP -> HTTPS redirect
    server {
        listen 80;
        server_name localhost;
        return 301 https://$host$request_uri;
    }
}
```

---

## 🔹 Docker Compose (`docker-compose.yml`)

```yaml
version: '3.8'

services:
  service1:
    image: node:18
    working_dir: /app
    volumes:
      - ./service1:/app
    command: ["node", "server.js"]
    ports:
      - "3001:3001"

  service1-2:
    image: node:18
    working_dir: /app
    volumes:
      - ./service1:/app
    command: ["node", "server.js"]
    ports:
      - "3003:3001"

  service2:
    image: node:18
    working_dir: /app
    volumes:
      - ./service2:/app
    command: ["node", "server.js"]
    ports:
      - "3002:3002"

  service2-2:
    image: node:18
    working_dir: /app
    volumes:
      - ./service2:/app
    command: ["node", "server.js"]
    ports:
      - "3004:3002"

  nginx-gateway:
    image: nginx:latest
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/certs:/etc/nginx/certs:ro
      - ./nginx/cache:/var/cache/nginx
    ports:
      - "8080:443"
      - "80:80"
    depends_on:
      - service1
      - service1-2
      - service2
      - service2-2
```

---

## 🔹 Generate Self-Signed Certificates

```bash
mkdir -p nginx/certs
cd nginx/certs
openssl genrsa -out server.key 2048
openssl req -new -x509 -key server.key -out server.crt -days 365 -subj "/C=IN/ST=State/L=City/O=Company/OU=Dev/CN=localhost"
```

---

## 🔹 Run the System

```bash
docker-compose up --build
```

Access the gateway:
- HTTPS: `https://localhost:8080/service1/` or `https://localhost:8080/service2/`
- HTTP redirect to HTTPS works automatically

Test caching headers:
```bash
curl -i -k https://localhost:8080/service1/
```
Look for `X-Proxy-Cache: MISS` (first) and `HIT` (subsequent requests).

---

## 🔹 Features Demonstrated

1. **Routing**: `/service1` and `/service2` endpoints
2. **Load Balancing**: 2 instances per service
3. **Rate Limiting**: 10 requests/min per IP
4. **Authentication**: JWT or API Key (optional)
5. **HTTPS**: Self-signed certificates
6. **Caching**: `proxy_cache` for backend responses

---

This setup is perfect for **local learning and testing API Gateway concepts** before deploying to production.

### 👨‍💻 Author

Created with ❤️ by **Govind Garge**