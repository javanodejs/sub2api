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

`VITE_API_BASE_URL` 会在前端构建阶段写入静态资源。API 域名变化后必须重新构建前端镜像。**拆分部署下必须用绝对地址**(如 `https://api.example.com/api/v1`);若用默认相对值 `/api/v1`,SPA 会去前端 nginx 找 `/api`,而前端 nginx 不反代 `/api`,接口调用会全部返回 `index.html`。

### 可选构建参数

`deploy/Dockerfile.frontend` 暴露以下 ARG,按需覆盖:

| ARG | 默认值 | 用途 |
| --- | --- | --- |
| `VITE_API_BASE_URL` | `/api/v1` | 前端调用的 API 地址,拆分部署必须改成绝对地址 |
| `NPM_REGISTRY` | `https://registry.npmmirror.com` | corepack 下载 pnpm 与 `pnpm install` 用的 registry(国内加速);用官方源设 `https://registry.npmjs.org` |
| `NODE_MAX_OLD_SPACE` | `4096` | `vue-tsc -b` + `vite build` 的 V8 堆上限(MB)。`1536` 会 OOM,内存受限的机器可调 |
| `NODE_IMAGE` / `NGINX_IMAGE` | `node:24-alpine` / `nginx:1.27-alpine` | 基础镜像 |

`backend/Dockerfile` 已内置 `GOPROXY=https://goproxy.cn,direct` 与 `GOSUMDB=sum.golang.google.cn`,国内构建无需额外配置。首次 Go 编译约 10–20 分钟。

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

### 复用已有数据库(跳过 setup wizard)

上面的 `AUTO_SETUP=true` 假设是全新空库,会跑 setup wizard 初始化。若要让独立后端**复用已初始化的数据库**(例如和现有单体共用同一个 postgres,有现成管理员账号可登录验证),光设 `AUTO_SETUP=false` 不够——app 仍会因 `/app/data/.installed` 标记缺失而判定首次运行、进入 wizard 模式(只暴露 `/setup/*`,不服务 `/api/v1`)。

setup 完成标记是 `/app/data/.installed` 文件(`backend/internal/setup/setup.go` 的 `InstallLockFile`),运行时配置在 `/app/data/config.yaml`。复用已有库时,把现有部署的 data 目录**拷贝**一份给独立后端(不要直接共享读写,避免两个后端写冲突):

```bash
mkdir -p /opt/sub2api-api/data
cp -a /path/to/existing/data/. /opt/sub2api-api/data/   # 含 .installed + config.yaml + model_pricing.json
```

然后启动时挂这个目录,`AUTO_SETUP=false`,并把 `DATABASE_HOST`/`REDIS_HOST` 用 env 覆盖到本例的 `host.docker.internal`(走宿主已暴露的 5432/6379),无需把独立后端加入数据库所在的网络:

```bash
docker run -d \
  --name sub2api-api \
  --restart unless-stopped \
  --network sub2api-net \
  --add-host host.docker.internal:host-gateway \
  -p 127.0.0.1:8081:8080 \
  -v /opt/sub2api-api/data:/app/data \
  --env-file /root/sub2api-api.env \
  sub2api-api:local
```

`JWT_SECRET` 和 `TOTP_ENCRYPTION_KEY` 必须和现有部署一致(否则已签发的 JWT 失效、已开 2FA 的用户密文解不开)。建议用 `--env-file` 指向一个 `chmod 600` 的文件,不要写在 `docker run` 命令行里。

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

## IP+端口验证(无域名)

没有域名时,可用 `http://<服务器IP>:<端口>` 直接验证拆分方案。前端走绝对地址调 API,CORS 配成前端源,两端口都对公网暴露。

设服务器 IP 为 `175.178.54.14`,前端 `:5000`、API `:8081`(若 8080 被现有单体占用就换 8081)。

1. 前端按绝对 API 地址重建:

   ```bash
   docker build -f deploy/Dockerfile.frontend \
     --build-arg VITE_API_BASE_URL=http://175.178.54.14:8081/api/v1 \
     -t sub2api-frontend:local .
   ```

2. API 的 env-file 加 CORS(允许前端源),**不要设 `MCP_PUBLIC_URL`**(见下节):

   ```text
   CORS_ALLOWED_ORIGINS=http://175.178.54.14:5000
   CORS_ALLOW_CREDENTIALS=true
   SERVER_FRONTEND_URL=http://175.178.54.14:5000
   ```

3. 两个容器端口都绑 `0.0.0.0`(而非 `127.0.0.1`),外层不再需要反代:

   ```bash
   docker run -d --name sub2api-frontend --restart unless-stopped \
     --network sub2api-net -p 0.0.0.0:5000:80 sub2api-frontend:local
   ```

4. 浏览器开 `http://175.178.54.14:5000` 验证。云服务器需在安全组放行 5000、8081 入站。

跨域链路自测(模拟浏览器):

```bash
curl -i http://175.178.54.14:8081/api/v1/settings/public \
  -H "Origin: http://175.178.54.14:5000"
# 预期: 200 + Access-Control-Allow-Origin: http://175.178.54.14:5000
```

## 常见问题与注意事项

- **`CORS_ALLOWED_ORIGINS` 必须配**:拆分后前端和 API 不同源,不配的话浏览器跨域调接口被拒,日志会有 `CORS allowed_origins not configured; cross-origin requests will be rejected`。值填前端完整 origin(协议+域名+端口)。

- **`mcp.public_url` 必须 HTTPS(除非 localhost/loopback)**:`MCP_PUBLIC_URL` 设成 `http://<公网IP>...` 会导致后端启动崩溃(`mcp.public_url must use HTTPS`)。HTTP/IP 验证时留空(禁用 MCP)即可。注意 `SERVER_FRONTEND_URL` 和 `CORS_ALLOWED_ORIGINS` 没有这个 HTTPS 限制,HTTP 可用;但 `webauthn.rp_origins`(Passkey)同样要求 HTTPS。

- **HTTP 下的功能限制**:OAuth(Google/GitHub 等)回调地址用 HTTP 可能被提供商拒绝;Passkey/WebAuthn 要求 HTTPS,HTTP 下不可用。账号密码登录和普通 API 调用不受影响。生产环境应走 HTTPS。

- **端口冲突**:若服务器上已跑单体 sub2api(占 8080),独立后端要换端口(如 8081),前端同理(如 5000,避开单体或其它服务)。

- **`/app/data/.installed` 缺失会进 wizard**:复用已有库时必须提供此标记(见上节"复用已有数据库")。全新空库则用 `AUTO_SETUP=true` 走 wizard。

- **前端 nginx 不反代 `/api`**:`deploy/nginx-frontend.conf` 只服务静态文件,`/api` 落到 `try_files /index.html` 兜底。这是设计如此——拆分方案靠 `VITE_API_BASE_URL` 绝对地址让浏览器直连 API 域名,不经前端 nginx。不要在前端 nginx 加 `/api` 反代作为"修复",应改前端构建参数。

- **前端构建 OOM**:`vue-tsc -b` + `vite build` 内存开销大,`NODE_OPTIONS=--max-old-space-size=1536` 会 OOM。Dockerfile 已默认 4096,内存紧张的机器用 `--build-arg NODE_MAX_OLD_SPACE=` 调整。

- **云安全组**:容器端口绑 `0.0.0.0` 后,云厂商安全组(腾讯云/阿里云等)仍可能拦入站。浏览器打不开先去控制台放行对应端口。

