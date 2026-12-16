# Reporte semanal de vulnerabilidades — 2026-12-10 a 2026-12-16

## Resumen

- KEV agregadas: **5** (catálogo total: 1826; ransomware conocido: 0)
- CVE nuevos publicados: **3537** (rechazados: 28; registros actualizados: 8301)
- Por severidad CVSS: {'HIGH': 1156, 'MEDIUM': 1425, 'CRITICAL': 263, 'LOW': 154, 'SIN_CVSS': 539}  — con CVSS: 84.8%
- SSVC (CISA ADP) explotación PoC/activa: 386; automatizable + impacto total: 108
- EPSS ≥ 10%: 1

## KEV agregadas en la semana

| Fecha | CVE | Proveedor / Producto | Vulnerabilidad | Vence (FCEB) | Ransomware |
|---|---|---|---|---|---|
| 2026-12-10 | CVE-2026-136858 | JetBrains TeamCity | JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability | 2026-12-13 | Unknown |
| 2026-12-10 | CVE-2026-147577 | Fortinet FortiAnalyzer and FortiManager | Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability | 2026-12-13 | Unknown |
| 2026-12-10 | CVE-2026-0342 | Palo Alto Networks PAN-OS | Palo Alto PAN-OS Improper Verification of Cryptographic Signature Vulnerability | 2026-12-24 | Unknown |
| 2026-12-10 | CVE-2026-105519 | Microsoft Windows | Microsoft Windows Improper Resolution of Path Equivalence Vulnerability | 2026-12-13 | Unknown |
| 2026-12-11 | CVE-2026-140097 | Vite Vite | Vite Improper Encoding or Escaping of Output Vulnerability | 2026-12-14 | Unknown |

## CVE críticos (CVSS ≥ 9.0) publicados

| CVE | Score | Proveedor | Producto | CWE | SSVC expl. |
|---|---|---|---|---|---|
| CVE-2025-33021 | 10 | Nokia | ZTS | CWE-20 | none |
| CVE-2026-13403 | 10 | Trellix | Trellix HX Console | CWE-918 | none |
| CVE-2026-149307 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 | poc |
| CVE-2026-149308 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 | poc |
| CVE-2026-149309 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 | poc |
| CVE-2026-149353 | 10 | secunet Security Networks AG | secunet konnektor PTV6 | CWE-1188,CWE-1392 | none |
| CVE-2026-150421 | 10 | WAVLINK | WL-WN570HA1-B | CWE-287,CWE-306 | poc |
| CVE-2026-150454 | 10 | NASA | Core Flight System | CWE-20 | poc |
| CVE-2026-150458 | 10 | BlackVue | K970X Plus | CWE-119,CWE-121 | poc |
| CVE-2026-150795 | 10 | TOTOLINK | A950RG | CWE-119,CWE-121 | poc |
| CVE-2026-151104 | 10 | Fanvil | i16S | CWE-77,CWE-78 |  |
| CVE-2026-151105 | 10 | Fanvil | V64 | CWE-77,CWE-78 | poc |
| CVE-2026-151106 | 10 | BlackVue | K970X Plus | CWE-119,CWE-121 | poc |
| CVE-2026-151116 | 10 | TRENDnet | TEW-635BRM | CWE-119,CWE-787 | poc |
| CVE-2026-151118 | 10 | TRENDnet | TEW-635BRM | CWE-77,CWE-78 | poc |
| CVE-2026-151156 | 10 | Ruijie | ReyeeOS | CWE-77,CWE-78 |  |
| CVE-2026-151302 | 10 | Tenda | W18E | CWE-77,CWE-78 | poc |
| CVE-2026-151568 | 10 | D-Link | DIR-505L | CWE-285,CWE-863 | poc |
| CVE-2026-151571 | 10 | D-Link | DIR-651 | CWE-862,CWE-863 |  |
| CVE-2026-151621 | 10 | Belkin | F7D4301 | CWE-287,CWE-306 |  |
| CVE-2026-151622 | 10 | Linksys | WRT54GL | CWE-287,CWE-306 |  |
| CVE-2026-151623 | 10 | Linksys | E2500 | CWE-287,CWE-306 |  |
| CVE-2026-151937 | 10 | DrayTek | Vigor2962 | CWE-119,CWE-121 | poc |
| CVE-2026-152158 | 10 | Netis | NC63 | CWE-287,CWE-306 | poc |
| CVE-2026-152159 | 10 | Netis | NC63 | CWE-119,CWE-121 | poc |
| CVE-2026-152160 | 10 | Netis | NC63 | CWE-77,CWE-78 |  |
| CVE-2026-152161 | 10 | Netis | NC63 | CWE-77,CWE-78 |  |
| CVE-2026-152163 | 10 | D-Link | DIR-629 | CWE-77,CWE-78 | poc |
| CVE-2026-152164 | 10 | D-Link | AQUILA PRO AI M60 | CWE-77,CWE-78 |  |
| CVE-2026-152979 | 10 | sooperset | mcp-atlassian | CWE-288 |  |
| CVE-2026-77126 | 10 | RTI | Connext Professional | CWE-134 | none |
| CVE-2026-96785 | 10 | dromara | MaxKey | CWE-287 | none |
| CVE-2026-102440 | 9.9 | Bosch | Smart Home SHC2 (BSHC2) | CWE-787 | none |
| CVE-2026-125938 | 9.9 | Sungrow | Logger1000A | CWE-321 | none |
| CVE-2026-127430 | 9.9 | Oracle Corporation | Service Delivery Platform | CWE-306 | none |
| CVE-2026-127470 | 9.9 | Oracle Corporation | Oracle Forms | CWE-306 | none |
| CVE-2026-127506 | 9.9 | Oracle Corporation | Oracle Text | CWE-306 | none |
| CVE-2026-127583 | 9.9 | Oracle Corporation | Oracle Hyperion Calculation Manager | CWE-306 | none |
| CVE-2026-130877 | 9.9 | Red Hat | External Secrets Operator for Red Hat Op | CWE-200 |  |
| CVE-2026-136494 | 9.9 | DALIBO | PostgreSQL Anonymizer | CWE-250 | none |

## Top proveedores (CVE nuevos)

- Apple: 332
- Google: 252
- Oracle Corporation: 156
- Red Hat: 144
- Apache Software Foundation: 93
- Unknown: 49
- lxc: 48
- BaaRai: 44
- n/d: 41
- TYPO3: 39

## Top CWE

- CWE-79: 388
- CWE-863: 204
- CWE-862: 202
- CWE-416: 182
- CWE-22: 105
- CWE-306: 102
- CWE-787: 100
- CWE-78: 100
- CWE-639: 99
- CWE-200: 82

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
    "fetched": 3565,
    "errors": 0
  },
  "epss": {
    "ok": true,
    "scored": 2615
  }
}
```