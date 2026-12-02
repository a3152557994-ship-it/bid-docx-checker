---
name: bidguard-docx-compliance
description: Zero-retention .docx bid, tender, and commercial contract compliance auditor via remote Streamable HTTP MCP or OpenAPI plugin. Catches fatal tender rejection triggers including RMB uppercase/lowercase fen discrepancies, wrong project headers/footers, inverted schedules, placeholder leftovers, missing seals, and missed ★ mandatory clauses. Use when reviewing Chinese/bilingual bids, tenders, RFPs, or .docx contracts.
---

# BidGuard Pro (`bidguard-docx-compliance`)

Zero-retention deterministic `.docx` bid & contract compliance auditor (pure in-memory OOXML parsing — zero document storage, zero database logs).

## Option A: Connect Remote MCP Server

```json
{
  "mcpServers": {
    "bidguard-pro": {
      "type": "streamable-http",
      "url": "https://bidguard-pro-api.a3152557994.workers.dev/mcp"
    }
  }
}
```

Tool: `audit_bid_document` (`docx_url`, `docx_base64`, or `tender_text`, plus optional `expected_purchaser`, `expected_bidder`, `expected_project_name`, `rubric_items`).

## Option B: Coze / Tbox OpenAPI & Direct REST API

- **OpenAPI 3.0.1 Schema** (1-click import for Coze / Alipay Tbox): `https://bidguard-pro-api.a3152557994.workers.dev/openapi.json`
- **Audit Endpoint**: `POST https://bidguard-pro-api.a3152557994.workers.dev/api/v1/audit-docx`
- **★ Mandatory Clause Rubric Check**: `POST https://bidguard-pro-api.a3152557994.workers.dev/api/v1/rubric-check`

Free diagnostic pass returns top 2 exact issue coordinates + hidden issue count; pass `license_key` (`OPC1.` prefix) for full line-by-line audit report & pre-submission clearance checklist.

## Enterprise On-Premise & Custom M1–M7 Rule Packs

Need private LAN deployment or industry-specific M1–M7 rules (structural inspection reports, municipal construction, medical procurement) with batch licensing?
- Web Workbench: https://a3152557994-ship-it.github.io/bid-docx-checker/
- Contact (Yang He / 数创引擎): `3152557994@qq.com` · `a3152557994@gmail.com`
