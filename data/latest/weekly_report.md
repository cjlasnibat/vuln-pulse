# Reporte semanal de vulnerabilidades — 2026-11-30 a 2026-12-06

## Resumen

- KEV agregadas: **6** (catálogo total: 1814; ransomware conocido: 0)
- CVE nuevos publicados: **5627** (rechazados: 226; registros actualizados: 3900)
- Por severidad CVSS: {'HIGH': 1536, 'LOW': 247, 'MEDIUM': 1792, 'CRITICAL': 295, 'SIN_CVSS': 1757}  — con CVSS: 68.8%
- SSVC (CISA ADP) explotación PoC/activa: 413; automatizable + impacto total: 99
- EPSS ≥ 10%: 3

## KEV agregadas en la semana

| Fecha | CVE | Proveedor / Producto | Vulnerabilidad | Vence (FCEB) | Ransomware |
|---|---|---|---|---|---|
| 2026-11-30 | CVE-2026-125160 | TYPO3 TYPO3 CMS | TYPO3 CMS Information Disclosure Vulnerability | 2026-12-14 | Unknown |
| 2026-11-30 | CVE-2026-61500 | Rejetto HTTP File Server (HFS) | Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability | 2026-12-03 | Unknown |
| 2026-12-03 | CVE-2026-87887 | Acronis Acronis Backup | Acronis Acronis Backup Incorrect Authorization Vulnerability | 2026-12-17 | Unknown |
| 2026-12-04 | CVE-2026-139934 | Microsoft Azure API Management (APIM) | Microsoft Azure API Management Incorrect Authorization Vulnerability | 2026-12-07 | Unknown |
| 2026-12-04 | CVE-2026-80325 | Ping Identity PingIDM | Ping Identity PingIDM Incorrect Permission Assignment for Critical Resource Vulnerability | 2026-12-07 | Unknown |
| 2026-12-04 | CVE-2026-80326 | Ping Identity PingIDM | Ping Identity PingIDM Improper Preservation of Permissions Vulnerability | 2026-12-07 | Unknown |

## CVE críticos (CVSS ≥ 9.0) publicados

| CVE | Score | Proveedor | Producto | CWE | SSVC expl. |
|---|---|---|---|---|---|
| CVE-2026-130609 | 10 | DİA Yazılım Sanayi ve Ticaret A.Ş. | DİA ERP | CWE-502 | none |
| CVE-2026-13136 | 10 | Synology | Synology MailPlus Server | CWE-863 |  |
| CVE-2026-133300 | 10 | Microsoft | Azure Center for SAP Solutions | CWE-863 | none |
| CVE-2026-137285 | 10 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) |  |  |
| CVE-2026-137286 | 10 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) |  |  |
| CVE-2026-138365 | 10 | D-Link | R18 A1 | CWE-119,CWE-121 | poc |
| CVE-2026-138366 | 10 | D-Link | R18 A1 | CWE-119,CWE-121 | poc |
| CVE-2026-138391 | 10 | D-Link | DI-8100 | CWE-119,CWE-122 | poc |
| CVE-2026-138407 | 10 | Beetel | 777VR1 Broadband Router | CWE-287 | poc |
| CVE-2026-138417 | 10 | Tenda | AX9 | CWE-77,CWE-78 | poc |
| CVE-2026-138424 | 10 | TOTOLINK | N350RT | CWE-287,CWE-306 | poc |
| CVE-2026-140263 | 10 | TOTOLINK | X6000R | CWE-287,CWE-306 | poc |
| CVE-2026-141353 | 10 | National Aeronautics and Space Administration (NASA) | Trick Simulation Environment | CWE-306 | none |
| CVE-2026-144884 | 10 | D-Link | DIR-505 | CWE-119,CWE-121 |  |
| CVE-2026-144988 | 10 | TOTOLINK | CA1200-PoE | CWE-287 |  |
| CVE-2026-144990 | 10 | TOTOLINK | CA1200-PoE | CWE-77,CWE-78 |  |
| CVE-2026-144994 | 10 | TOTOLINK | CA1200-PoE | CWE-77,CWE-78 |  |
| CVE-2026-145650 | 10 | pnpm | pnpm | CWE-22 |  |
| CVE-2026-145672 | 10 | BerriAI | litellm | CWE-73 |  |
| CVE-2026-85259 | 10 | Google | Gemini CLI | CWE-78 | none |
| CVE-2026-115550 | 9.9 | IBM | Langflow OSS | CWE-94 | none |
| CVE-2026-115555 | 9.9 | IBM | Langflow OSS | CWE-94 | none |
| CVE-2026-137180 | 9.9 | LanternOps | breeze | CWE-78 | none |
| CVE-2026-137287 | 9.9 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) |  |  |
| CVE-2026-137288 | 9.9 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) |  |  |
| CVE-2026-140094 | 9.9 | Red Hat | Red Hat OpenShift Container Platform 4 | CWE-842 | none |
| CVE-2026-18919 | 9.9 | Synology | Central Management System | CWE-89 |  |
| CVE-2026-19214 | 9.9 | Synology | Central Management System | CWE-89 | none |
| CVE-2026-19215 | 9.9 | Synology | Central Management System | CWE-89 | none |
| CVE-2026-19216 | 9.9 | Synology | Central Management System | CWE-89 | none |
| CVE-2026-45262 | 9.9 | NeoRazorX | facturascripts | CWE-89,CWE-918 | poc |
| CVE-2026-77526 | 9.9 | NeoRazorX | facturascripts | CWE-22,CWE-434 | poc |
| CVE-2026-100051 | 9.8 | Linux | Linux |  |  |
| CVE-2026-100100 | 9.8 | Linux | Linux |  |  |
| CVE-2026-104695 | 9.8 | 3K Yazılım ve Bilişim Sistemleri | Smart Mite Web Konsol | CWE-89 | none |
| CVE-2026-105103 | 9.8 | Elinktek | UZ801 4G LTE USB Dongle | CWE-912 |  |
| CVE-2026-105104 | 9.8 | Elinktek | UZ801 4G LTE USB Dongle | CWE-798 |  |
| CVE-2026-108122 | 9.8 | Red Hat | Red Hat Enterprise Linux 10 | CWE-798 | none |
| CVE-2026-108183 | 9.8 | IBM | i | CWE-862 | none |
| CVE-2026-112162 | 9.8 | Apache Software Foundation | Apache OpenMeetings | CWE-288 | none |

## Top proveedores (CVE nuevos)

- Linux: 1948
- Apache Software Foundation: 155
- dotCMS: 107
- Dell: 106
- Spring: 86
- Google: 85
- IBM: 83
- Red Hat: 81
- Drupal: 45
- n/a: 37

## Top CWE

- CWE-79: 458
- CWE-862: 320
- CWE-863: 182
- CWE-89: 126
- CWE-639: 125
- CWE-22: 114
- CWE-918: 111
- CWE-770: 89
- CWE-78: 80
- CWE-200: 76

## Estado de fuentes

```json
{
  "kev": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json",
    "catalogVersion": "2026.12.04"
  },
  "cvelist": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/deltaLog.json",
    "fetched": 5853,
    "errors": 0
  },
  "epss": {
    "ok": true,
    "scored": 4421
  }
}
```