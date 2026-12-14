# Reporte semanal de vulnerabilidades — 2026-12-07 a 2026-12-13

## Resumen

- KEV agregadas: **12** (catálogo total: 1826; ransomware conocido: 1)
- CVE nuevos publicados: **5892** (rechazados: 43; registros actualizados: 6751)
- Por severidad CVSS: {'MEDIUM': 2230, 'LOW': 187, 'SIN_CVSS': 327, 'HIGH': 2643, 'CRITICAL': 505}  — con CVSS: 94.5%
- SSVC (CISA ADP) explotación PoC/activa: 419; automatizable + impacto total: 180
- EPSS ≥ 10%: 7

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
| 2026-12-11 | CVE-2026-140097 | Vite Vite | Vite Improper Encoding or Escaping of Output Vulnerability | 2026-12-14 | Unknown |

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
| CVE-2026-145858 | 10 | Edimax | BR-6288ACL | CWE-77,CWE-78 | poc |
| CVE-2026-145892 | 10 | D-Link | DCS-6501LH | CWE-119,CWE-121 | poc |
| CVE-2026-145893 | 10 | D-Link | DCS-6501LH | CWE-119,CWE-121 | poc |
| CVE-2026-145894 | 10 | D-Link | DCS-6501LH | CWE-119,CWE-121 | poc |
| CVE-2026-146731 | 10 | D-Link | DCS-931L | CWE-77,CWE-78 | poc |
| CVE-2026-146998 | 10 | MISP | MISP | CWE-787 | none |
| CVE-2026-147482 | 10 | ABUS | Secvest | CWE-119,CWE-121 | poc |
| CVE-2026-148955 | 10 | D-Link | DIR-2150 | CWE-77,CWE-78 | poc |
| CVE-2026-149307 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 |  |
| CVE-2026-149308 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 | poc |
| CVE-2026-149309 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 |  |
| CVE-2026-150421 | 10 | WAVLINK | WL-WN570HA1-B | CWE-287,CWE-306 |  |
| CVE-2026-150454 | 10 | NASA | Core Flight System | CWE-20 |  |
| CVE-2026-150458 | 10 | BlackVue | K970X Plus | CWE-119,CWE-121 |  |
| CVE-2026-85282 | 10 | agentfront | enclave | CWE-693,CWE-94 | none |
| CVE-2026-85283 | 10 | agentfront | enclave | CWE-693,CWE-94 | none |
| CVE-2026-96783 | 10 | dromara | MaxKey | CWE-321 | poc |
| CVE-2026-96784 | 10 | dromara | MaxKey | CWE-287 | none |
| CVE-2026-96785 | 10 | dromara | MaxKey | CWE-287 |  |
| CVE-2026-97388 | 10 | Sylius | PayPalPlugin | CWE-918 | none |
| CVE-2026-107473 | 9.9 | Hitachi | JP1/Integrated Management 3 - Manager | CWE-918 | none |
| CVE-2026-114765 | 9.9 | Hitachi | Hitachi Advanced Database | CWE-787 | none |
| CVE-2026-124957 | 9.9 | Red Hat | Migration Toolkit for Virtualization | CWE-863 |  |
| CVE-2026-125938 | 9.9 | Sungrow | Logger1000A | CWE-321 |  |
| CVE-2026-128839 | 9.9 | Unknown | Sirat Demo Importer | CWE-94 | none |
| CVE-2026-130877 | 9.9 | Red Hat | External Secrets Operator for Red Hat Op | CWE-200 |  |
| CVE-2026-133354 | 9.9 | Red Hat | Red Hat OpenShift Container Platform 5.0 | CWE-266 | none |
| CVE-2026-136494 | 9.9 | DALIBO | PostgreSQL Anonymizer | CWE-250 |  |

## Top proveedores (CVE nuevos)

- Microsoft: 1328
- Google: 547
- Hitachi: 137
- Adobe: 130
- Mozilla: 124
- Unknown: 114
- Red Hat: 95
- openemr: 88
- n/d: 52
- lxc: 48

## Top CWE

- CWE-416: 549
- CWE-79: 504
- CWE-122: 390
- CWE-862: 349
- CWE-863: 302
- CWE-125: 247
- CWE-22: 171
- CWE-787: 155
- CWE-639: 152
- CWE-200: 129

## Estado de fuentes

```json
{
  "kev": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json",
    "catalogVersion": "2026.12.11"
  },
  "cvelist": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/deltaLog.json",
    "fetched": 5935,
    "errors": 0
  },
  "epss": {
    "ok": true,
    "scored": 5787
  }
}
```