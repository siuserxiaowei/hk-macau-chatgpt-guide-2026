# Weekly Endpoint Health Check (`HEALTH.md`)

> Automated weekly verification of core Hong Kong / Macau / Taiwan portals, English guides, live pricing pages, and free diagnostic tools referenced in this repository.

- **Last Verified (UTC)**: `2026-12-07 11:54 UTC`
- **Workflow**: [`.github/workflows/weekly-verify.yml`](.github/workflows/weekly-verify.yml) (Runs every Monday 02:30 UTC + manual `workflow_dispatch`)

| Target URL | Purpose | HTTP Status | Result |
|---|---|---:|---|
| `https://payforgpt.com/zh-hant` | 港澳台繁體總入口 | `200` | ✅ OK |
| `https://payforgpt.com/en` | Hong Kong English Portal | `200` | ✅ OK |
| `https://payforgpt.com/zh-hant/price` | 即時港幣／台幣價格頁 | `200` | ✅ OK |
| `https://payforgpt.com/tools/subscription-cost-calculator` | 訂閱總成本與渠道損耗計算器 | `200` | ✅ OK |
| `https://payforgpt.com/tools/cross-border-tax-compare` | 跨境無票 vs 6% 專票稅負計算器 | `200` | ✅ OK |
| `https://payforgpt.com/tools/env-check?lang=zh-hant` | 6 維網絡與環境純本地自檢 | `200` | ✅ OK |
| `https://payforgpt.com/tools/jiangzhi-check?lang=zh-hant` | ChatGPT 降智與 PoW 難度檢測 | `200` | ✅ OK |
| `https://payforgpt.com/gemini-pro` | Gemini Pro 專頁 | `200` | ✅ OK |
| `https://payforgpt.com/en/hong-kong-startup-finance-team-ai-expense-profits-tax-guide` | HK Startup Finance & Profits Tax Guide | `200` | ✅ OK |

---

> Note: Legacy tool path `https://payforgpt.com/tools/hk-macau-chatgpt-price-checker` returned `410 Gone` during the 2026-12-02 audit and has been replaced with the live `https://payforgpt.com/zh-hant/price` and `https://payforgpt.com/tools/subscription-cost-calculator` endpoints.
