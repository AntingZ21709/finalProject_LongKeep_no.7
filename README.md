# Final Project - N8N Workflow Automation

這是一個使用 N8N 工作流程自動化工具的專案，主要用於 AI 影片製作、PPT 修改、公式閱讀和簡報整理。

## 專案結構

- `docker-compose.yml`: Docker Compose 配置，用於運行 N8N 服務
- `package.json`: Node.js 依賴配置
- `LongKeep_finalVersion_DoNotDelete.json`: N8N 工作流程配置文件
- `指令.txt`: 運行指令說明
- `cloudflared/`: Cloudflare Tunnel 配置目錄

## 系統要求

- Docker
- Docker Compose
- ngrok 或 Cloudflare Tunnel (用於公開 webhook)

## 安裝與運行

1. 克隆此專案：
   ```bash
   git clone <repository-url>
   cd finalProject
   ```

2. 啟動 N8N 服務：
   ```bash
   docker compose up -d
   ```

3. 訪問 N8N 介面：
   開啟瀏覽器前往 http://localhost:5678

## 公開 Webhook (可選)

如果需要從外部接收 webhook，可以使用以下任一種方式：

### 使用 ngrok：
```bash
ngrok http 5678
```

### 使用 Cloudflare Tunnel：
```bash
cloudflared tunnel --url http://localhost:5678
```

## 停止服務

```bash
docker compose down
```

## 工作流程功能

- AI 影片製作
- PPT 修改
- 公式閱讀
- 簡報整理

## 配置

- 時區：Asia/Taipei
- 社區包：已啟用
- Webhook URL：已配置為 ngrok 免費域名

## 注意事項

- 請確保 Docker 和 Docker Compose 已正確安裝
- 如果使用 ngrok，請注意免費版本的限制
- 工作流程文件 `LongKeep_finalVersion_DoNotDelete.json` 請勿刪除