<h1 align="center" style="padding-top: 60px;padding-bottom: 40px;">
    <a href="https://electerm.org">
        <img src="https://github.com/electerm/electerm-resource/raw/master/static/images/electerm.png", alt="" />
    </a>
</h1>

[English](./README.md) | [中文](./README_CN.md)

# Electerm Sync Server - Cloudflare Workers + D1


A Cloudflare Workers implementation of the electerm sync server using D1 as the database backend. This provides a lightweight, scalable, and serverless alternative to the Node.js implementation.

## Features

- **Serverless Architecture**: Runs on Cloudflare's global edge network
- **D1 Database**: SQLite-compatible database that's distributed across Cloudflare's network
- **JWT Authentication**: Secure authentication using JSON Web Tokens
- **Simple API**: Compatible with electerm's sync protocol

## Prerequisites

- [Node.js](https://nodejs.org/) (v20 or later)
- A Cloudflare account with Workers and D1 enabled

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/electerm-sync-cloudflare.git
cd electerm-sync-cloudflare
npm install
npm i -g wrangler
```

### 2. Create a D1 Database

```bash
wrangler d1 create electerm_sync_db
```

Take note of the database ID that appears in the output. You'll need to update this in your `wrangler.toml` file.

### 3. Apply the Database Schema

```bash
wrangler d1 execute electerm_sync_db --file=./bin/schema.sql
wrangler d1 execute electerm_sync_db --file=./bin/schema.sql --remote
```

### 4. Configure Environment Variables

Edit the `wrangler.toml` file and update the following:

- `YOUR_D1_DATABASE_ID`: Replace with the database ID you received when creating the D1 database

### 5. Deploy the Worker

```bash
npm run deploy
```

**Then need in cloudflare worker setting to set JWT_SECRET and JWT_USERS (user1,user2...)**

## API Endpoints

The server provides the following API endpoints:

- `GET /test`: Basic health check endpoint
- `GET /api/sync`: Retrieve user data (requires JWT authentication)
- `PUT /api/sync`: Update user data (requires JWT authentication)
- `POST /api/sync`: Test authentication (requires JWT authentication)

## Authentication

This service uses JWT (JSON Web Tokens) for authentication. All `/api/sync` endpoints require a valid JWT token in the Authorization header:

```
Authorization: Bearer YOUR_JWT_TOKEN
```

The JWT token should contain an `id` claim that matches one of the allowed user IDs specified in the `JWT_USERS` environment variable.

## Local Development

To run the server locally for development:

```bash
npm run dev
```

# Local test

```bash
npm run test
```

## Usage with Electerm

In Electerm, configure the sync feature to use your deployed Cloudflare worker URL:

1. Go to Settings > Sync -> Custom
2. Enter the following settings:
   - Sync server: Your Cloudflare worker URL (e.g., `https://your-subdomain.workers.dev/api/async`)
   - JWT secret: the JWT_SECRET secret for authentication which configured in cloudflare worker setting
   - User ID: one of the JWT_USERS secret which configured in cloudflare worker setting

## Sync server in other languages

[https://github.com/electerm/electerm/wiki/Custom-sync-server](https://github.com/electerm/electerm/wiki/Custom-sync-server)

## About electerm

electerm is an open-source terminal that supports SSH, SFTP, Telnet, serial connections, RDP, VNC, Spice, and FTP (Linux, Mac, Windows, Android, HarmonyOS, iOS).

<p>
  <a href="https://electerm.org/#windows"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/windows.svg" width="104" alt="Download for Windows"></a>
  <a href="https://electerm.org/#mac"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/mac.svg" width="104" alt="Download for macOS"></a>
  <a href="https://electerm.org/#linux"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/linux.svg" width="104" alt="Download for Linux"></a>
  <a href="https://electerm.org/#android"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/android.svg" width="104" alt="Download for Android"></a>
  <a href="https://electerm.org/#harmony"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/harmony.svg" width="104" alt="Download for HarmonyOS"></a>
  <a href="https://electerm.org/#ios"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/ios.svg" width="104" alt="Download for iOS"></a>
</p>

<p>
  <a href="https://electerm.org/#windows-win7">Windows&nbsp;7</a>&nbsp;·&nbsp;<a href="https://electerm.org/#mac">macOS&nbsp;10.15+</a>
  &emsp;
  <a href="https://electerm.org/#linux-x86_64_legacy">Ubuntu&nbsp;18.04</a>&nbsp;·&nbsp;<a href="https://electerm.org/#linux-x86_64_legacy">UOS</a>&nbsp;·&nbsp;<a href="https://electerm.org/#linux-x86_64_legacy">Kylin</a>
  &emsp;
  <a href="https://electerm.org/#linux-loong64">LoongArch</a>&nbsp;·&nbsp;<a href="https://electerm.org/#linux-riscv64">RISC&#8209;V</a>&nbsp;·&nbsp;<a href="https://electerm.org/#linux-ppc64le">PowerPC</a>
</p>

<p>
  <a href="https://electerm.org">Home</a> ·
  <a href="https://docs.electerm.org">Docs</a> ·
  <a href="https://theme.electerm.org">Theme</a> ·
  <a href="https://github.com/electerm/electerm-web-docker">Docker</a> ·
  <a href="https://demo.electerm.org">Demo</a> ·
  <a href="https://www.microsoft.com/store/apps/9NCN7272GTFF">Microsoft&nbsp;Store</a> ·
  <a href="https://apps.apple.com/us/app/electerm/id6792971552">App&nbsp;Store</a> ·
  <a href="https://play.google.com/store/apps/details?id=org.electerm.electerm">Google&nbsp;Play</a> ·
  <a href="https://appgallery.huawei.com/app/detail?id=org.electerm.electerm">AppGallery</a> ·
  <a href="https://snapcraft.io/electerm">Snap&nbsp;Store</a>
  <br>
  <a href="https://repos.electerm.org/deb">deb&nbsp;repo</a> ·
  <a href="https://repos.electerm.org/rpm">rpm&nbsp;repo</a> ·
  <a href="https://github.com/electerm/electerm-android">Android</a> ·
  <a href="https://github.com/electerm/electerm-harmony">HarmonyOS</a>
</p>

<div>🌐 <strong><a href="https://cloud.electerm.org">electerm online</a></strong> — Public free online electerm app</div>
<div>🤖 <strong><a href="https://ai.electerm.org">electerm AI</a></strong> — Free AI for electerm users</div>
<div>💻 <strong><a href="https://github.com/electerm/electerm-web">electerm-web</a></strong> — Web app version running in browser (including mobile device)</div>

## License

MIT