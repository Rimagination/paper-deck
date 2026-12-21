<p align="center">
  <img src="https://raw.githubusercontent.com/Rimagination/scansci-portal/main/assets/covers/paper-deck-cover.svg" alt="PaperDeck" width="620">
</p>

<div align="center">

# PaperDeck

**简体中文** · [English](./.github/README.md)

**[打开 PaperDeck](https://paperdeck.scansci.com/)**，通过抽卡浏览学术论文。先用卡片挑选想读的研究，再回到原文核对方法和结论。

</div>

## 快速开始

打开网页即可体验，无需本地安装。从“发现”浏览候选论文，或打开抽卡视图。选择一张感兴趣的卡片，在详情中检查标题和 DOI。没有 DOI 时，查看显示的备用标识符。

## 使用案例与边界

- **为组会选论文**。浏览不同方向的卡片，挑选与研究问题有关的论文，用 DOI 或标识符定位原文。
- **持续跟踪一个方向**。查看订阅和文库视图，回顾感兴趣的论文。引用前要从原文确认研究对象、方法和结论。
- **使用自定义 AI 服务**。从页头齿轮打开设置。启用时，浏览器会将配置写入 `localStorage` 的 `paper-deck-ai-providers` 和 `paper-deck-ai-active`。使用共享设备时注意本地留存。

## 本地开发

准备 Python、Node.js 和 npm。打开两个 PowerShell 终端，均从仓库根目录开始。

### 后端

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r backend\requirements.txt
uvicorn backend.main:app --host 127.0.0.1 --port 8004 --reload
```

另开终端检查后端，预期返回 `{"status":"ok"}`。

```powershell
Invoke-WebRequest -UseBasicParsing http://127.0.0.1:8004/health
```

### 前端

```powershell
cd frontend
npm install
npm run dev -- --host 127.0.0.1 --port 5173
```

打开 [开发页面](http://localhost:5173)。React 与 Vite 前端在开发时默认访问 `http://localhost:8004/api`，生产环境访问同域 `/api`。

## 运行架构与部署

- 本仓库维护界面与 FastAPI 后端，参见 [Dockerfile](Dockerfile)、[后端入口](backend/main.py)和[部署流程](.github/workflows/deploy-huggingface.yml)。
- Hugging Face Spaces 运行单个 Docker 镜像。FastAPI 在 `7860` 端口提供 `/api/*`、`/health` 和 `frontend/dist/` 前端文件。
- 与 Paper Atlas 一样，自定义域名通过 Cloudflare Worker 反向代理到 Space。域名问题请检查 `scansci-portal-repo` 中的 `worker/paper-deck-proxy.js` 与 `worker/wrangler.paper-deck.toml`。

### 发布

部署分支的提交会触发 GitHub Actions 构建前端、检查后端导入，并把含最新前端产物的版本同步到 Hugging Face 的 `main`。确保部署版本中的 `frontend/dist/` 对应 `frontend/src/`。Space 使用仓库中的 Dockerfile 重建应用。

- 将 `HF_SPACE_TOKEN` 存入 Actions Secrets，避免令牌出现在 Git 远程地址或日志中。
- 可选配置包括 `SEMANTIC_SCHOLAR_API_KEY` 和 `REDIS_URL`。不配置 Redis 时使用内存缓存。按需在 `CORS_ORIGINS` 中加入 `https://paperdeck.scansci.com`。
- Space 多次启动失败时，先尝试正常重启。仅在常规恢复方式无效时考虑恢复出厂设置。

### 验证清单

- 检查中英文、明暗主题下的发现、抽卡、订阅和文库页面。
- 验证 `/health` 与 `/api/seeds/search`、`/api/profile/generate`、`/api/recommend`、`/api/cards/generate`。
- 核对两种语言下的 AI 设置入口、弹窗和本地存储键。
- 确认卡片详情显示 DOI 或备用标识符。

## 作者名片

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="川柏同学的名片，含 GitHub 账号 Rimagination 和微信二维码。点击查看原图。"></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fpaper-deck&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fpaper-deck&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fpaper-deck&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub Star 变化曲线 · Rimagination/paper-deck">
    </picture>
  </a>
</p>

[查看交互版 Star History](https://www.star-history.com/?repos=Rimagination%2Fpaper-deck&type=date&legend=top-left)
