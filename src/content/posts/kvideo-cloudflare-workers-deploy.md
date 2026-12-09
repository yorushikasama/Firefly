---
title: KVideo 部署手册：Cloudflare Workers + LunaTV-config
published: 2026-12-09
description: KVideo 4.9.20 在 Cloudflare Workers 上的完整部署手册：为何必须本地构建禁用 Git 自动集成、OpenNext 构建与 R2 缓存桶、环境变量与密钥配置、LunaTV-config 中转联动与自动订阅下发，附常见故障速查表与付费方案选型。
tags: [KVideo, Cloudflare, Workers, OpenNext, 部署]
category: 技术
image: ./images/kvideo-cloudflare-workers-deploy.avif
slug: kvideo-cloudflare-workers-deploy
author: 楪祈
licenseName: CC BY-NC 4.0
licenseUrl: https://creativecommons.org/licenses/by-nc/4.0/
---

> 适用版本：KVideo 4.9.20 / Next.js 16.2.12 / @opennextjs/cloudflare 1.20.20（核对日期：2026-12-09）

## 部署前必读

### 1. 仅限本地构建，禁用 Git 自动集成

Cloudflare 的 Workers Builds 支持绑定 GitHub 仓库并在 `push` 时自动构建，但本项目**必须禁用该功能**，仅在本地构建并上传：

1. **账号与合规风险**：影视聚合类项目属于 DMCA 投诉高发区，公开仓库叠加第三方 CI 授权会放大账号关联与封禁风险，一旦触发风控申诉周期极长。
2. **上游明确限制**：项目 README 已要求仅从本地工作副本构建部署。
3. **配置隔离**：云端构建的日志与部署记录容易暴露环境变量配置，本地构建无此隐患。
4. **耗时无差异**：本地执行 `npm run cf:deploy` 即可完成打包与上传，省去云端排队和重复装依赖的时间，报错信息也更直观。

**推荐做法**：代码保存在本地或**私有**仓库，构建与上传全部在本地终端完成。如确需自动化，建议基于私有仓库使用 GitHub Actions（不涉及第三方 OAuth 授权），切勿对公开仓库开启自动部署。

### 2. 部署目标为 Workers（不再支持 Pages）

早期文档中的 `npm run pages:build` + Cloudflare Pages 方案已失效，原因如下：

| 变更点 | 说明 |
| --- | --- |
| 适配器不兼容 | `@cloudflare/next-on-pages@1.13.16` 最高仅支持 Next.js 15.5.2 且已在 npm 标记为 deprecated，无法用于本项目的 Next.js 16.2.12 |
| Windows 环境报错 | `next-on-pages` 内部硬编码调用 `bash`，在 PowerShell 下会触发 `C:\Windows\System32\bash.exe`（WSL 启动器），未安装发行版时直接报错 |
| 官方路线迁移 | Cloudflare 官方已将 Next.js 托管方案全面转向 Workers + OpenNext |

新旧方案对照：

| 对比项 | 旧方案（Pages） | 当前方案（Workers） |
| --- | --- | --- |
| 适配器 | `@cloudflare/next-on-pages` | `@opennextjs/cloudflare` |
| 构建命令与产物 | `npm run pages:build` → `.vercel/output/static` | `npm run cf:build` → `.open-next/worker.js` + `.open-next/assets` |
| 部署命令 | `wrangler pages deploy .vercel/output/static` | `npm run cf:deploy`（底层调用 `wrangler deploy`） |
| 配置文件 | `wrangler.toml` | `wrangler.jsonc` |
| API 路由运行时 | 需声明 `export const runtime = 'edge'` | 无需声明，默认 Node 兼容模式（`nodejs_compat`） |
| 本地预览 | `wrangler pages dev` | `npm run cf:preview` |

> `package.json` 中虽保留了 `pages:build` 脚本名，但实际已指向 `cf:build`（OpenNext），构建后不会再生成 `.vercel/output` 目录。

## 一、部署 LunaTV-config（API 中转与源配置）

[hafrey1/LunaTV-config](https://github.com/hafrey1/LunaTV-config) 提供每日自动检测的资源站配置及 `CORSAPI/_worker.js` 代理脚本。建议将其独立部署为一个 Cloudflare Worker，与主站解耦。

### 1. 创建与部署

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)，进入 **Workers & Pages → Create application → Workers → Start with Hello World!**。

2. 填写项目名称（如 `lunatv-config`），点击 **Deploy**，随后点击 **Edit code**。

![Worker 概览页，右上角进入编辑代码](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/kvideo-cloudflare-workers-deploy/001.webp)

3. 将仓库中 `CORSAPI/_worker.js` 的全部代码粘贴覆盖至在线编辑器，再次点击 **Deploy**。

![在线编辑器中粘贴 _worker.js 并部署](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/kvideo-cloudflare-workers-deploy/002.webp)

4. **绑定自定义域名**：进入该 Worker 的 **Settings → Domains & Routes → Add → Custom domain**，绑定自有子域名（如 `api.yourdomain.com`）。默认的 `*.workers.dev` 在部分网络环境下无法直连。

5. **启用 KV 缓存（可选）**：在 **Storage & Databases → Workers KV** 创建命名空间，随后在 Worker 的 **Settings → Bindings** 中绑定该 KV，**变量名必须设为 `CONFIG_KV`**（名称不符会导致缓存静默失效）。

![Workers KV 创建命名空间](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/kvideo-cloudflare-workers-deploy/003.webp)

![绑定 CONFIG_KV 变量名](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/kvideo-cloudflare-workers-deploy/004.webp)

### 2. 接口验证

以自定义域名 `https://api.yourdomain.com` 为例：

| 用途 | 请求地址 |
| --- | --- |
| 单条 API 代理 | `https://api.yourdomain.com/?url=https://example.com/api.php/provide/vod/` |
| 获取带代理前缀的源列表 | `https://api.yourdomain.com/?format=1&source=jin18` |

* `source` 参数：`jin18`（精简无成人，约 31 个源）、`jingjian`（精简含成人，约 61 个源）、`full`（完整版，约 88 个源，具体数量随每日检测浮动）。
* `format` 参数：`0` 原始 JSON、`1` 带代理前缀 JSON、`2` 原始 Base58、`3` 带代理前缀 Base58。

> **注意**：KVideo 客户端直接通过 `response.json()` 解析订阅，不包含任何 Base58 解码逻辑。切勿使用 `format=2` 或 `format=3`，否则会出现「订阅加载成功但搜索无结果」的情况。

![API 中转代理服务的参数说明页](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/kvideo-cloudflare-workers-deploy/005.webp)

## 二、本地构建并部署 KVideo

### 1. 环境准备

* **Node.js ≥ 22.12**（`wrangler@4.171` 的最低运行要求；Next.js 16 要求 ≥ 20.9，建议直接使用 Node 22 LTS）
* Cloudflare 账号（免费版可用，额度限制见第四章第 3 节）

```powershell
cd D:\KVideo
node -v            # 确认版本 >= v22.12
npm install
```

### 2. 登录 Cloudflare CLI

```powershell
npx wrangler login
npx wrangler whoami
```

终端正常打印账号邮箱与 Account ID 即表示授权成功。

> **鉴权注意事项**：
>
> 1. `wrangler login` 生成的 OAuth 令牌有效期约 1 小时，过期后执行部署会报 `Failed to fetch auth token / Token refresh failed`，重新登录即可。
> 2. 若浏览器授权页面无响应，可改用 API Token：前往 **Dashboard → My Profile → API Tokens → Create Token**，选用 **Edit Cloudflare Workers** 模板（需包含 `Workers Scripts:Edit` 与 `Workers R2 Storage:Edit` 权限），随后在当前终端临时注入环境变量：
>
>    ```powershell
>    $env:CLOUDFLARE_API_TOKEN="你的token"
>    ```
>
>    切勿将 Token 写入代码仓库或提交至 Git。

![npx wrangler whoami 的输出结果](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/kvideo-cloudflare-workers-deploy/006.webp)

### 3. 创建 R2 缓存桶

`wrangler.jsonc` 中已绑定 `NEXT_INC_CACHE_R2_BUCKET`，部署前必须确保该存储桶存在，否则会报错中断：

```powershell
npx wrangler r2 bucket create kvideo-cache
```

若提示存储桶已存在则跳过。该桶用于承接 Next.js 的增量静态再生（ISR）与 `fetch` 缓存数据。

### 4. 执行构建

```powershell
npm run cf:build
```

该命令会调用 `scripts/cf-build.mjs`，依次完成以下操作：

1. 注入环境变量 `KVIDEO_CLOUDFLARE=1`，确保预渲染的静态页面正确标记 Workers 平台的合规限制。
2. 调用 `opennextjs-cloudflare build`（底层执行 `next build --webpack`）。
3. 运行 `scripts/transpile-client-assets.mjs`，将客户端 JS 产物语法降级至 Chrome 69 级别，以兼容 Android TV 及旧版 WebView。

构建产物位于 `.open-next/worker.js`（Worker 入口）和 `.open-next/assets`（静态资源）。

#### 常用命令速查

| 用途 | 命令 | 备注 |
| --- | --- | --- |
| 安装依赖 | `npm install` | 拉取代码或更新依赖后执行 |
| 仅构建 Worker | `npm run cf:build` | 输出至 `.open-next/`，不触发上传 |
| 构建并本地预览 | `npm run cf:preview` | 启动 `workerd` 本地运行时模拟验证 |
| 构建并部署（常用） | `npm run cf:deploy` | 依次执行 `cf:build` 与 `wrangler deploy` |
| 仅上传已有产物 | `$env:OPEN_NEXT_DEPLOY="true"; npx wrangler deploy` | 跳过编译，适用于仅修改了 `wrangler.jsonc` 中的 `vars` |
| 常规 Next 构建 | `npm run build` | 输出至 `.next/`，仅用于 Node/Docker 部署，不可用于 Workers |
| 更新绑定类型定义 | `npm run cf:typegen` | 修改 `wrangler.jsonc` 的 `bindings` 后运行 |
| 静态检查与单测 | `npm test` / `npx tsc --noEmit` | 发版前自检 |

#### 常见构建异常排查

| 现象 | 原因 | 解决方法 |
| --- | --- | --- |
| 报错含 `bash` 或 WSL 乱码 | 误装了旧版 `@cloudflare/next-on-pages` | 确认依赖已切换为 `@opennextjs/cloudflare` |
| `unknown option '--skip-check'` | 沿用了旧版 `pages` 部署参数 | 改用 `npm run cf:deploy` |
| Node 版本检查不通过 | 本地 Node < 22.12 | 升级至 Node 22 LTS |
| `EBUSY` / `EPERM` 文件占用 | `.next` 或 `.open-next` 正被开发服务器或资源管理器占用 | 关闭 `next dev` / `wrangler dev` 进程后重试 |
| `wrangler deploy` 自动修改了 `wrangler.jsonc` | `wrangler` 4.171 检测到 OpenNext 项目时会触发 autoconfig 并回写重复的 R2 绑定 | 统一使用 `npm run cf:deploy`（内置 `OPEN_NEXT_DEPLOY=true` 跳过委派）；若文件已被修改，执行 `git checkout wrangler.jsonc` 还原 |
| 上传前报错 `Worker returned a 500` | 受限网络下 OpenNext 的 R2 缓存预填充失败 | 同上，使用 `npm run cf:deploy` 跳过预填充（缓存会在运行时按需写入，不影响功能） |
| 修改 `NEXT_PUBLIC_*` 后线上未生效 | 该前缀变量在构建期直接内联进 JS 产物 | 修改 `.env.local` 后必须重新执行 `npm run cf:deploy` |
| 提示 R2 Bucket 不存在 | 未提前创建存储桶 | 执行 `npx wrangler r2 bucket create kvideo-cache` |
| 构建耗时 3–9 分钟且 CPU 满载 | 需完整执行 `next build` 及全量客户端转译 | 属正常现象，构建期间避免同时运行其他高负载任务 |
| 修改 `wrangler.jsonc` 的 `vars` 未生效 | 配置文件中的变量随版本发布生效 | 重新运行 `npm run cf:deploy`，或直接在 Cloudflare Dashboard 修改（即时生效） |

### 5. 部署上线

```powershell
npm run cf:deploy
```

部署成功时终端尾部会输出类似信息：

```text
Total Upload: ~10970 KiB / gzip: ~2450 KiB
Worker Startup Time: ~19 ms
Uploaded kvideo (26.91 sec)
Deployed kvideo triggers (0.95 sec)
  https://kvideo.<你的子域>.workers.dev
Current Version ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

首次部署若提示注册 `workers.dev` 子域名，按终端提示输入名称即可。

### 6. 环境变量与密钥配置

环境变量按加载时机分为三类：

| 类型 | 代表变量 | 生效时机 | 配置方式 |
| --- | --- | --- | --- |
| 构建期变量 | `NEXT_PUBLIC_*` | 编译打包时静态内联 | 写入 `.env.local`，修改后需重新构建部署 |
| 运行时变量 | `SUBSCRIPTION_SOURCES`、`SOURCE_FEED_URL` | 每次请求动态读取 | 写入 `wrangler.jsonc` 的 `vars`，或在 Dashboard 修改（即时生效） |
| 加密密钥 | `AUTH_SECRET`、`ADMIN_PASSWORD`、`UPSTASH_*` | 每次请求动态读取 | 通过 `npx wrangler secret put <NAME>` 写入 |

#### 6.1 构建期变量（`.env.local`）

```ini
NEXT_PUBLIC_SITE_NAME=我的影院
NEXT_PUBLIC_SITE_TITLE=我的影院 - 视频聚合平台
# 订阅源默认通过服务端 SUBSCRIPTION_SOURCES 下发，一般无需在此硬编码
# NEXT_PUBLIC_SUBSCRIPTION_SOURCES=[{"name":"默认订阅","url":"/api/sources"}]
```

#### 6.2 运行时变量（`wrangler.jsonc` 已预置）

| 变量名 | 说明 | 示例值 |
| --- | --- | --- |
| `KVIDEO_CLOUDFLARE` | 启用托管合规模式（禁用 `/api/proxy` 与 IPTV 中继） | `"1"`（必须保留） |
| `SUBSCRIPTION_SOURCES` | 服务端全局下发的默认订阅列表 | `[{"name":"默认订阅","url":"/api/sources"}]` |
| `SOURCE_FEED_URL` | `/api/sources` 拉取的上游数据源地址（支持 TVBox / CatVod 格式） | `https://你的上游地址/?format=0&source=full` |
| `MANAGED_AUTH_ENABLED` | 是否开启多用户托管登录功能（按需配置） | `"false"`（在 Dashboard 或 `vars` 中设为 `"true"` 开启） |

`SUBSCRIPTION_SOURCES` 使用相对路径 `/api/sources`，具备天然同源优势，不会触发浏览器跨域限制，更换域名也无需修改。

> 上表为**示例值**，不代表你必须照抄。`wrangler.jsonc` 里已经预置了一套可直接运行的配置，通常只需要把 `SOURCE_FEED_URL` 换成你自己的上游；`KVIDEO_CLOUDFLARE` 必须保留，其余按需增减。

#### 6.3 敏感密钥（按需设置）

```powershell
npx wrangler secret put UPSTASH_REDIS_REST_URL
npx wrangler secret put UPSTASH_REDIS_REST_TOKEN
npx wrangler secret put AUTH_SECRET
npx wrangler secret put ADMIN_PASSWORD
```

| 密钥名称 | 缺失时的影响 | 备注 |
| --- | --- | --- |
| `UPSTASH_REDIS_REST_URL` / `_TOKEN` | 个人设置同步、观看历史与收藏功能不可用，基础观影不受影响 | [Upstash](https://upstash.com) 免费套餐即可满足个人使用 |
| `AUTH_SECRET` | 无法启用多用户托管账户模式 | 用于会话 Cookie 的 HMAC 签名，建议为 ≥32 位随机字符串 |
| `ADMIN_PASSWORD` | 无管理员登录密码 | 系统初始化的管理员密码 |

* 启用托管账户模式需同时满足：`MANAGED_AUTH_ENABLED="true"`、`AUTH_SECRET` 已配置且 Redis 连通正常。
* 变更 `AUTH_SECRET` 会导致所有已登录用户的会话立即失效，日常更新请勿随意重置。
* 可通过 `npx wrangler secret list` 查看已设置的密钥名称列表（出于安全策略，不显示明文值）。

![Dashboard 中配置好的变量与加密密钥](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/kvideo-cloudflare-workers-deploy/007.webp)

### 7. 绑定自定义域名

前往 **Worker → Settings → Domains & Routes → Add → Custom domain**，输入当前 Cloudflare 账号下托管的域名（如 `kvideo.yourdomain.com`）。系统会自动添加 DNS 解析并签发 SSL 证书（通常在 1 分钟内完成）。由于 `*.workers.dev` 在国内部分地区访问受限，生产环境建议务必绑定自定义域名。

### 8. 部署验收

执行以下命令检查核心接口状态（注意 `curl` 中换行符使用 `\n` 以兼容各类终端）：

```powershell
curl.exe -s -o NUL -w "%{http_code}\n" https://kvideo.yourdomain.com/
curl.exe -s https://kvideo.yourdomain.com/api/config
curl.exe -s https://kvideo.yourdomain.com/api/sources
curl.exe -s -i "https://kvideo.yourdomain.com/api/proxy?url=https%3A%2F%2Fexample.com%2Fa.mp4" | Select-String "HTTP/|External media proxy"
```

| 验证目标 | 预期结果 |
| --- | --- |
| 首页 `/` | HTTP 状态码 `200`，页面正常渲染 |
| `/api/config` | 返回 JSON，包含 `subscriptionSources` 字段 |
| `/api/sources` | HTTP 状态码 `200`，`total` 与上游配置里的源数量一致（随上游每日检测浮动，不同上游数量不同） |
| `/api/proxy` | HTTP 状态码 **`403`** 并附带合规拦截提示（验证 `KVIDEO_CLOUDFLARE=1` 生效） |
| 静态资源 | 响应头包含 `cache-control: public, max-age=31536000, immutable` |

如需排查运行时异常，可另开终端执行 `npx wrangler tail` 实时查看请求日志与报错堆栈。

### 9. 版本更新与回滚

```powershell
npm run cf:deploy              # 重新构建并发布新版本
npx wrangler deployments list  # 查看历史部署版本
npx wrangler rollback          # 快速回滚至上一个可用版本
npx wrangler delete kvideo     # 删除当前 Worker 实例
```

## 三、KVideo 与 LunaTV-config 联动配置

### 1. 联动原理

KVideo 在检测到 `KVIDEO_CLOUDFLARE=1` 时会自动进入合规模式，禁用内置的 `/api/proxy` 媒体代理与 `/api/iptv/stream` 直播流中继，仅保留浏览器直连播放。

将 `LunaTV-config` 部署为独立 Worker 后，可承担**资源站 CMS API 的中转代理**（负责搜索、详情与选集列表拉取），而实际的 `.m3u8` 视频流仍由用户浏览器直连源站播放，两者职责分离。

### 2. 数据格式差异

`LunaTV-config`（`format=1`）输出的是 TVBox / MoonTV 风格的字典对象：

```json
{"api_site":{"example.com":{"name":"🎬 某个资源站","api":"https://..."}}}
```

而 KVideo 客户端导入器（`lib/utils/source-import-utils.ts`）仅识别裸数组、`{ "sources": [...] }` 或 `{ "list": [...] }` 三种结构，且每条记录必须包含 `id`、`name`、`baseUrl`：

```json
[{"id":"example.com","name":"🎬 某个资源站","baseUrl":"https://...","group":"normal","enabled":true,"priority":1}]
```

直接将 TVBox 格式的链接填入 KVideo 订阅框会触发「无法连接到订阅链接或格式错误」。解决方式有两种：**通过内置 `/api/sources` 服务端自动转换下发**，或**本地转换后手动导入**。

### 3. 自动订阅机制（服务端转换）

原生 KVideo 仅支持通过构建期变量 `NEXT_PUBLIC_SUBSCRIPTION_SOURCES` 预置订阅，不仅每次调整都要重新编译，且要求上游直接提供 KVideo 格式。本项目新增了服务端转换与动态下发链路：

* **`GET /api/sources`（`app/api/sources/route.ts`）**：服务端请求上游 TVBox 配置（15 秒超时），自动转换为 KVideo 格式并按 `id` 和 `baseUrl` 去重，以同源接口输出，避免浏览器跨域拦截。
* **`SUBSCRIPTION_SOURCES`（`wrangler.jsonc` 变量）**：通过 `/api/config` 下发给前端，自动注入所有访客的订阅列表。

**数据流转链路**：

```text
上游配置（LunaTV-config / 自建 JSON / 其他 TVBox 源）
        ↓  /api/sources 服务端拉取并转换（内存 + 边缘缓存 30 分钟）
{ "sources": [...], "total": N }
        ↓  /api/config 下发 SUBSCRIPTION_SOURCES 至前端
前端合并进订阅列表并开启 autoRefresh
        ↓  页面加载后自动同步（单条订阅 5 分钟内不重复请求）
资源站按 id 合并至本地源列表，访客可直接搜索
```

> **触发机制说明**：该机制不依赖后台 Cron 定时任务。仅当有访客打开站点时前端才会触发拉取（5 分钟冷却），服务端也仅在收到 `/api/sources` 请求且缓存过期时才回源更新（30 分钟缓存）。无访客时段不会产生任何后台请求。

#### 配置步骤

**第 1 步：指定上游地址（`SOURCE_FEED_URL`）**

不改这个变量时，会使用仓库内置的默认上游，装好即可用。如需切换为自己部署的 `LunaTV-config` 或静态 JSON，在 Dashboard 的环境变量中修改 `SOURCE_FEED_URL` 即可（无需重新构建，受 30 分钟缓存策略控制）：

| 上游类型 | 示例地址 |
| --- | --- |
| LunaTV-config | `https://api.yourdomain.com/?format=1&source=full` |
| 自建静态 JSON | `https://your.site/sources.json`（兼容 TVBox `api_site`/`sites` 或 KVideo 数组格式） |
| 其他 TVBox 配置 | `https://你的上游地址/?format=0&source=full` |

**第 2 步：确认下发配置（`wrangler.jsonc`）**

```jsonc
"vars": {
  "KVIDEO_CLOUDFLARE": "1",
  "SOURCE_FEED_URL": "https://你的上游地址/?format=0&source=full",
  "SUBSCRIPTION_SOURCES": "[{\"name\":\"默认订阅\",\"url\":\"/api/sources\"}]"
}
```

> 注意：`SUBSCRIPTION_SOURCES` 的值必须是合法的 JSON 字符串，内部双引号需正确转义，否则解析失败会静默忽略。`url` 务必保留相对路径 `/api/sources`。

**第 3 步：验证效果**

部署完成后访问站点，打开 **设置 → 订阅管理**，即可看到「默认订阅」条目，等待约 1 秒初始同步后，更新时间与源列表会自动填充。

#### 常见调整方式

| 需求 | 修改位置 | 生效时机 |
| --- | --- | --- |
| 更换上游源地址 | `SOURCE_FEED_URL` | 无需重新部署，最多等待 30 分钟缓存过期 |
| 修改订阅显示名称 | `SUBSCRIPTION_SOURCES` 中的 `name` | 访客下次刷新页面时生效 |
| 追加多条订阅 | 在 `SUBSCRIPTION_SOURCES` 数组中添加对象 | 访客下次刷新页面时生效 |
| 关闭默认下发 | 将 `SUBSCRIPTION_SOURCES` 设为 `[]` 或删除 | 新访客立即生效；老访客本地缓存的订阅需手动删除 |

#### 使用限制与边界

1. **双重 30 分钟缓存**：`/api/sources` 同时启用了进程内存缓存（30 分钟）与边缘缓存（30 分钟）。即使修改 URL 参数（如 `/api/sources?v=2`）绕过边缘缓存，若命中同一个温热的 Worker 实例仍可能读取内存缓存。如需立即生效，执行重新部署或修改变量触发实例重启。
2. **全局订阅为强制合并**：每次加载页面都会重新注入 `SUBSCRIPTION_SOURCES` 中的条目，用户在前端删除后刷新仍会恢复。
3. **清空变量不会自动清除老用户数据**：当 `SUBSCRIPTION_SOURCES` 为空时，前端 `syncEnvSubscriptions` 逻辑会直接跳过，此前已写入用户浏览器 `localStorage` 的订阅需由用户手动删除或重置设置。
4. **仅做格式转换**：`/api/sources` 不对单个资源站做连通性探测，上游包含的失效源会原样保留在列表中。

#### 订阅异常排查

| 现象 | 排查方向 | 解决方法 |
| --- | --- | --- |
| 订阅管理中无默认订阅 | 检查 `/api/config` 返回的 `subscriptionSources` | 确认变量已配置、JSON 转义正确，且修改 `wrangler.jsonc` 后已重新部署 |
| 订阅存在但更新时间为 `1970/1/1` | 检查 `/api/sources` 返回状态码 | 若返回 `502`，说明上游拉取失败，使用 `curl` 测试 `SOURCE_FEED_URL` 的连通性 |
| 源列表已加载但搜索无结果 | 检查源站 `baseUrl` 可用性 | 资源站本身失效，或触发了 Cloudflare 免费版单次请求子请求上限（见第四章第 3 节） |
| 更换上游后源列表未变化 | 检查距离上次拉取是否满 30 分钟 | 等待缓存过期，或重新部署刷新 Worker 实例 |

### 4. 手动导入（静态配置）

若不需要自动同步，可通过以下两种方式手动添加：

* **批量导入**：将配置转换为 KVideo 数组格式后，进入 **设置 → 导入设置**，通过文件或粘贴 JSON 导入（同 `id` 源会自动覆盖）。
* **单条添加**：进入 **设置 → 添加源**，填写名称与苹果 CMS 接口地址（如 `https://example.com/api.php/provide/vod`）。

> **跨域提示**：手动添加的外部订阅链接由浏览器直接发起 `fetch`。若目标站未配置 CORS 允许跨域，客户端会尝试回退至 `/api/proxy`，而在 Workers 合规模式下该接口固定返回 `403`。因此第三方聚合源建议统一通过同源的 `/api/sources` 中转。

### 5. 播放链路说明

`LunaTV-config` 仅代理资源站的搜索与详情 API，不代理音视频流媒体文件。实际播放 `.m3u8` 时由浏览器直接请求切片服务器，因此应优先筛选支持直连且允许跨域（CORS）的源；若源站本身存在防盗链（校验 Referer）或网络阻断，属于源站限制，无法通过 KVideo 侧解决。

## 四、Cloudflare 平台优化建议

### 1. 免费网络与缓存特性

建议在对应域名的控制台中确认以下开关处于开启状态：

| 功能项 | 控制台路径 | 作用 |
| --- | --- | --- |
| Brotli | Speed → Optimization → Brotli | 提升文本与 JS/CSS 压缩率（较 gzip 提升约 15%–20%） |
| Early Hints | Speed → Optimization → Early Hints | 提前向浏览器推送关键资源预加载提示，缩短首屏耗时 |
| HTTP/3 (with QUIC) | Network → HTTP/3 | 改善弱网及跨境链路的连接建立速度 |
| 0-RTT Connection Resumption | Network → 0-RTT | 减少回访用户的 TLS 握手延迟 |
| Tiered Cache | Caching → Tiered Cache → Smart Tiered | 集中回源请求，提高边缘节点缓存命中率 |

> **不建议开启 Rocket Loader**：该功能会重写并延迟页面脚本执行时机，容易导致 React 单页应用出现点击无响应等交互异常。

### 2. 缓存规则（Cache Rules）注意事项

* **静态资源**：由 Worker 的 `ASSETS` 绑定托管，并遵循 `public/_headers` 中的规则（`/_next/static/*` 缓存一年 `immutable`），可直接命中 Cloudflare 边缘缓存（响应头包含 `cf-cache-status: HIT`）。
* **Worker 动态接口**：入站请求会先进入 Worker 路由执行。对于 Worker 直接构造并返回的 `/api/*` 响应，并不会经过常规的站点 CDN 缓存管道（响应头中不存在 `cf-cache-status`），因此在 Dashboard 中为 `/api/*` 配置 Cache Rules 或 Page Rules 均**不会生效**。
* **常规设置**：`Caching → Configuration` 下的 `Cache Level` 保持 `Standard`，`Browser Cache TTL` 保持默认的 4 小时即可。

### 3. 付费方案选型参考

| 增值项目 | 计费标准 | 适用场景与评估 |
| --- | --- | --- |
| **Workers Paid** | **$5 / 月** | **优先推荐**。免费版限制单次请求最多 50 个子请求、10ms CPU 时间及每日 10 万次总请求；若存在服务端并发聚合几十个源的逻辑极易触顶。升级后单次默认支持 **10,000 个子请求**与 **30s CPU 时间**（最高可调至 5 分钟），彻底消除聚合超时问题 |
| Cloudflare Images | 按用量计费 | 海报图是页面主要流量来源，按需开启可实现动态尺寸裁剪及 WebP/AVIF 自动转换 |
| Polish | Pro 套餐及以上包含 | 自动无损/有损压缩经 Cloudflare 代理的图片，仅对走自有域名的图片有效 |
| Argo Smart Routing | $5 / 月 + $0.10 / GB | 优化跨境回源路由，国内访问延迟通常可降低 10%–20%，性价比一般 |
| China Network | Enterprise 套餐 + ICP 备案 | 接入国内边缘节点，延迟可降至 30–60ms，成本极高，仅面向商业合规站点 |

### 4. 监控与日志观测

```powershell
# 验证静态资源边缘缓存命中情况
curl.exe -s -I https://kvideo.yourdomain.com/_next/static/chunks/xxxx.js | Select-String "cf-cache-status|cache-control"

# 实时追踪 Worker 请求状态码与异常堆栈
npx wrangler tail
```

日常运行状态建议直接查看 **Dashboard → Workers & Pages → kvideo → Metrics** 中的请求量、错误率及 CPU 耗时分位数。由于跨境本地网络存在较大链路抖动，单次 `curl` 测得的绝对耗时不具备准确参考意义。

## 附录 A：常见故障速查表

| 报错或现象 | 常见原因 | 解决方案 |
| --- | --- | --- |
| `unknown option '--skip-check'` | 使用了旧版 `next-on-pages` 部署参数 | 改用 `npm run cf:deploy` |
| 构建时报 WSL 乱码或 `bash` 错误 | 本地残留旧版 `@cloudflare/next-on-pages` | 卸载旧适配器，确保使用 `@opennextjs/cloudflare` |
| `You are not authenticated` | 未登录或 OAuth Token 已过期 | 重新执行 `npx wrangler login` 或配置 `CLOUDFLARE_API_TOKEN` |
| 部署提示 Bucket 不存在 | 未创建 R2 缓存桶 | 执行 `npx wrangler r2 bucket create kvideo-cache` |
| 上传前卡住并报错 `500` | 受限网络下 R2 缓存预填充失败 | 使用 `npm run cf:deploy`（已内置跳过预填充逻辑） |
| 部署成功但访问返回 `404` | 未生成 `.open-next/worker.js` 产物 | 先执行 `npm run cf:build` 再部署 |
| 页面返回 `500` 错误 | 运行时异常（常见为缺失必填密钥） | 运行 `npx wrangler tail` 查看具体报错堆栈 |
| `Worker exceeded CPU Limit` | 免费版 10ms CPU 时间耗尽 | 升级 Workers Paid 套餐，或精简上游订阅源数量 |
| 提示「无法连接到订阅链接或格式错误」 | 直接填入了 TVBox 格式的订阅地址 | 改用 `/api/sources` 转换接口，或手动转为 KVideo 数组格式导入 |
| 订阅更新时间显示 `1970/1/1` | 订阅自添加后从未成功拉取过数据 | 检查 `/api/sources` 是否返回 `502` 或上游地址是否失效 |
| 影视海报裂图 | 源站开启防盗链或直连网络阻断 | 属外部图床限制，更换可用源即可 |
| `EPERM` / 文件被占用 | Windows 下构建目录被占用 | 关闭正在运行的 `next dev` 或 `wrangler dev` 后重试 |

## 附录 B：基准测试参考

* **构建耗时**：`npm run cf:build` 完整编译与降级转译耗时约 2.5–9 分钟（取决于本地 CPU 性能）。
* **产物体积**：Worker 打包体积约 10.7 MiB（gzip 后约 2.4 MiB），冷启动时间约 19 ms。
* **核心接口**：`/api/sources`（200，正常输出去重后源列表）、`/api/proxy`（403，合规拦截生效）、静态资源（1 年强缓存）。
* **代码校验**：`npm test`（94 项单元测试通过）与 `npx tsc --noEmit` 均无报错。
