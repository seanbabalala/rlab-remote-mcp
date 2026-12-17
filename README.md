# rlab.works Remote MCP Server (`https://mcp.sente.in/mcp`)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-seanbabalala-rlab-remote-mcp-af0391a7/badge.svg)](https://www.tensorblock.co/mcp/servers/github-seanbabalala-rlab-remote-mcp-af0391a7)

Direct **Streamable HTTP MCP** server hosting **12 deterministic B2B compliance, financial, security, and public-filing tools** on Cloudflare Workers — built by **[rlab.works](https://rlab.works)**.

## Connect in 10 Seconds (Claude Desktop, Cursor, Windsurf, VS Code)
```json
{
  "mcpServers": {
    "rlab-tools": {
      "url": "https://mcp.sente.in/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_OPTIONAL_API_KEY"
      }
    }
  }
}
```
Includes **25 free daily calls** with no API key required. All-Access Stripe subscription (`$24/mo` for 10,000 calls/mo): [https://mcp.sente.in/#pricing](https://mcp.sente.in/#pricing).

## 12 Included Tools
- `eu_einvoice_validate` & `eu_einvoice_generate` (XRechnung 3.0, ZUGFeRD 2.5, Factur-X 1.09, Peppol BIS 3.0)
- `eu_compliance_verify` (EC VIES VAT, GLEIF LEI, ISO 13616 IBAN Mod-97, French SIRET, German Leitweg-ID)
- `eu_vat_ecb_fx` (27-country EU VAT Reverse-Charge rules + Official ECB Reference FX)
- `iso20022_parse_camt` & `iso20022_generate_sepa` (CAMT.053/054 → CSV/DATEV/MT940 + SEPA `pain.001`)
- `dmarc_domain_audit` & `dmarc_parse_rua` (SPF 10-lookup check, DMARC, DKIM, BIMI, MTA-STS, RFC 7489 RUA XML)
- `sec_edgar_lookup` (US SEC EDGAR XBRL financials & 10-K/10-Q/8-K filings)
- `clinicaltrials_search` (ClinicalTrials.gov v2 API)
- `wcag_seo_audit` (WCAG 2.2 / EU EAA & Technical SEO / AI GEO `/llms.txt`)
- `openalex_usaspending_search` (OpenAlex scholarly works & USAspending.gov federal contracts)

## Companion Web Suite
- [EU E-Invoice Workbench](https://sente.in) · [DMARC Monitor](https://dmarc.sente.in) · [ISO 20022 Converter](https://iso.sente.in) · [Filing Alerts](https://alerts.sente.in) · [B2B Calculators](https://calc.sente.in)

## Try Online on Glama MCP Directory & One-Click Claude Connect

[![Sente MCP connector](https://glama.ai/mcp/connectors/in.sente/rlab-tools/badges/score.svg)](https://glama.ai/mcp/connectors/in.sente/rlab-tools) [![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sente&connectorUrl=https%3A%2F%2Fmcp.sente.in%2Fmcp)

- Browse all 12 tools and check live uptime / TDQS quality score on the [Glama MCP Connector listing](https://glama.ai/mcp/connectors/in.sente/rlab-tools).
- Test tools interactively online via [Glama MCP Inspector](https://glama.ai/mcp/inspector) or directly at [https://mcp.sente.in](https://mcp.sente.in).
