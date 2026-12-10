<div align="center">

<h1>2026 Hong Kong Expat &amp; Startup Guide: ChatGPT Plus / Pro &amp; Gemini Pro / Ultra</h1>

<p><strong>Practical open-source playbook for Hong Kong expats, international founders, developers, and HK Limited startups navigating bank card declines, AI region blocks, and Profits Tax expense documentation</strong></p>

<p>
  <a href="HEALTH.md"><img src="https://img.shields.io/badge/Updated-2026--12--02-10b981?style=flat-square" alt="Updated 2026-12-02"></a>
  <img src="https://img.shields.io/badge/Region-HK%20%7C%20MO%20%7C%20GBA%20%7C%20EN-047857?style=flat-square" alt="Region HK MO GBA EN">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat-square" alt="License MIT"></a>
  <a href="https://github.com/siuserxiaowei/hk-macau-chatgpt-guide-2026/releases"><img src="https://img.shields.io/github/v/release/siuserxiaowei/hk-macau-chatgpt-guide-2026?style=flat-square&color=1d4ed8" alt="Latest Release"></a>
</p>

<p>
  <strong>🌐 Language:</strong>
  <a href="README.md">繁體中文（港澳台）</a> &nbsp;|&nbsp;
  <strong>English (HK Expat / Startup)</strong> &nbsp;|&nbsp;
  <a href="README_ZH.md">简体中文（大湾区跨境）</a>
</p>

<p>
  <a href="https://payforgpt.com/en"><strong>🇬🇧 PayForGPT English Portal</strong></a> &nbsp;·&nbsp;
  <a href="https://payforgpt.com/price"><strong>💱 Live Pricing Page</strong></a> &nbsp;·&nbsp;
  <a href="https://payforgpt.com/tools/subscription-cost-calculator"><strong>🧮 Cost & Fee Calculator</strong></a> &nbsp;·&nbsp;
  <a href="https://payforgpt.com/tools/cross-border-tax-compare"><strong>📊 Cross-Border Tax Compare</strong></a> &nbsp;·&nbsp;
  <a href="https://siuserxiaowei.github.io/hk-macau-chatgpt-guide-2026/"><strong>📖 Web Reader</strong></a>
</p>

</div>

---

> **Transparency Notice**: This repository is an independent open-source reference guide. PayForGPT is an **independent third-party subscription assistance service** — not affiliated with OpenAI, Google, or Anthropic. Live prices, inventory, and scoped refund terms always follow the live product pages (full refund if top-up fails; usage remains subject to official ToS).

---

## 1. Why Hong Kong Bank Cards Get Declined on OpenAI & Google AI

If you are living or running a company in Hong Kong and tried paying for **ChatGPT Go / Plus / Pro (5x / 20x)**, **Gemini Pro / Google AI Ultra**, or **Claude Code** using a locally issued card from **HSBC HK, Standard Chartered HK, Citibank HK, Hang Seng, BOC HK, ZA Bank, or Mox**, you have likely encountered `Your card has been declined` or region-availability errors.

The root cause is usually a combination of:
1. **Issuer BIN Region Restrictions**: Stripe / OpenAI and Anthropic maintain regional billing filters that reject Hong Kong and Macau card BINs regardless of credit limit or overseas-transaction settings.
2. **Exit IP & Browser Risk Signals**: Shared or high-contention exit nodes trigger aggressive Proof-of-Work (`proofofwork.difficulty`) throttling, checkout rejections, or model capability degradation.
3. **Google Payments Profile Region Mismatch**: Even when an HKD billing profile succeeds on Google AI Ultra, misconfigured `pay.google.com` country settings can trap developers on **Antigravity Starter Quota** instead of full Ultra entitlements.

![Hong Kong & Macau ChatGPT and Gemini Card Decline 4-Path Comparison Flowchart](assets/05-hmt-hk-macau-card-4paths-flowchart.png)

### Quick Comparison of the 4 Paths in Hong Kong

| Path | How It Works | Pros | Common Pitfalls & Risks | Best Fit |
|---|---|---|---|---|
| **1. Foreign Physical Bank Card** | Pay OpenAI / Google directly with a US, UK, or SG bank card + supported exit region | Direct official invoice, full control | Requires an existing overseas bank account & billing address; watch FX spreads | Expats who already hold US/UK/SG cards |
| **2. US Apple ID + Gift Card** | Subscribe via US App Store in-app purchase | Bypasses HK card BIN blocks | Ongoing gift card spread/fees, App Store regional management, harder for company bookkeeping | Individual light users comfortable with US Apple ID |
| **3. Carousell / Taobao Shared Seats** | Heavily discounted shared / "carpool" accounts | Looks cheap upfront | **High risk**: chargeback drops, exposed prompts/source code across strangers, zero audit trail | **Avoid**, especially for startups and engineering teams |
| **4. Compliant Own-Account Upgrade** | One dedicated personal account per user (no password handed over) | Private chat history, verifiable `/order` receipt, scalable for teams | Independent third-party service; RMB settlement via Alipay or corporate/manual bank transfer | HK residents, founders & GBA teams blocked on local cards |

---

## 2. Essential 2026 English Guides for Hong Kong Users & Startups

| Topic | What It Solves | Direct Guide |
|---|---|---|
| **ChatGPT Plus & Pro in HK** | HSBC / Standard Chartered / Citibank / ZA Bank / Mox decline troubleshooting & 4 viable payment paths | [How to Pay for ChatGPT Plus & Pro in Hong Kong (2026)](https://payforgpt.com/en/hong-kong-chatgpt-plus-payment) |
| **Gemini Pro, Ultra & Claude Code** | Navigating Google AI & Anthropic regional restrictions in HK and practical developer alternatives | [Hong Kong Gemini Pro, Google AI Ultra & Claude Code Guide](https://payforgpt.com/en/hong-kong-gemini-pro-claude-guide) |
| **GPT-6.2, Gemini 4 Neon & Codex CLI** | Setting up high-throughput coding workflows (5x / 20x Codex & Gemini 4 Neon) cleanly from HK | [GPT-6.2, Gemini 4 Neon & Codex CLI in Hong Kong (Dec 2026)](https://payforgpt.com/en/hong-kong-gpt-6-2-gemini-4-neon-codex-guide) |
| **Google AI Ultra HKD Quota Fix** | Fixing the issue where HKD-billed Google AI Ultra accounts only receive Antigravity Starter quota | [Fixing Google AI Ultra HKD "Antigravity Starter Quota" Trap](https://payforgpt.com/en/hong-kong-google-ai-ultra-hkd-antigravity-quota-fix) |
| **HK Startup Finance & Profits Tax** | How HK Limited companies document AI tool subscriptions for audit & HK Profits Tax deductibility | [HK Startup Finance & Team AI Expense / Profits Tax Guide](https://payforgpt.com/en/hong-kong-startup-finance-team-ai-expense-profits-tax-guide) |

---

## 3. Free Zero-Upload Browser Diagnostics (Run Before Paying)

Before purchasing any subscription or changing payment setups, verify your browser and network environment locally (zero data uploaded):

- **6-Dimension Network & Environment Check**: [https://payforgpt.com/tools/env-check?lang=zh-hant](https://payforgpt.com/tools/env-check?lang=zh-hant) — checks exit region, ASN classification, timezone alignment, and browser fingerprint clues.
- **ChatGPT Degradation & PoW Difficulty Checker**: [https://payforgpt.com/tools/jiangzhi-check?lang=zh-hant](https://payforgpt.com/tools/jiangzhi-check?lang=zh-hant) — paste `proofofwork.difficulty` to diagnose throttling tiers plus 5 capability probes.
- **Open-Source Chrome Extension (Local-Only)**: [siuserxiaowei/payforgpt-env-pow-checker](https://github.com/siuserxiaowei/payforgpt-env-pow-checker) — requests no Tabs, Cookies, or History permissions and never reads passwords or sessions.

---

## 4. Plan Tiers, HK Limited Audit Trail & Greater Bay Area Invoicing

> Live retail rates fluctuate with exchange rates and stock; check live quotes directly on [payforgpt.com/price](https://payforgpt.com/price), [payforgpt.com/zh-hant/price](https://payforgpt.com/zh-hant/price), or [payforgpt.com/gemini-pro](https://payforgpt.com/gemini-pro) instead of relying on static prose.

- **ChatGPT Go / Plus / Pro (5x & 20x)**: Dedicated personal account upgrades (never shared seats). No account password, corporate email password, or 2FA code is ever requested. If an order requires a one-time temporary `Session JSON`, it is not stored and you can click **Log out of all devices** inside ChatGPT Security settings right after activation.
- **Gemini Pro & Google AI Ultra (5x / 20x)**: Available as own-account or standalone ready-account options. For **Gemini Turkey-region plans**, warranty terms are explicitly scoped: **subscription warranty with prorated refund by remaining days for non-violation drops; account bans are not replaced** (`質保訂閱，非違規掉訂閱按剩餘天數按比例退款，封號不換`).
- **Hong Kong Limited (No Mainland Subsidiary)**: Keep the downloadable `/order` commercial receipt, bank transfer/payment slip, and internal software procurement approval memo for your Hong Kong CPA / auditor when claiming business expenses under **HK Profits Tax**. Note that China mainland VAT invoices are **not** Hong Kong statutory tax receipts or Taiwan uniform invoices.
- **HK Parent + Shenzhen / Guangzhou Mainland Subsidiary (GBA Teams)**: If your R&D entity is registered in Mainland China, procure through your Mainland entity for compliant China mainland electronic VAT invoicing — including the verified enterprise B2B tier: **ChatGPT 20x from 5 seats at ¥1,520/seat including a 3% China mainland VAT special invoice (small-scale/micro-enterprise rate)** (`ChatGPT 20x 滿 5 套起 ¥1,520/套含中國內地 3% 增值稅專票`) plus same-day stamped contract. Model the exact tax impact with the [Cross-Border Tax Comparison Calculator](https://payforgpt.com/tools/cross-border-tax-compare).

---

## 5. Payment Rails & Scoped Refund Policy (Read Before Ordering)

1. **Accepted Payment Methods**: RMB settlement via **Mainland China Alipay** or **corporate / manual bank transfer** only.
2. **Unsupported Payment Rails**: Automated **FPS (Faster Payment System), PayMe, AlipayHK, MPay, LINE Pay, WeChat Pay**, and **USDT** are **not** supported.
3. **Scoped Refund Policy**:
   - **Full refund if top-up / activation fails** (`充值失敗全額退款`).
   - **ChatGPT plans**: 1 free re-activation within 30 days for non-customer subscription drops (excludes shared accounts and ToS-violation bans).
   - **Gemini Turkey-region plans**: Subscription warranty — prorated refund by remaining days for non-violation drops; account bans are not replaced.
   - Full policy: [https://payforgpt.com/refund](https://payforgpt.com/refund) · Order lookup: [https://payforgpt.com/order](https://payforgpt.com/order).

---

## 6. Related Open-Source Repositories

- **Enterprise Reimbursement Templates & Python Tax Scripts**: [siuserxiaowei/chatgpt-china-enterprise-reimbursement-kit](https://github.com/siuserxiaowei/chatgpt-china-enterprise-reimbursement-kit) ([Web](https://siuserxiaowei.github.io/chatgpt-china-enterprise-reimbursement-kit/))
- **Mainland China Corporate Procurement & 3% VAT Invoice Guide**: [siuserxiaowei/chatgpt-china-invoice-reimbursement-guide](https://github.com/siuserxiaowei/chatgpt-china-invoice-reimbursement-guide) ([Web](https://siuserxiaowei.github.io/chatgpt-china-invoice-reimbursement-guide/))
- **Weekly Automated Link Health Log**: [HEALTH.md](HEALTH.md)
