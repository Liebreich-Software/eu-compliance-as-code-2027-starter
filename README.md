# EU Compliance-as-Code 2027 — Enterprise GitHub Template

[![EU Compliance-as-Code 2027 — Full 9-Regulation Live Suite](https://github.com/Liebreich-Software/eu-compliance-as-code-2027-starter/actions/workflows/eu-compliance-2027-suite.yml/badge.svg)](https://github.com/Liebreich-Software/eu-compliance-as-code-2027-starter/actions/workflows/eu-compliance-2027-suite.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

> **1-Click GitHub Template Repository (`Use this template`) running ALL `9` live, zero-egress `Liebreich-Software` EU `2026/2027` Compliance GitHub Actions end-to-end in a single verifiable workflow.**
> Zero runtime cloud calls · Zero payroll/CVE/invoice egress · Deterministic JSON, SARIF 2.1.0, OASIS CSAF 2.0 VEX, XML, OWASP CWE-1236 CSV & SHA-256 evidence digests.

- **Developer Integration Hub (CI/CD, MCP, SDKs, Appliances):** [liebreichsoftware.com/integrations.html](https://liebreichsoftware.com/integrations.html)
- **Enterprise Art. 28 GDPR DPA/TOMs & SHA-256 Release Ledger:** [liebreichsoftware.com/trust/dpa-toms/](https://liebreichsoftware.com/trust/dpa-toms/) · [CSA CAIQ-Lite](https://liebreichsoftware.com/trust/caiq-lite.html)
- **Self-Serve Commercial Packs & Offline Ed25519 Licenses (Final Prices per § 19 UStG):** [liebreichsoftware.com/pricing/](https://liebreichsoftware.com/pricing/)

---

## All 9 Live Verified EU `2026/2027` Compliance Actions in This Template

| # | EU / DE Regulation & Deadline | Published GitHub Action (`uses:`) | Sample Fixture | Interactive Zero-Egress Tool |
|---:|---|---|---|---|
| 1 | **E-Rechnung 2027** (XRechnung 3.0 / EN 16931 · `01.01.2027`) | [`Liebreich-Software/xrechnung-en16931-action@v1.2.6`](https://github.com/Liebreich-Software/xrechnung-en16931-action) | `examples/xrechnung/` | [KoSIT XRechnung Prüfer](https://liebreichsoftware.com/tools/de/xrechnung-zugferd-pruefen/) |
| 2 | **EU CRA SBOM & Annex VII** (`Reg. (EU) 2024/2847`) | [`Liebreich-Software/cra-sbom-guard-action@v1`](https://github.com/Liebreich-Software/cra-sbom-guard-action) | `examples/cra-sbom/` | [SBOM & CRA Guard](https://liebreichsoftware.com/apps/sbom-cra-guard/) |
| 3 | **BFSG / EU Accessibility Act** (`WCAG 2.2 AA` · `EN 301 549`) | [`Liebreich-Software/bfsg-wcag22-ci-action@v1`](https://github.com/Liebreich-Software/bfsg-wcag22-ci-action) | `examples/bfsg-shop/` | [BFSG Barrierefreiheits-Check](https://liebreichsoftware.com/tools/de/bfsg-barrierefreiheit-abmahnung-check/) |
| 4 | **EU Pay Transparency** (`Directive (EU) 2023/970` Art. 9 & Art. 10 `>= 5%`) | [`Liebreich-Software/eu-pay-transparency-audit-action@v1`](https://github.com/Liebreich-Software/eu-pay-transparency-audit-action) | `examples/pay-transparency/` | [EN Audit](https://liebreichsoftware.com/tools/eu-pay-transparency-gap-audit/) · [DE 5-%-Prüfer](https://liebreichsoftware.com/de/entgelttransparenz-5-prozent-pruefer/) |
| 5 | **EU CBAM Definitive Regime** (`Reg. 2023/956` · Omnibus `50t` · `2026–2028+`) | [`Liebreich-Software/eu-cbam-preflight-action@v1`](https://github.com/Liebreich-Software/eu-cbam-preflight-action) | `examples/cbam-bom/` | [EN CBAM](https://liebreichsoftware.com/tools/eu-cbam-certificate-validator/) · [DE CBAM](https://liebreichsoftware.com/de/cbam-co2-grenzausgleich-rechner/) |
| 6 | **EU CRA Art. 14 Reporting** (`24h/72h/14d/1M` · ENISA & CSAF 2.0 VEX) | [`Liebreich-Software/eu-cra-art14-csaf-action@v1`](https://github.com/Liebreich-Software/eu-cra-art14-csaf-action) | `examples/cra-art14/` | [CRA Art. 14 ENISA Generator](https://liebreichsoftware.com/tools/eu-cra-art14-enisa-report/) |
| 7 | **EU Battery Passport 2027** (`Reg. 2023/1542` Annex XIII · `18.02.2027`) | [`Liebreich-Software/eu-battery-passport-ci-action@v1`](https://github.com/Liebreich-Software/eu-battery-passport-ci-action) | `examples/battery-passport/` | [EU Battery Passport Generator](https://liebreichsoftware.com/tools/eu-battery-passport-generator/) |
| 8 | **NIS2 / § 32 BSIG Drills** (`NIS2UmsuCG 06.12.2025` · `24h/72h/1M`) | [`Liebreich-Software/nis2-bsig32-drill-action@v1`](https://github.com/Liebreich-Software/nis2-bsig32-drill-action) | `examples/nis2-bsig32-drill/` | [§ 32 BSIG Generator](https://liebreichsoftware.com/de/nis2-24h-bsi-meldung-generator/) · [§ 38 Audio-Schulung](https://liebreichsoftware.com/de/nis2-geschaeftsleiter-schulung-nachweis/) |
| 9 | **Incoming E-Rechnung & IBAN-Fraud Firewall** (`01.01.2027` · UBL 2.1 + CII D16B · ISO 13616 Mod-97) | [`Liebreich-Software/kreditoren-gate-cli@v1`](https://github.com/Liebreich-Software/kreditoren-gate-cli) | `examples/kreditoren-gate/` | [Kreditoren-Gate](https://liebreichsoftware.com/de/kreditoren-gate/) · [ZUGFeRD-Brücke](https://liebreichsoftware.com/de/zugferd-bruecke/) |

---

## How to Use This Template

1. Click **Use this template → Create a new repository** on GitHub.
2. Open `.github/workflows/eu-compliance-2027-suite.yml` and keep the jobs matching your regulatory scope (delete any regulation that does not apply to your business).
3. Replace the synthetic zero-PII files in `examples/` with your real repository paths (or point `input-file` / `path` to your production templates, lockfiles, BOMs, or anonymized payroll exports).
4. Review the live GitHub Actions workflow summary (`$GITHUB_STEP_SUMMARY`) and SARIF / JSON / CSAF / CSV artifacts generated locally inside your runner.

---

## Legal & Procurement Notice

- **Zero-Egress Guarantee:** Every Action executes strictly on your GitHub Actions runner with zero outbound data transmission. See our [Art. 28 GDPR DPA & Art. 32 TOMs Architecture Declaration](https://liebreichsoftware.com/trust/dpa-toms/).
- **Commercial Packs & Tax:** Self-serve enterprise license packs, offline appliances, and board documentation are final prices pursuant to **§ 19 UStG** (no VAT charged) at [liebreichsoftware.com/pricing/](https://liebreichsoftware.com/pricing/).
- All tools are deterministic technical validation and calculation aids — **not** legal, tax, customs, or Notified Body conformity advice (§ 2 RDG). Licensed under [Apache-2.0](LICENSE).

---

## Enterprise Security, Zero-Egress Trust Pack & B2B Partner Kit

- **Security & Disclosure Policy:** [SECURITY.md](SECURITY.md) (`support@liebreichsoftware.com` · `<= 24h` acknowledgment / `<= 72h` triage SLA)
- **Art. 28 GDPR AVV & Zero-Egress Security Pack (PDF):** [liebreich-zero-egress-security-avv-2027.pdf](https://liebreichsoftware.com/assets/docs/liebreich-zero-egress-security-avv-2027.pdf)
- **Enterprise CAIQ-Lite v4.0.3 Security Questionnaire (PDF):** [liebreich-enterprise-caiq-lite-2027.pdf](https://liebreichsoftware.com/assets/docs/liebreich-enterprise-caiq-lite-2027.pdf)
- **CycloneDX 1.5 Portfolio SBOM Index (JSON):** [liebreich-sbom-index-2027.json](https://liebreichsoftware.com/assets/docs/liebreich-sbom-index-2027.json)
- **B2B2B Agency, Steuerberater & ERP White-Label Partner Kit (PDF):** [liebreich-b2b2b-agency-api-partner-kit-2027.pdf](https://liebreichsoftware.com/assets/docs/liebreich-b2b2b-agency-api-partner-kit-2027.pdf)
- **Trust Center & Pricing:** [liebreichsoftware.com/trust/](https://liebreichsoftware.com/trust/) · [liebreichsoftware.com/pricing/](https://liebreichsoftware.com/pricing/)

© 2027 Liebreich Software. All rights reserved.
