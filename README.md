# Katabump-Renewal

基于 GitHub Actions + SeleniumBase 的 Katabump 自动续期脚本，支持多账号、多服务器、可选代理与 Telegram 通知。

## 1. 仓库结构

- `main.py`：登录、续期主逻辑
- `proxy_handler.py`：解析 `PROXY_URL` 并生成 sing-box `config.json`
- `.github/workflows/renew.yml`：定时/手动运行的工作流
- `login.json.template`：账号 JSON 示例

---

## 2. 环境变量

### 2.1 必填：账号配置（二选一）

#### 方式 A：`USERS_JSON`（推荐，多账号）

- 变量名：`USERS_JSON`
- 类型：JSON 字符串数组
- 支持字段：`username` 或 `email`，以及 `password`

示例：

```json
[{"username": "your_email@example.com", "password": "your_password"}, {"username": "another@example.com", "password": "pwd"}]
```

#### 方式 B：单账号

- `KATABUMP_EMAIL`
- `KATABUMP_PASSWORD`

> 脚本会优先读取 `USERS_JSON`；若未配置，再回退到 `KATABUMP_EMAIL` / `KATABUMP_PASSWORD`。

### 2.2 可选 Secrets

- `PROXY_URL`：代理节点分享链接；配置后工作流会启动 sing-box，并通过 `http://127.0.0.1:8080` 出站。支持格式：
  - `socks5://user:pass@host:port`
  - `http://user:pass@host:port` / `https://...`
  - `vmess://base64EncodedJSON`
  - `vless://uuid@host:port?security=tls&type=ws&...#name`
  - `trojan://password@host:port?sni=xxx`
  - `hy2://password@host:port?sni=xxx`（或 `hysteria2://`）
  - `anytls://password@host:port?sni=xxx&fp=chrome`
  - `tuic://uuid:password@host:port?sni=xxx&alpn=h3`
- `TG_BOT_TOKEN`：Telegram Bot Token（通知可选）
- `TG_CHAT_ID`：Telegram Chat ID（通知可选）

### 2.3 可选 Variables（`Settings -> Secrets and variables -> Actions -> Variables`）

- `NODE_ATTEMPTS`：每个账号登录失败时的最大尝试次数，默认 `3`（也兼容放在 Secrets 里）
- `UPLOAD_ARTIFACTS`：设为 `true` 时，运行失败会上传截图和 `singbox.log`（保留 3 天）。**仓库公开时任何人都能下载 artifact，排错完请删除该变量。**

### 2.4 工作流内部变量（无需手动配置）

- `IS_PROXY`
- `PROXY_SERVER`

---

## 3. GitHub 部署教程

### 步骤 1：Fork 并启用 Actions

1. Fork 本仓库到你的 GitHub 账号。
2. 进入你自己的仓库页面，确认 `Actions` 功能已启用。

### 步骤 2：配置 Secrets

1. 打开：`Settings -> Secrets and variables -> Actions`
2. 点击 `New repository secret`，逐个添加：
   - 必填（二选一）：`USERS_JSON`，或 `KATABUMP_EMAIL` + `KATABUMP_PASSWORD`
   - 可选：`PROXY_URL`、`TG_BOT_TOKEN`、`TG_CHAT_ID`

### 步骤 3：手动首次运行

1. 打开 `Actions` 页。
2. 选择工作流：`Katabump Auto Renew`。
3. 点击 `Run workflow` 执行一次，检查日志是否正常。

### 步骤 4：定时运行

- 当前默认定时：每天 UTC `00:00`（北京时间 `08:00`）。
- 如需调整，编辑 `.github/workflows/renew.yml` 中的 `cron` 表达式。
- 注意：公开仓库 60 天无提交时，GitHub 会自动停用定时工作流，需要到 Actions 页手动重新启用。

### 步骤 5：查看结果与排错

- 工作流单次最长运行 25 分钟（`timeout-minutes`）。
- 登录成功但任一服务器续期未确认成功时，工作流会标记为失败，并通过 Telegram 通知每台服务器的结果。
- 需要截图排错时，临时设置 Variable `UPLOAD_ARTIFACTS=true`，失败后在运行页下载 `renew-artifacts`。

---

## 4. 本地部署与运行

### 4.1 环境准备

- Python 3.12（建议）
- Chrome 浏览器
- Linux 下建议可用 Xvfb（无头环境）

### 4.2 安装依赖

```bash
pip install seleniumbase requests
seleniumbase install chromedriver
```

### 4.3 设置环境变量并运行

#### 多账号示例

```bash
export USERS_JSON='[{"username":"user@example.com","password":"your_password"}]'
python3 main.py
```

#### 单账号示例

```bash
export KATABUMP_EMAIL='user@example.com'
export KATABUMP_PASSWORD='your_password'
python3 main.py
```

#### 启用代理（可选）

```bash
export PROXY_URL='你的代理链接'
python3 proxy_handler.py   # 生成 config.json，再用 sing-box 运行
```

---

## 5. 常见问题

### Q1：日志提示“未配置 USERS_JSON 或 KATABUMP_EMAIL/KATABUMP_PASSWORD”

- 原因：账号变量未配置，或 JSON 格式错误。
- 处理：检查 `USERS_JSON` 是否为合法 JSON 数组，且每项包含账号和密码。

### Q2：代理启动失败或连通性失败

- 检查 `PROXY_URL` 是否有效。
- 失败时日志会输出 `singbox.log`（IP 已打码）；也可以临时开启 `UPLOAD_ARTIFACTS` 下载完整日志。

### Q3：没有收到 Telegram 通知

- 检查 `TG_BOT_TOKEN` 与 `TG_CHAT_ID` 是否正确。
- 未配置这两个变量时，脚本会跳过通知，但不影响续期。

---

## 6. 安全建议

- 所有账号和令牌仅放在 GitHub Secrets，不要写入仓库文件。
- 公开仓库的 Actions 日志和 artifact 所有人可见：脚本已对邮箱和 IP 打码，artifact 默认不上传。
- 建议先用测试账号验证流程，再切换正式账号。
