---
title: PaperDeck
colorFrom: yellow
colorTo: blue
sdk: docker
pinned: false
license: mit
app_port: 7860
---

<p align="center">
  <img src="https://raw.githubusercontent.com/Rimagination/scansci-portal/main/assets/covers/paper-deck-cover.svg" alt="PaperDeck" width="620">
</p>

<div align="center">

# PaperDeck

[简体中文](./README.zh-CN.md) · **English**

**[Open PaperDeck](https://paperdeck.scansci.com/)** to discover papers by browsing research cards. Pick what to read, then check the methods and conclusions in the original paper.

</div>

## Quick start

Open the website without installing anything. Browse Discovery or try the Draw view. Choose a card and check the title and DOI in its details. When a DOI is missing, look for the fallback identifier.

## Examples and limits

- **Pick a lab meeting paper.** Explore cards across topics, shortlist relevant studies and locate the originals by DOI or identifier.
- **Follow a topic.** Revisit papers in Subscriptions and Library. Check the study population, methods and conclusions in the source before citing it.
- **Use a custom AI provider.** Open the settings gear in the header. An active provider writes `paper-deck-ai-providers` and `paper-deck-ai-active` to browser `localStorage`. Keep this in mind on shared devices.

## Local Development

Use Python, Node.js and npm. Start two PowerShell sessions at the repository root.

### Backend

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r backend\requirements.txt
uvicorn backend.main:app --host 127.0.0.1 --port 8004 --reload
```

Check the backend from a separate terminal. Expect `{"status":"ok"}`.

```powershell
Invoke-WebRequest -UseBasicParsing http://127.0.0.1:8004/health
```

### Frontend

```powershell
cd frontend
npm install
npm run dev -- --host 127.0.0.1 --port 5173
```

Open the [development site](http://localhost:5173). The React and Vite frontend calls `http://localhost:8004/api` by default during development and `/api` in production.

<a id="repository-roles"></a>

## Runtime Architecture

- This repository owns the UI and FastAPI service. See the [Dockerfile](Dockerfile), [backend entry point](backend/main.py) and [deployment workflow](.github/workflows/deploy-huggingface.yml).
- Hugging Face Spaces runs a single Docker image. FastAPI serves `/api/*`, `/health` and the `frontend/dist/` bundle on port `7860`.
- As with Paper Atlas, a Cloudflare Worker proxies the custom domain to the Space. For routing issues, inspect `worker/paper-deck-proxy.js` and `worker/wrangler.paper-deck.toml` in `scansci-portal-repo`.

<a id="deployment-policy"></a>

## Production Deployment

Pushes to a deployment branch trigger GitHub Actions to build the frontend, check backend imports and mirror the revision with its latest frontend bundle to Hugging Face `main`. Keep the deployed `frontend/dist/` in sync with `frontend/src/`. The Space rebuilds the app from this repository's Dockerfile.

- Keep `HF_SPACE_TOKEN` in Actions Secrets. Keep tokens out of Git remote URLs and logs.
- Optional settings include `SEMANTIC_SCHOLAR_API_KEY` and `REDIS_URL`. Without Redis, the application falls back to an in-memory cache. Include `https://paperdeck.scansci.com` in `CORS_ORIGINS` when needed.
- If the Space repeatedly fails to boot, restart it normally first. Reserve a factory reboot for last-resort recovery.

### Validation Checklist

- Test Discovery, Draw, Subscriptions and Library in both languages and light and dark themes.
- Check `/health`, `/api/seeds/search`, `/api/profile/generate`, `/api/recommend` and `/api/cards/generate`.
- Verify the AI settings gear and modal in both languages and check the local storage keys.
- Confirm that card details show the DOI or fallback identifier.

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fpaper-deck&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fpaper-deck&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fpaper-deck&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/paper-deck">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Fpaper-deck&type=date&legend=top-left)
