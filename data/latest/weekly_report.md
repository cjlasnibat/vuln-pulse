# Reporte semanal de vulnerabilidades — 2026-12-01 a 2026-12-07

## Resumen

- KEV agregadas: **4** (catálogo total: 1814; ransomware conocido: 0)
- CVE nuevos publicados: **4815** (rechazados: 70; registros actualizados: 3407)
- Por severidad CVSS: {'MEDIUM': 1898, 'HIGH': 1472, 'LOW': 231, 'CRITICAL': 280, 'SIN_CVSS': 934}  — con CVSS: 80.6%
- SSVC (CISA ADP) explotación PoC/activa: 437; automatizable + impacto total: 109
- EPSS ≥ 10%: 1

## KEV agregadas en la semana

| Fecha | CVE | Proveedor / Producto | Vulnerabilidad | Vence (FCEB) | Ransomware |
|---|---|---|---|---|---|
| 2026-12-03 | CVE-2026-87887 | Acronis Acronis Backup | Acronis Acronis Backup Incorrect Authorization Vulnerability | 2026-12-17 | Unknown |
| 2026-12-04 | CVE-2026-139934 | Microsoft Azure API Management (APIM) | Microsoft Azure API Management Incorrect Authorization Vulnerability | 2026-12-07 | Unknown |
| 2026-12-04 | CVE-2026-80325 | Ping Identity PingIDM | Ping Identity PingIDM Incorrect Permission Assignment for Critical Resource Vulnerability | 2026-12-07 | Unknown |
| 2026-12-04 | CVE-2026-80326 | Ping Identity PingIDM | Ping Identity PingIDM Improper Preservation of Permissions Vulnerability | 2026-12-07 | Unknown |

## CVE críticos (CVSS ≥ 9.0) publicados

| CVE | Score | Proveedor | Producto | CWE | SSVC expl. |
|---|---|---|---|---|---|
| CVE-2026-125690 | 10 | TeamViewer | Full Client |  |  |
| CVE-2026-130609 | 10 | DİA Yazılım Sanayi ve Ticaret A.Ş. | DİA ERP | CWE-502 | none |
| CVE-2026-13136 | 10 | Synology | Synology MailPlus Server | CWE-863 |  |
| CVE-2026-133300 | 10 | Microsoft | Azure Center for SAP Solutions | CWE-863 | none |
| CVE-2026-137285 | 10 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) | CWE-798 | none |
| CVE-2026-137286 | 10 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) | CWE-798 | none |
| CVE-2026-140263 | 10 | TOTOLINK | X6000R | CWE-287,CWE-306 | poc |
| CVE-2026-141353 | 10 | National Aeronautics and Space Administration (NASA) | Trick Simulation Environment | CWE-306 | none |
| CVE-2026-144884 | 10 | D-Link | DIR-505 | CWE-119,CWE-121 |  |
| CVE-2026-144988 | 10 | TOTOLINK | CA1200-PoE | CWE-287 | poc |
| CVE-2026-144990 | 10 | TOTOLINK | CA1200-PoE | CWE-77,CWE-78 |  |
| CVE-2026-144994 | 10 | TOTOLINK | CA1200-PoE | CWE-77,CWE-78 | poc |
| CVE-2026-145650 | 10 | pnpm | pnpm | CWE-22 |  |
| CVE-2026-145672 | 10 | BerriAI | litellm | CWE-73 | none |
| CVE-2026-145767 | 10 | Edimax | BR-6288ACL | CWE-74,CWE-77 |  |
| CVE-2026-145768 | 10 | Edimax | BR-6288ACL | CWE-77,CWE-78 | poc |
| CVE-2026-145769 | 10 | Edimax | BR-6288ACL | CWE-77,CWE-78 |  |
| CVE-2026-145770 | 10 | Edimax | BR-6288ACL | CWE-74,CWE-77 | poc |
| CVE-2026-145771 | 10 | Edimax | BR-6288ACL | CWE-77,CWE-78 |  |
| CVE-2026-145858 | 10 | Edimax | BR-6288ACL | CWE-77,CWE-78 |  |
| CVE-2026-145892 | 10 | D-Link | DCS-6501LH | CWE-119,CWE-121 | poc |
| CVE-2026-145893 | 10 | D-Link | DCS-6501LH | CWE-119,CWE-121 |  |
| CVE-2026-145894 | 10 | D-Link | DCS-6501LH | CWE-119,CWE-121 | poc |
| CVE-2026-85259 | 10 | Google | Gemini CLI | CWE-78 | none |
| CVE-2026-96783 | 10 | dromara | MaxKey | CWE-321 |  |
| CVE-2026-96784 | 10 | dromara | MaxKey | CWE-287 |  |
| CVE-2026-97388 | 10 | Sylius | PayPalPlugin | CWE-918 | none |
| CVE-2026-115550 | 9.9 | IBM | Langflow OSS | CWE-94 | none |
| CVE-2026-115555 | 9.9 | IBM | Langflow OSS | CWE-94 | none |
| CVE-2026-137287 | 9.9 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) | CWE-269 | none |
| CVE-2026-137288 | 9.9 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) | CWE-77 | none |
| CVE-2026-18919 | 9.9 | Synology | Central Management System | CWE-89 |  |
| CVE-2026-19214 | 9.9 | Synology | Central Management System | CWE-89 | none |
| CVE-2026-19215 | 9.9 | Synology | Central Management System | CWE-89 | none |
| CVE-2026-19216 | 9.9 | Synology | Central Management System | CWE-89 | none |
| CVE-2026-45262 | 9.9 | NeoRazorX | facturascripts | CWE-89,CWE-918 | poc |
| CVE-2026-77526 | 9.9 | NeoRazorX | facturascripts | CWE-22,CWE-434 | poc |
| CVE-2026-104695 | 9.8 | 3K Yazılım ve Bilişim Sistemleri | Smart Mite Web Konsol | CWE-89 | none |
| CVE-2026-105103 | 9.8 | Elinktek | UZ801 4G LTE USB Dongle | CWE-912 |  |
| CVE-2026-105104 | 9.8 | Elinktek | UZ801 4G LTE USB Dongle | CWE-798 |  |

## Top proveedores (CVE nuevos)

- Linux: 1037
- Apache Software Foundation: 118
- Google: 114
- dotCMS: 107
- Dell: 92
- Spring: 85
- IBM: 83
- MediaTek, Inc.: 79
- Red Hat: 61
- joomboost.com: 49

## Top CWE

- CWE-79: 471
- CWE-862: 340
- CWE-863: 180
- CWE-639: 131
- CWE-22: 130
- CWE-89: 115
- CWE-918: 113
- CWE-770: 88
- CWE-787: 80
- CWE-200: 77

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
    "fetched": 4885,
    "errors": 0
  },
  "epss": {
    "ok": true,
    "scored": 4501
  }
}
```