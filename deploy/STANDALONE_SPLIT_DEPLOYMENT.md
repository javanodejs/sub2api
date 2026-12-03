# 独立启动的前后端拆分部署

本方案把前端静态站点和 Go API 运行在两个独立容器中，不使用 Docker Compose：

```text
console.example.com -> Caddy/Nginx -> 127.0.0.1:3000 -> frontend:80
api.example.com     -> Caddy/Nginx -> 127.0.0.1:8080 -> api:8080
```

API 镜像使用现有 `backend/Dockerfile` 构建。该 Dockerfile 不使用 `-tags embed`，所以 API 容器不会提供前端页面。前端镜像使用 `deploy/Dockerfile.frontend`，由 Nginx 提供 `frontend/dist`。

## 构建镜像

从仓库根目录执行：

```bash
docker build \
  -f backend/Dockerfile \
  -t sub2api-api:local \
  backend

docker build \
  -f deploy/Dockerfile.frontend \
  --build-arg VITE_API_BASE_URL=https://api.example.com/api/v1 \
  -t sub2api-frontend:local \
  .
```

`VITE_API_BASE_URL` 会在前端构建阶段写入静态资源。API 域名变化后必须重新构建前端镜像。

## 创建网络和启动容器

```bash
docker network create sub2api-net
mkdir -p /opt/sub2api/data
```

下面示例假设 PostgreSQL 和 Redis 运行在宿主机。也可以把它们作为独立容器加入 `sub2api-net`，然后把 `DATABASE_HOST` 和 `REDIS_HOST` 改成对应容器名。

```bash
docker run -d \
  --name sub2api-api \
  --restart unless-stopped \
  --network sub2api-net \
  --add-host host.docker.internal:host-gateway \
  -p 127.0.0.1:8080:8080 \
  -v /opt/sub2api/data:/app/data \
  -e AUTO_SETUP=true \
  -e SERVER_HOST=0.0.0.0 \
  -e SERVER_PORT=8080 \
  -e SERVER_MODE=release \
  -e RUN_MODE=standard \
  -e SERVER_FRONTEND_URL=https://console.example.com \
  -e CORS_ALLOWED_ORIGINS=https://console.example.com \
  -e CORS_ALLOW_CREDENTIALS=true \
  -e MCP_PUBLIC_URL=https://api.example.com/api/v1/mcp \
  -e DATABASE_HOST=host.docker.internal \
  -e DATABASE_PORT=5432 \
  -e DATABASE_USER=sub2api \
  -e DATABASE_PASSWORD='change-me' \
  -e DATABASE_DBNAME=sub2api \
  -e DATABASE_SSLMODE=disable \
  -e REDIS_HOST=host.docker.internal \
  -e REDIS_PORT=6379 \
  -e REDIS_PASSWORD='' \
  -e JWT_SECRET='replace-with-a-fixed-secret' \
  -e TOTP_ENCRYPTION_KEY='replace-with-a-fixed-key' \
  sub2api-api:local

docker run -d \
  --name sub2api-frontend \
  --restart unless-stopped \
  --network sub2api-net \
  -p 127.0.0.1:3000:80 \
  sub2api-frontend:local
```

生产环境必须替换示例密码和密钥，不要把真实凭据提交到仓库或命令历史中。

## 反向代理

Caddy 示例：

```caddyfile
console.example.com {
    reverse_proxy 127.0.0.1:3000
}

api.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

如果 API 域名不应提供页面，API 站点应只代理 `/api/*`、`/v1/*`、`/v3/*`、`/backend-api/*`、`/.well-known/*` 和 `/health`，其他路径返回 404。

## 配置说明

后端环境变量与 YAML 的对应关系：

| YAML | 环境变量 |
| --- | --- |
| `server.frontend_url` | `SERVER_FRONTEND_URL` |
| `cors.allowed_origins` | `CORS_ALLOWED_ORIGINS` |
| `cors.allow_credentials` | `CORS_ALLOW_CREDENTIALS` |
| `mcp.public_url` | `MCP_PUBLIC_URL` |

前端实际 API 地址是构建参数：

```text
VITE_API_BASE_URL=https://api.example.com/api/v1
```

管理后台的 `api_base_url` 用于 OAuth 回调建议、客户端配置和“使用密钥”页面，应填写域名根地址：

```text
https://api.example.com
```

如果数据库中保存过旧的 `frontend_url` 或 `api_base_url`，管理后台设置可能优先于环境变量，修改域名后需要同步更新。

## 验证和维护

```bash
curl -I https://console.example.com
curl -i https://api.example.com/health
curl -i https://api.example.com/
docker logs -f sub2api-api
docker logs -f sub2api-frontend
```

预期结果：前端域名返回 HTML，API 域名的 `/health` 返回健康结果，API 域名根路径不返回前端页面。

停止和删除容器：

```bash
docker rm -f sub2api-api sub2api-frontend
```
