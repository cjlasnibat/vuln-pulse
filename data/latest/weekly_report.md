# Reporte semanal de vulnerabilidades — 2026-12-02 a 2026-12-08

## Resumen

- KEV agregadas: **5** (catálogo total: 1815; ransomware conocido: 0)
- CVE nuevos publicados: **6527** (rechazados: 62; registros actualizados: 3586)
- Por severidad CVSS: {'MEDIUM': 2383, 'HIGH': 2543, 'CRITICAL': 384, 'LOW': 231, 'SIN_CVSS': 986}  — con CVSS: 84.9%
- SSVC (CISA ADP) explotación PoC/activa: 409; automatizable + impacto total: 136
- EPSS ≥ 10%: 3

## KEV agregadas en la semana

| Fecha | CVE | Proveedor / Producto | Vulnerabilidad | Vence (FCEB) | Ransomware |
|---|---|---|---|---|---|
| 2026-12-03 | CVE-2026-87887 | Acronis Acronis Backup | Acronis Acronis Backup Incorrect Authorization Vulnerability | 2026-12-17 | Unknown |
| 2026-12-04 | CVE-2026-139934 | Microsoft Azure API Management (APIM) | Microsoft Azure API Management Incorrect Authorization Vulnerability | 2026-12-07 | Unknown |
| 2026-12-04 | CVE-2026-80325 | Ping Identity PingIDM | Ping Identity PingIDM Incorrect Permission Assignment for Critical Resource Vulnerability | 2026-12-07 | Unknown |
| 2026-12-04 | CVE-2026-80326 | Ping Identity PingIDM | Ping Identity PingIDM Improper Preservation of Permissions Vulnerability | 2026-12-07 | Unknown |
| 2026-12-07 | CVE-2026-145693 | Microsoft Exchange Server | Microsoft Exchange Server Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) Vulnerability | 2026-12-10 | Unknown |

## CVE críticos (CVSS ≥ 9.0) publicados

| CVE | Score | Proveedor | Producto | CWE | SSVC expl. |
|---|---|---|---|---|---|
| CVE-2026-103934 | 10 | agentfront | enclave | CWE-693 | poc |
| CVE-2026-120164 | 10 | SAP_SE | SAP Kyma API Gateway | CWE-863 | none |
| CVE-2026-120171 | 10 | SAP_SE | SAP Commerce Cloud (yForms) | CWE-494 |  |
| CVE-2026-125690 | 10 | TeamViewer | Full Client |  | none |
| CVE-2026-126124 | 10 | Ivanti | IT Service Management | CWE-502 |  |
| CVE-2026-129311 | 10 | agentfront | enclave | CWE-693 |  |
| CVE-2026-129558 | 10 | Hitachi | JP1/IT Desktop Management 2 - Manager | CWE-121 |  |
| CVE-2026-129559 | 10 | Hitachi | JP1/IT Desktop Management 2 - Manager | CWE-121 |  |
| CVE-2026-129560 | 10 | Hitachi | JP1/IT Desktop Management 2 - Manager | CWE-73 |  |
| CVE-2026-129561 | 10 | Hitachi | JP1/IT Desktop Management 2 - Manager | CWE-89 |  |
| CVE-2026-130526 | 10 | Adobe | ColdFusion 2025 | CWE-611 | none |
| CVE-2026-130609 | 10 | DİA Yazılım Sanayi ve Ticaret A.Ş. | DİA ERP | CWE-502 | none |
| CVE-2026-13136 | 10 | Synology | Synology MailPlus Server | CWE-863 | none |
| CVE-2026-133300 | 10 | Microsoft | Azure Center for SAP Solutions | CWE-863 | none |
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
| CVE-2026-146731 | 10 | D-Link | DCS-931L | CWE-77,CWE-78 | poc |
| CVE-2026-146998 | 10 | MISP | MISP | CWE-787 | none |
| CVE-2026-85282 | 10 | agentfront | enclave | CWE-693,CWE-94 |  |
| CVE-2026-85283 | 10 | agentfront | enclave | CWE-693,CWE-94 |  |
| CVE-2026-96783 | 10 | dromara | MaxKey | CWE-321 |  |
| CVE-2026-96784 | 10 | dromara | MaxKey | CWE-287 | none |
| CVE-2026-97388 | 10 | Sylius | PayPalPlugin | CWE-918 | none |
| CVE-2026-107473 | 9.9 | Hitachi | JP1/Integrated Management 3 - Manager | CWE-918 |  |
| CVE-2026-114765 | 9.9 | Hitachi | Hitachi Advanced Database | CWE-787 |  |
| CVE-2026-115550 | 9.9 | IBM | Langflow OSS | CWE-94 | none |

## Top proveedores (CVE nuevos)

- Microsoft: 1329
- Linux: 1037
- Hitachi: 132
- Mozilla: 126
- Apache Software Foundation: 114
- dotCMS: 107
- Spring: 85
- Dell: 83
- IBM: 82
- MediaTek, Inc.: 79

## Top CWE

- CWE-79: 508
- CWE-416: 374
- CWE-862: 371
- CWE-122: 362
- CWE-863: 243
- CWE-125: 198
- CWE-787: 145
- CWE-22: 145
- CWE-89: 145
- CWE-639: 141

## Estado de fuentes

```json
{
  "kev": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json",
    "catalogVersion": "2026.12.07"
  },
  "cvelist": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/deltaLog.json",
    "fetched": 6589,
    "errors": 0
  },
  "epss": {
    "ok": true,
    "scored": 4423
  }
}
```