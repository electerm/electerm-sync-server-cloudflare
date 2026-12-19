<h1 align="center" style="padding-top: 60px;padding-bottom: 40px;">
    <a href="https://electerm.org">
        <img src="https://github.com/electerm/electerm-resource/raw/master/static/images/electerm.png", alt="" />
    </a>
</h1>

[English](./README.md) | [中文](./README_CN.md)

# Electerm 同步服务器 - Cloudflare Workers + D1


这是一个基于 Cloudflare Workers 的 Electerm 同步服务器实现，使用 D1 作为数据库后端。它为 Node.js 实现提供了一个轻量、可扩展的无服务器替代方案。

## 功能

- **Serverless 架构**：运行在 Cloudflare 的全球边缘网络
- **D1 数据库**：兼容 SQLite 的数据库，分布在 Cloudflare 网络中
- **JWT 身份验证**：使用 JSON Web Tokens 进行安全身份验证
- **简单的 API**：与 electerm 的同步协议兼容

## 先决条件

- [Node.js](https://nodejs.org/)（v20 或更高）
- 拥有启用 Workers 和 D1 的 Cloudflare 账户

## 安装与配置

### 1. 克隆仓库

```bash
git clone https://github.com/your-username/electerm-sync-cloudflare.git
cd electerm-sync-cloudflare
npm install
npm i -g wrangler
```

### 2. 创建 D1 数据库

```bash
wrangler d1 create electerm_sync_db
```

记录输出中的数据库 ID，并在 `wrangler.toml` 中更新该 ID。

### 3. 应用数据库 Schema

```bash
wrangler d1 execute electerm_sync_db --file=./bin/schema.sql
wrangler d1 execute electerm_sync_db --file=./bin/schema.sql --remote
```

### 4. 配置环境变量

编辑 `wrangler.toml` 文件并更新以下项：

- `YOUR_D1_DATABASE_ID`：用创建 D1 时得到的数据库 ID 替换它

另外在 Cloudflare Worker 设置中配置 `JWT_SECRET` 与 `JWT_USERS`。

### 5. 部署 Worker

```bash
npm run deploy
```

> 在 Cloudflare Worker 设置中还需要配置 `JWT_SECRET` 和 `JWT_USERS`（例如：user1,user2...）

## API 端点

该服务提供以下 API：

- `GET /test`: 基本健康检查
- `GET /api/sync`: 获取用户数据（需要 JWT 验证）
- `PUT /api/sync`: 更新用户数据（需要 JWT 验证）
- `POST /api/sync`: 测试鉴权（需要 JWT 验证）

## 身份验证

本服务使用 JWT（JSON Web Tokens）进行鉴权。所有 `/api/sync` 端点都需要在 Authorization 头中带上合法的 JWT：

```
Authorization: Bearer YOUR_JWT_TOKEN
```

JWT Token 应包含一个 `id` 声明，其值应匹配 `JWT_USERS` 环境变量中允许的用户 ID。

## 本地开发

```bash
npm run dev
```

## 本地测试

```bash
npm run test
```

## 与 Electerm 一起使用

在 Electerm 中配置同步功能：

1. 进入 Settings > Sync -> Custom
2. 输入以下设置：
   - Sync server: 你的 Cloudflare Worker URL（例如：`https://your-subdomain.workers.dev/api/async`）
   - JWT secret: 与 Cloudflare Worker 中配置的 `JWT_SECRET` 相同
   - User ID: `JWT_USERS` 中配置的其中一个用户名

## 其他语言的同步服务器实现

[https://github.com/electerm/electerm/wiki/Custom-sync-server](https://github.com/electerm/electerm/wiki/Custom-sync-server)

## 关于 electerm

electerm 是一款开源终端，支持 SSH、SFTP、Telnet、串口、RDP、VNC、Spice 和 FTP (Linux, Mac, Windows, Android, HarmonyOS, iOS)。

<p>
  <a href="https://electerm.org/zh-cn/#windows"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/windows.svg" width="104" alt="下载 Windows 版"></a>
  <a href="https://electerm.org/zh-cn/#mac"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/mac.svg" width="104" alt="下载 macOS 版"></a>
  <a href="https://electerm.org/zh-cn/#linux"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/linux.svg" width="104" alt="下载 Linux 版"></a>
  <a href="https://electerm.org/zh-cn/#android"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/android.svg" width="104" alt="下载 Android 版"></a>
  <a href="https://electerm.org/zh-cn/#harmony"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/harmony.svg" width="104" alt="下载 HarmonyOS 版"></a>
  <a href="https://electerm.org/zh-cn/#ios"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/ios.svg" width="104" alt="下载 iOS 版"></a>
</p>

<p>
  <a href="https://electerm.org/zh-cn/#windows-win7">Windows&nbsp;7</a>&nbsp;·&nbsp;<a href="https://electerm.org/zh-cn/#mac">macOS&nbsp;10.15+</a>
  &emsp;
  <a href="https://electerm.org/zh-cn/#linux-x86_64_legacy">Ubuntu&nbsp;18.04</a>&nbsp;·&nbsp;<a href="https://electerm.org/zh-cn/#linux-x86_64_legacy">UOS</a>&nbsp;·&nbsp;<a href="https://electerm.org/zh-cn/#linux-x86_64_legacy">麒&#8288;麟</a>
  &emsp;
  <a href="https://electerm.org/zh-cn/#linux-loong64">龙&#8288;芯</a>&nbsp;·&nbsp;<a href="https://electerm.org/zh-cn/#linux-riscv64">RISC&#8209;V</a>&nbsp;·&nbsp;<a href="https://electerm.org/zh-cn/#linux-ppc64le">PowerPC</a>
</p>

<p>
  <a href="https://electerm.org">主页</a> ·
  <a href="https://docs.electerm.org">文档</a> ·
  <a href="https://theme.electerm.org">主题</a> ·
  <a href="https://github.com/electerm/electerm-web-docker">Docker</a> ·
  <a href="https://demo.electerm.org">在线演示</a> ·
  <a href="https://www.microsoft.com/store/apps/9NCN7272GTFF">微软商店</a> ·
  <a href="https://apps.apple.com/us/app/electerm/id6792971552">App&nbsp;Store</a> ·
  <a href="https://play.google.com/store/apps/details?id=org.electerm.electerm">Google&nbsp;Play</a> ·
  <a href="https://appgallery.huawei.com/app/detail?id=org.electerm.electerm">华&#8288;为&#8288;应&#8288;用&#8288;市&#8288;场</a> ·
  <a href="https://snapcraft.io/electerm">Snap&nbsp;商店</a>
  <br>
  <a href="https://repos.electerm.org/deb">deb&nbsp;仓库</a> ·
  <a href="https://repos.electerm.org/rpm">rpm&nbsp;仓库</a> ·
  <a href="https://github.com/electerm/electerm-android">Android</a> ·
  <a href="https://github.com/electerm/electerm-harmony">鸿蒙</a>
</p>

<div>🌐 <strong><a href="https://cloud.electerm.org">electerm 在线版</a></strong> — 公共免费在线 electerm 应用</div>
<div>🤖 <strong><a href="https://ai.electerm.org">electerm AI</a></strong> — 免费为 electerm 用户提供 AI</div>
<div>💻 <strong><a href="https://github.com/electerm/electerm-web">electerm-web</a></strong> — 运行于浏览器(支持移动设备)的 web app 版本</div>

## 许可证

MIT
