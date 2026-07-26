# KUI 快速搭建指南

## 📋 目录

1. [本地开发环境](#本地开发环境)
2. [Docker 部署](#docker-部署)
3. [生产环境部署](#生产环境部署)
4. [故障排查](#故障排查)

---

## 本地开发环境

### 前置要求

- Node.js >= 14.x
- npm 或 yarn
- Git

### 步骤 1: 克隆仓库

```bash
git clone https://github.com/xinyigan828-rgb/KUI.git
cd KUI
```

### 步骤 2: 安装依赖

```bash
npm install
```

### 步骤 3: 启动开发服务器

```bash
npm run dev
```

输出示例：
```
🎵 KUI 服务已启动: http://localhost:3000
📁 上传目录: /path/to/KUI/uploads
```

### 步骤 4: 访问应用

打开浏览器访问 `http://localhost:3000`

---

## Docker 部署

### 前置要求

- Docker >= 20.x
- Docker Compose >= 1.29.x

### 方法 1: 使用 Docker Compose（推荐）

```bash
# 构建并启动服务
docker-compose up -d

# 查看日志
docker-compose logs -f

# 停止服务
docker-compose down
```

### 方法 2: 使用 Docker CLI

```bash
# 构建镜像
docker build -t kui:latest .

# 运行容器
docker run -d \
  --name kui \
  -p 3000:3000 \
  -v $(pwd)/uploads:/app/uploads \
  kui:latest

# 查看日志
docker logs -f kui

# 停止容器
docker stop kui

# 删除容器
docker rm kui
```

---

## 生产环境部署

### 使用 PM2

#### 安装 PM2

```bash
npm install -g pm2
```

#### 启动应用

```bash
pm2 start server/index.js --name "kui-server"
```

#### 保存配置

```bash
pm2 save
pm2 startup
```

#### 常用命令

```bash
# 查看所有进程
pm2 list

# 查看日志
pm2 logs kui-server

# 重启应用
pm2 restart kui-server

# 停止应用
pm2 stop kui-server

# 删除应用
pm2 delete kui-server
```

### Nginx 反向代理

创建 Nginx 配置文件 `/etc/nginx/sites-available/kui`:

```nginx
upstream kui_app {
    server 127.0.0.1:3000;
}

server {
    listen 80;
    server_name your-domain.com;

    # 重定向到 HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com;

    # SSL 证书配置
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    # SSL 优化
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # 日志
    access_log /var/log/nginx/kui_access.log;
    error_log /var/log/nginx/kui_error.log;

    # 上传大小限制
    client_max_body_size 100M;

    location / {
        proxy_pass http://kui_app;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

启用配置：

```bash
sudo ln -s /etc/nginx/sites-available/kui /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

### 使用 systemd 服务

创建 `/etc/systemd/system/kui.service`:

```ini
[Unit]
Description=KUI MP3 Upload Service
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/home/user/KUI
ExecStart=/usr/bin/node /home/user/KUI/server/index.js
Restart=on-failure
RestartSec=5s
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

启用服务：

```bash
sudo systemctl daemon-reload
sudo systemctl enable kui
sudo systemctl start kui
sudo systemctl status kui
```

---

## 故障排查

### 问题 1: 端口已被占用

```bash
# 查看占用端口 3000 的进程
lsof -i :3000

# 使用其他端口
PORT=3001 npm run dev
```

### 问题 2: 上传文件失败

检查以下几点：

1. **权限问题**
   ```bash
   # 检查上传目录权限
   ls -la uploads/
   
   # 修复权限
   chmod 755 uploads/
   ```

2. **磁盘空间**
   ```bash
   # 检查磁盘空间
   df -h
   ```

3. **文件大小限制**
   - 检查 Nginx `client_max_body_size` 配置
   - 检查 Node.js 内存限制

### 问题 3: 无法访问已上传文件

```bash
# 检查文件是否存在
ls -la uploads/

# 检查服务日志
npm run dev  # 或 pm2 logs kui-server
```

### 问题 4: Docker 容器无法启动

```bash
# 查看容器日志
docker logs kui

# 检查容器状态
docker ps -a

# 重新构建镜像
docker build --no-cache -t kui:latest .
```

---

## 性能优化建议

### 1. 启用 Gzip 压缩

在 Nginx 中添加：

```nginx
gzip on;
gzip_types text/plain application/json text/css application/javascript;
gzip_min_length 1000;
```

### 2. 使用 CDN

将 uploads 目录通过 CDN 加速分发。

### 3. 定期清理过期文件

创建 cron 任务：

```bash
# 删除 30 天前的文件
find /path/to/uploads -type f -mtime +30 -delete
```

### 4. 增加内存限制

```bash
# Node.js
node --max-old-space-size=4096 server/index.js
```

---

## 监控和日志

### PM2 监控

```bash
# 实时监控
pm2 monit

# 生成日志分析报告
pm2 logs --lines 100
```

### Nginx 日志分析

```bash
# 查看访问日志
tail -f /var/log/nginx/kui_access.log

# 统计请求数最多的 IP
awk '{print $1}' /var/log/nginx/kui_access.log | sort | uniq -c | sort -rn | head
```

---

## 更新应用

```bash
# 拉取最新代码
git pull origin main

# 安装新依赖
npm install

# 重启服务
pm2 restart kui-server
# 或
docker-compose restart
```

---

## 需要帮助？

- 📖 查看 [README.md](README.md)
- 🐛 提交 [Issue](https://github.com/xinyigan828-rgb/KUI/issues)
- 💬 发起 [Discussion](https://github.com/xinyigan828-rgb/KUI/discussions)
