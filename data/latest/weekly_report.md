# Reporte semanal de vulnerabilidades — 2026-12-09 a 2026-12-15

## Resumen

- KEV agregadas: **11** (catálogo total: 1826; ransomware conocido: 1)
- CVE nuevos publicados: **3377** (rechazados: 38; registros actualizados: 7524)
- Por severidad CVSS: {'MEDIUM': 1394, 'HIGH': 1160, 'CRITICAL': 250, 'LOW': 151, 'SIN_CVSS': 422}  — con CVSS: 87.5%
- SSVC (CISA ADP) explotación PoC/activa: 339; automatizable + impacto total: 77
- EPSS ≥ 10%: 3

## KEV agregadas en la semana

| Fecha | CVE | Proveedor / Producto | Vulnerabilidad | Vence (FCEB) | Ransomware |
|---|---|---|---|---|---|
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
| CVE-2026-118044 | 10 | Unknown | Black-Desk | CWE-89 | none |
| CVE-2026-13403 | 10 | Trellix | Trellix HX Console | CWE-918 |  |
| CVE-2026-148955 | 10 | D-Link | DIR-2150 | CWE-77,CWE-78 | poc |
| CVE-2026-149307 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 | poc |
| CVE-2026-149308 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 | poc |
| CVE-2026-149309 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 |  |
| CVE-2026-150421 | 10 | WAVLINK | WL-WN570HA1-B | CWE-287,CWE-306 |  |
| CVE-2026-150454 | 10 | NASA | Core Flight System | CWE-20 |  |
| CVE-2026-150458 | 10 | BlackVue | K970X Plus | CWE-119,CWE-121 |  |
| CVE-2026-150795 | 10 | TOTOLINK | A950RG | CWE-119,CWE-121 |  |
| CVE-2026-151104 | 10 | Fanvil | i16S | CWE-77,CWE-78 |  |
| CVE-2026-151105 | 10 | Fanvil | V64 | CWE-77,CWE-78 |  |
| CVE-2026-151106 | 10 | BlackVue | K970X Plus | CWE-119,CWE-121 | poc |
| CVE-2026-151116 | 10 | TRENDnet | TEW-635BRM | CWE-119,CWE-787 |  |
| CVE-2026-151118 | 10 | TRENDnet | TEW-635BRM | CWE-77,CWE-78 | poc |
| CVE-2026-151156 | 10 | Ruijie | ReyeeOS | CWE-77,CWE-78 |  |
| CVE-2026-151302 | 10 | Tenda | W18E | CWE-77,CWE-78 | poc |
| CVE-2026-151568 | 10 | D-Link | DIR-505L | CWE-285,CWE-863 |  |
| CVE-2026-96785 | 10 | dromara | MaxKey | CWE-287 |  |
| CVE-2026-124957 | 9.9 | Red Hat | Migration Toolkit for Virtualization | CWE-863 |  |
| CVE-2026-125938 | 9.9 | Sungrow | Logger1000A | CWE-321 |  |
| CVE-2026-128839 | 9.9 | Unknown | Sirat Demo Importer | CWE-94 | none |
| CVE-2026-130877 | 9.9 | Red Hat | External Secrets Operator for Red Hat Op | CWE-200 |  |
| CVE-2026-136494 | 9.9 | DALIBO | PostgreSQL Anonymizer | CWE-250 |  |
| CVE-2026-136498 | 9.9 | DALIBO | PostgreSQL Anonymizer | CWE-427 |  |
| CVE-2026-137009 | 9.9 | hestiacp | hestiacp | CWE-78,CWE-88 |  |
| CVE-2026-144060 | 9.9 | Pdfcrowd Dev Team | Save as PDF | CWE-434 | none |
| CVE-2026-150496 | 9.9 | Red Hat | OpenShift Lightspeed | CWE-269 |  |
| CVE-2026-151681 | 9.9 | Red Hat | Self-service automation portal 2 | CWE-269 |  |
| CVE-2026-28333 | 9.9 | SolarWinds | Web Help Desk | CWE-749 | none |
| CVE-2026-62261 | 9.9 | OpenIdentityPlatform | OpenAM | CWE-693,CWE-913 | none |
| CVE-2026-63631 | 9.9 | kubeflow | hub | CWE-668,CWE-862 | none |
| CVE-2026-83824 | 9.9 | inex | IXP-Manager | CWE-1336,CWE-94 | none |
| CVE-2026-84454 | 9.9 | PicPeak | picpeak | CWE-284 | none |
| CVE-2026-84979 | 9.9 | hestiacp | hestiacp | CWE-78 |  |
| CVE-2026-84981 | 9.9 | hestiacp | hestiacp | CWE-78,CWE-95 |  |
| CVE-2026-84984 | 9.9 | hestiacp | hestiacp | CWE-78,CWE-94 | none |
| CVE-2026-93415 | 9.9 | taylanbakircioglu | haproxy-openmanager | CWE-78,CWE-862 | none |
| CVE-2025-8387 | 9.8 | PX-lab | Zombify | CWE-434 | none |
| CVE-2026-116625 | 9.8 | dgamoni | LocateAndFilter | CWE-434 | none |

## Top proveedores (CVE nuevos)

- Apple: 332
- Unknown: 114
- Red Hat: 107
- openemr: 88
- Apache Software Foundation: 66
- n/d: 49
- lxc: 48
- BaaRai: 44
- siyuan-note: 31
- Drupal: 31

## Top CWE

- CWE-79: 439
- CWE-862: 243
- CWE-863: 186
- CWE-639: 129
- CWE-22: 122
- CWE-78: 108
- CWE-918: 85
- CWE-89: 76
- CWE-94: 75
- CWE-787: 73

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
    "fetched": 3415,
    "errors": 0
  },
  "epss": {
    "ok": true,
    "scored": 2497
  }
}
```