# Sente Remote MCP Server (`https://mcp.sente.in/mcp`)

Direct **Streamable HTTP MCP** server hosting **14 deterministic B2B compliance, financial, Peppol, store intelligence, security, and public-filing tools** on Cloudflare Workers — built by **[rlab.works](https://rlab.works)**.

## Connect in 10 Seconds — No API Key Required (25 Free Calls/Day)

Works out of the box in Claude Desktop, Cursor, Windsurf, and VS Code with zero headers:

```json
{
  "mcpServers": {
    "sente": {
      "url": "https://mcp.sente.in/mcp"
    }
  }
}
```

### Optional: Higher Limits (`Sente All-Access` — 10,000 calls/month)

Once you subscribe to **Sente All-Access** (`$24/mo` or `$199/yr`) or a **$9 30-Day Pass** at [https://mcp.sente.in/#pricing](https://mcp.sente.in/#pricing), add your `snt_...` key:

```json
{
  "mcpServers": {
    "sente": {
      "url": "https://mcp.sente.in/mcp",
      "headers": {
        "Authorization": "Bearer snt_suite_your_key"
      }
    }
  }
}
```

## 14 Included Tools
- `store_intelligence_enrich` (Live Shopify/WooCommerce/SaaS platform, theme, installed apps, GA4/GTM/Meta/TikTok pixels, public contacts, DMARC & WCAG enrichment)
- `eu_einvoice_validate` & `eu_einvoice_generate` (XRechnung 3.0, ZUGFeRD 2.5, Factur-X 1.09, Peppol BIS 3.0)
- `peppol_reachability_check` (Live OpenPeppol SML U-NAPTR DNS + authoritative SMP XML lookup — catches receivers omitted from Peppol Directory)
- `eu_compliance_verify` (EC VIES VAT, GLEIF LEI, ISO 13616 IBAN Mod-97, French SIRET, German Leitweg-ID)
- `eu_vat_ecb_fx` (27-country EU VAT Reverse-Charge rules + Official ECB Reference FX; defaults safely to B2C unless `buyerHasValidEuVatId: true`)
- `iso20022_parse_camt` & `iso20022_generate_sepa` (CAMT.053/054 → CSV/DATEV/MT940 + SEPA `pain.001`)
- `dmarc_domain_audit` & `dmarc_parse_rua` (SPF 10-lookup check, DMARC, DKIM, BIMI, MTA-STS, RFC 7489 RUA XML)
- `sec_edgar_lookup` (US SEC EDGAR XBRL financials & 10-K/10-Q/8-K filings)
- `clinicaltrials_search` (ClinicalTrials.gov v2 API)
- `wcag_seo_audit` (WCAG 2.2 / EU EAA & Technical SEO / AI GEO `/llms.txt`)
- `openalex_usaspending_search` (OpenAlex scholarly works & USAspending.gov federal contracts)

## Companion Web Suite
- [EU E-Invoice Workbench](https://sente.in) · [Shopify EU E-Invoice App](https://shopify.sente.in) · [DMARC Monitor](https://dmarc.sente.in) · [ISO 20022 Converter](https://iso.sente.in) · [Filing Alerts](https://alerts.sente.in) · [B2B Calculators](https://calc.sente.in)

## Verified Listings & One-Click Claude Connect

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/seanbabalala/rlab-remote-mcp) [![Sente Repo Grade](https://grade.sente.in/badge.svg?target=seanbabalala/rlab-remote-mcp)](https://grade.sente.in/report?target=seanbabalala/rlab-remote-mcp) [![Sente MCP connector](https://glama.ai/mcp/connectors/in.sente/rlab-tools/badges/score.svg)](https://glama.ai/mcp/connectors/in.sente/rlab-tools) [![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sente&connectorUrl=https%3A%2F%2Fmcp.sente.in%2Fmcp)

- Listed & verified on **[mcpservers.org](https://mcpservers.org/servers/seanbabalala/rlab-remote-mcp)** and **[Glama MCP Directory](https://glama.ai/mcp/connectors/in.sente/rlab-tools)**.
- Test all 14 tools interactively online via [Glama MCP Inspector](https://glama.ai/mcp/inspector) or directly at [https://mcp.sente.in](https://mcp.sente.in).
