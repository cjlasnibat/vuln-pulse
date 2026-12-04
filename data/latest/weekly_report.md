# Reporte semanal de vulnerabilidades — 2026-11-28 a 2026-12-04

## Resumen

- KEV agregadas: **3** (catálogo total: 1811; ransomware conocido: 0)
- CVE nuevos publicados: **4894** (rechazados: 220; registros actualizados: 3660)
- Por severidad CVSS: {'MEDIUM': 1479, 'HIGH': 1246, 'LOW': 218, 'CRITICAL': 268, 'SIN_CVSS': 1683}  — con CVSS: 65.6%
- SSVC (CISA ADP) explotación PoC/activa: 486; automatizable + impacto total: 98
- EPSS ≥ 10%: 3

## KEV agregadas en la semana

| Fecha | CVE | Proveedor / Producto | Vulnerabilidad | Vence (FCEB) | Ransomware |
|---|---|---|---|---|---|
| 2026-11-30 | CVE-2026-125160 | TYPO3 TYPO3 CMS | TYPO3 CMS Information Disclosure Vulnerability | 2026-12-14 | Unknown |
| 2026-11-30 | CVE-2026-61500 | Rejetto HTTP File Server (HFS) | Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability | 2026-12-03 | Unknown |
| 2026-12-03 | CVE-2026-87887 | Acronis Acronis Backup | Acronis Acronis Backup Incorrect Authorization Vulnerability | 2026-12-17 | Unknown |

## CVE críticos (CVSS ≥ 9.0) publicados

| CVE | Score | Proveedor | Producto | CWE | SSVC expl. |
|---|---|---|---|---|---|
| CVE-2026-130609 | 10 | DİA Yazılım Sanayi ve Ticaret A.Ş. | DİA ERP | CWE-502 |  |
| CVE-2026-13136 | 10 | Synology | Synology MailPlus Server | CWE-863 |  |
| CVE-2026-133300 | 10 | Microsoft | Azure Center for SAP Solutions | CWE-863 | none |
| CVE-2026-137285 | 10 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) |  |  |
| CVE-2026-137286 | 10 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) |  |  |
| CVE-2026-138005 | 10 | TRENDnet | TEW-751DR | CWE-77,CWE-78 | poc |
| CVE-2026-138082 | 10 | Tenda | AC10U | CWE-77,CWE-78 | poc |
| CVE-2026-138090 | 10 | Tenda | AC10U | CWE-77,CWE-78 | poc |
| CVE-2026-138091 | 10 | Tenda | AC10U | CWE-287,CWE-306 | poc |
| CVE-2026-138165 | 10 | D-Link | R15 | CWE-77,CWE-78 | poc |
| CVE-2026-138223 | 10 | David-Crty | Databasement | CWE-1336,CWE-791 | none |
| CVE-2026-138225 | 10 | D-Link | R95 | CWE-77,CWE-78 | poc |
| CVE-2026-138226 | 10 | D-Link | R95 | CWE-77,CWE-78 | poc |
| CVE-2026-138227 | 10 | D-Link | R95 | CWE-77,CWE-78 | poc |
| CVE-2026-138274 | 10 | Tenda | W12 | CWE-287 | poc |
| CVE-2026-138278 | 10 | D-Link | DIR-X1860Z | CWE-119,CWE-121 | poc |
| CVE-2026-138279 | 10 | D-Link | DIR-X1860Z | CWE-77,CWE-78 | poc |
| CVE-2026-138280 | 10 | Tenda | FH1201 | CWE-287 | poc |
| CVE-2026-138286 | 10 | ComputerUseAgent | AutoCua | CWE-287 | none |
| CVE-2026-138287 | 10 | D-Link | DSL-2640B | CWE-77,CWE-78 | poc |
| CVE-2026-138288 | 10 | D-Link | DSL-2640B | CWE-77,CWE-78 | poc |
| CVE-2026-138290 | 10 | D-Link | DSL-2640B | CWE-77,CWE-78 | poc |
| CVE-2026-138355 | 10 | D-Link | R95 | CWE-77,CWE-78 | poc |
| CVE-2026-138361 | 10 | D-Link | R18 | CWE-119,CWE-121 | poc |
| CVE-2026-138362 | 10 | D-Link | R18 A1 | CWE-119,CWE-121 | poc |
| CVE-2026-138365 | 10 | D-Link | R18 A1 | CWE-119,CWE-121 | poc |
| CVE-2026-138366 | 10 | D-Link | R18 A1 | CWE-119,CWE-121 | poc |
| CVE-2026-138391 | 10 | D-Link | DI-8100 | CWE-119,CWE-122 | poc |
| CVE-2026-138407 | 10 | Beetel | 777VR1 Broadband Router | CWE-287 | poc |
| CVE-2026-138417 | 10 | Tenda | AX9 | CWE-77,CWE-78 | poc |
| CVE-2026-138424 | 10 | TOTOLINK | N350RT | CWE-287,CWE-306 | poc |
| CVE-2026-140263 | 10 | TOTOLINK | X6000R | CWE-287,CWE-306 | poc |
| CVE-2026-141353 | 10 | National Aeronautics and Space Administration (NASA) | Trick Simulation Environment | CWE-306 | none |
| CVE-2026-85259 | 10 | Google | Gemini CLI | CWE-78 | none |
| CVE-2026-115550 | 9.9 | IBM | Langflow OSS | CWE-94 | none |
| CVE-2026-115555 | 9.9 | IBM | Langflow OSS | CWE-94 | none |
| CVE-2026-137180 | 9.9 | LanternOps | breeze | CWE-78 | none |
| CVE-2026-137287 | 9.9 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) |  |  |
| CVE-2026-137288 | 9.9 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) |  |  |
| CVE-2026-140094 | 9.9 | Red Hat | Red Hat OpenShift Container Platform 4 | CWE-842 | none |

## Top proveedores (CVE nuevos)

- Linux: 1885
- Apache Software Foundation: 146
- Spring: 86
- Google: 86
- IBM: 83
- Dell: 79
- Red Hat: 77
- n/a: 44
- itsourcecode: 32
- isaacs: 32

## Top CWE

- CWE-79: 238
- CWE-862: 206
- CWE-863: 134
- CWE-89: 126
- CWE-639: 104
- CWE-22: 104
- CWE-918: 99
- CWE-78: 88
- CWE-770: 83
- CWE-74: 82

## Estado de fuentes

```json
{
  "kev": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json",
    "catalogVersion": "2026.12.03"
  },
  "cvelist": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/deltaLog.json",
    "fetched": 5114,
    "errors": 0
  },
  "epss": {
    "ok": true,
    "scored": 4647
  }
}
```