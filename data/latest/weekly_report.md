# Reporte semanal de vulnerabilidades — 2026-12-05 a 2026-12-11

## Resumen

- KEV agregadas: **11** (catálogo total: 1825; ransomware conocido: 1)
- CVE nuevos publicados: **6233** (rechazados: 43; registros actualizados: 6879)
- Por severidad CVSS: {'SIN_CVSS': 591, 'HIGH': 2688, 'MEDIUM': 2280, 'CRITICAL': 486, 'LOW': 188}  — con CVSS: 90.5%
- SSVC (CISA ADP) explotación PoC/activa: 419; automatizable + impacto total: 185
- EPSS ≥ 10%: 4

## KEV agregadas en la semana

| Fecha | CVE | Proveedor / Producto | Vulnerabilidad | Vence (FCEB) | Ransomware |
|---|---|---|---|---|---|
| 2026-12-07 | CVE-2026-145693 | Microsoft Exchange Server | Microsoft Exchange Server Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) Vulnerability | 2026-12-10 | Unknown |
| 2026-12-09 | CVE-2026-23871 | Meta Platforms WhatsApp | Meta Platforms WhatsApp Improper Input Validation Vulnerability | 2026-12-23 | Unknown |
| 2026-12-09 | CVE-2026-52910 | Linux Kernel | Linux Kernel BPF Reuseport Race Condition Vulnerability | 2026-12-12 | Unknown |
| 2026-12-09 | CVE-2026-142748 | Microsoft .NET Framework | Microsoft .NET Framework Code Injection Vulnerability | 2026-12-12 | Known |
| 2026-12-09 | CVE-2026-145717 | F5 BIG-IP APM | F5 BIG-IP APM Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') Vulnerability | 2026-12-12 | Unknown |
| 2026-12-09 | CVE-2026-144435 | F5 AI Guardrails and Red Team | F5 AI Guardrails and Red Team Server-Side Request Forgery Vulnerability | 2026-12-23 | Unknown |
| 2026-12-09 | CVE-2026-131530 | Cisco Secure Email Gateway | Cisco Secure Email Gateway Improper Neutralization of Directives in Dynamically Evaluated Code Vulnerability | 2026-12-12 | Unknown |
| 2026-12-10 | CVE-2026-136858 | JetBrains TeamCity | JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability | 2026-12-13 | Unknown |
| 2026-12-10 | CVE-2026-147577 | Fortinet FortiAnalyzer and FortiManager | Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability | 2026-12-13 | Unknown |
| 2026-12-10 | CVE-2026-0342 | Palo Alto Networks PAN-OS | Palo Alto PAN-OS Improper Verification of Cryptographic Signature Vulnerability | 2026-12-24 | Unknown |
| 2026-12-10 | CVE-2026-105519 | Microsoft Windows | Microsoft Windows Improper Resolution of Path Equivalence Vulnerability | 2026-12-13 | Unknown |

## CVE críticos (CVSS ≥ 9.0) publicados

| CVE | Score | Proveedor | Producto | CWE | SSVC expl. |
|---|---|---|---|---|---|
| CVE-2026-103934 | 10 | agentfront | enclave | CWE-693 | poc |
| CVE-2026-118044 | 10 | Unknown | Black-Desk | CWE-89 | none |
| CVE-2026-120164 | 10 | SAP_SE | SAP Kyma API Gateway | CWE-863 | none |
| CVE-2026-120171 | 10 | SAP_SE | SAP Commerce Cloud (yForms) | CWE-494 | none |
| CVE-2026-125690 | 10 | TeamViewer | Full Client |  | none |
| CVE-2026-126124 | 10 | Ivanti | IT Service Management | CWE-502 | none |
| CVE-2026-129311 | 10 | agentfront | enclave | CWE-693 | poc |
| CVE-2026-129558 | 10 | Hitachi | JP1/IT Desktop Management 2 - Manager | CWE-121 | none |
| CVE-2026-129559 | 10 | Hitachi | JP1/IT Desktop Management 2 - Manager | CWE-121 | none |
| CVE-2026-129560 | 10 | Hitachi | JP1/IT Desktop Management 2 - Manager | CWE-73 | none |
| CVE-2026-129561 | 10 | Hitachi | JP1/IT Desktop Management 2 - Manager | CWE-89 | none |
| CVE-2026-130526 | 10 | Adobe | ColdFusion 2025 | CWE-611 | none |
| CVE-2026-144988 | 10 | TOTOLINK | CA1200-PoE | CWE-287 | poc |
| CVE-2026-144990 | 10 | TOTOLINK | CA1200-PoE | CWE-77,CWE-78 | poc |
| CVE-2026-144994 | 10 | TOTOLINK | CA1200-PoE | CWE-77,CWE-78 | poc |
| CVE-2026-145650 | 10 | pnpm | pnpm | CWE-22 | poc |
| CVE-2026-145672 | 10 | BerriAI | litellm | CWE-73 | none |
| CVE-2026-145767 | 10 | Edimax | BR-6288ACL | CWE-74,CWE-77 | poc |
| CVE-2026-145768 | 10 | Edimax | BR-6288ACL | CWE-77,CWE-78 | poc |
| CVE-2026-145769 | 10 | Edimax | BR-6288ACL | CWE-77,CWE-78 | poc |
| CVE-2026-145770 | 10 | Edimax | BR-6288ACL | CWE-74,CWE-77 | poc |
| CVE-2026-145771 | 10 | Edimax | BR-6288ACL | CWE-77,CWE-78 | poc |
| CVE-2026-145858 | 10 | Edimax | BR-6288ACL | CWE-77,CWE-78 | poc |
| CVE-2026-145892 | 10 | D-Link | DCS-6501LH | CWE-119,CWE-121 | poc |
| CVE-2026-145893 | 10 | D-Link | DCS-6501LH | CWE-119,CWE-121 | poc |
| CVE-2026-145894 | 10 | D-Link | DCS-6501LH | CWE-119,CWE-121 | poc |
| CVE-2026-146731 | 10 | D-Link | DCS-931L | CWE-77,CWE-78 | poc |
| CVE-2026-146998 | 10 | MISP | MISP | CWE-787 | none |
| CVE-2026-147482 | 10 | ABUS | Secvest | CWE-119,CWE-121 | poc |
| CVE-2026-148955 | 10 | D-Link | DIR-2150 | CWE-77,CWE-78 | poc |
| CVE-2026-149307 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 |  |
| CVE-2026-149308 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 |  |
| CVE-2026-149309 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 |  |
| CVE-2026-85282 | 10 | agentfront | enclave | CWE-693,CWE-94 | none |
| CVE-2026-85283 | 10 | agentfront | enclave | CWE-693,CWE-94 | none |
| CVE-2026-96783 | 10 | dromara | MaxKey | CWE-321 | poc |
| CVE-2026-96784 | 10 | dromara | MaxKey | CWE-287 | none |
| CVE-2026-96785 | 10 | dromara | MaxKey | CWE-287 |  |
| CVE-2026-97388 | 10 | Sylius | PayPalPlugin | CWE-918 | none |
| CVE-2026-107473 | 9.9 | Hitachi | JP1/Integrated Management 3 - Manager | CWE-918 |  |

## Top proveedores (CVE nuevos)

- Microsoft: 1328
- Google: 547
- Linux: 356
- Hitachi: 137
- Adobe: 130
- Mozilla: 124
- Unknown: 123
- openemr: 85
- MediaTek, Inc.: 79
- Red Hat: 73

## Top CWE

- CWE-79: 587
- CWE-416: 557
- CWE-862: 400
- CWE-122: 391
- CWE-863: 273
- CWE-125: 233
- CWE-787: 172
- CWE-22: 153
- CWE-639: 145
- CWE-200: 124

## Estado de fuentes

```json
{
  "kev": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json",
    "catalogVersion": "2026.12.10"
  },
  "cvelist": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/deltaLog.json",
    "fetched": 6276,
    "errors": 0
  },
  "epss": {
    "ok": true,
    "scored": 5580
  }
}
```