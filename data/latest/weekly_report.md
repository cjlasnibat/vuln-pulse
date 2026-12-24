# Reporte semanal de vulnerabilidades — 2026-12-18 a 2026-12-24

## Resumen

- KEV agregadas: **16** (catálogo total: 1867; ransomware conocido: 0)
- CVE nuevos publicados: **4016** (rechazados: 28; registros actualizados: 6940)
- Por severidad CVSS: {'LOW': 160, 'MEDIUM': 1679, 'HIGH': 1247, 'CRITICAL': 336, 'SIN_CVSS': 594}  — con CVSS: 85.2%
- SSVC (CISA ADP) explotación PoC/activa: 539; automatizable + impacto total: 160
- EPSS ≥ 10%: 0

## KEV agregadas en la semana

| Fecha | CVE | Proveedor / Producto | Vulnerabilidad | Vence (FCEB) | Ransomware |
|---|---|---|---|---|---|
| 2026-12-18 | CVE-2026-152070 | Acronis Acronis Backup | Acronis Backup Improper Authorization Vulnerability | 2027-01-01 | Unknown |
| 2026-12-18 | CVE-2026-152079 | Acronis Acronis Backup | Acronis Backup OS Command Injection Vulnerability | 2027-01-01 | Unknown |
| 2026-12-18 | CVE-2026-146888 | Mitel MiCollab | Mitel MiCollab OS Command Injection Vulnerability | 2026-12-21 | Unknown |
| 2026-12-18 | CVE-2026-146879 | Mitel MiCollab | Mitel MiCollab Use of Hard-coded Credentials Vulnerability | 2026-12-21 | Unknown |
| 2026-12-18 | CVE-2026-146868 | Mitel MiCollab and MiVoice | Mitel MiCollab and MiVoice Unrestricted Upload of File with Dangerous Type Vulnerability | 2026-12-21 | Unknown |
| 2026-12-18 | CVE-2026-146859 | Mitel MiCollab | Mitel MiCollab OS Command Injection Vulnerability | 2026-12-21 | Unknown |
| 2026-12-18 | CVE-2026-146857 | Mitel MiCollab | Mitel MiCollab SQL Injection Vulnerability | 2026-12-21 | Unknown |
| 2026-12-18 | CVE-2026-155117 | Mitel MiCollab | Mitel MiCollab Untrusted Search Path Vulnerability | 2026-12-21 | Unknown |
| 2026-12-18 | CVE-2026-155111 | Mitel MiCollab | Mitel MiCollab Initialization of a Resource with an Insecure Default Vulnerability | 2026-12-21 | Unknown |
| 2026-12-18 | CVE-2026-155112 | Mitel MiCollab | Mitel MiCollab OS Command Injection Vulnerability | 2026-12-21 | Unknown |
| 2026-12-22 | CVE-2026-138442 | ServiceNow ServiceNow AI Platform | ServiceNow AI Platform Unsafe Reflection Vulnerability | 2026-12-25 | Unknown |
| 2026-12-22 | CVE-2026-145459 | Apple iOS and iPadOS | Apple iOS and iPadOS SQL Injection Vulnerability | 2026-12-25 | Unknown |
| 2026-12-23 | CVE-2026-156442 | Quantum CatDV | Quantum CatDV Server Improper Neutralization of Special Elements used in an SQL Command Vulnerability | 2026-12-26 | Unknown |
| 2026-12-23 | CVE-2026-156441 | Quantum CatDV | Quantum CatDV Server Missing Authentication for Critical Function Vulnerability | 2026-12-26 | Unknown |
| 2026-12-23 | CVE-2026-125615 | Six Apart Movable Type | Six Apart Movable Type OS Command Injection Vulnerability | 2026-12-26 | Unknown |
| 2026-12-23 | CVE-2026-144980 | Six Apart Movable Type | Six Apart Movable Type Observable Discrepancy Vulnerability | 2026-12-26 | Unknown |

## CVE críticos (CVSS ≥ 9.0) publicados

| CVE | Score | Proveedor | Producto | CWE | SSVC expl. |
|---|---|---|---|---|---|
| CVE-2026-102659 | 10 | pheditor | pheditor | CWE-1392 | poc |
| CVE-2026-102738 | 10 | ZoeyVid | NPMplus | CWE-22 |  |
| CVE-2026-115258 | 10 | Unknown | Chat AI with Dispatcher | CWE-73 | none |
| CVE-2026-128897 | 10 | Secomea | GateManager | CWE-918 | none |
| CVE-2026-128899 | 10 | Secomea | GateManager | CWE-73 | none |
| CVE-2026-132058 | 10 | Perfex | Perfex CRM | CWE-502 | none |
| CVE-2026-152461 | 10 | HustleWP | Ultra Addons for Contact Form 7 Pro | CWE-434 | none |
| CVE-2026-155120 | 10 | Mitel | MiCollab | CWE-78 |  |
| CVE-2026-155121 | 10 | Mitel | MiCollab | CWE-78 | none |
| CVE-2026-155217 | 10 | Tenda | HG9 | CWE-77,CWE-78 | poc |
| CVE-2026-155294 | 10 | TOTOLINK | X6000R | CWE-287,CWE-288 | none |
| CVE-2026-155295 | 10 | TOTOLINK | X6000R | CWE-287,CWE-306 |  |
| CVE-2026-155980 | 10 | TRENDnet | TEW-921DAP | CWE-77,CWE-78 | none |
| CVE-2026-155981 | 10 | TRENDnet | TEW-921DAP | CWE-77,CWE-78 | none |
| CVE-2026-155983 | 10 | TRENDnet | TEW-921DAP | CWE-287,CWE-306 | none |
| CVE-2026-155984 | 10 | TRENDnet | TEW-921DAP | CWE-287,CWE-306 | none |
| CVE-2026-155989 | 10 | Linksys | MR6350 | CWE-77,CWE-78 | poc |
| CVE-2026-155991 | 10 | Linksys | MR6350 | CWE-345,CWE-347 | poc |
| CVE-2026-156190 | 10 | Symetrix | Edge Audio DSP | CWE-77,CWE-78 | none |
| CVE-2026-156191 | 10 | Symetrix | Edge Audio DSP | CWE-119,CWE-121 | poc |
| CVE-2026-156192 | 10 | Symetrix | Edge Audio DSP | CWE-287 | none |
| CVE-2026-156196 | 10 | TOTOLINK | A720R | CWE-287,CWE-306 | poc |
| CVE-2026-156211 | 10 | TOTOLINK | X5000R | CWE-287 | poc |
| CVE-2026-156212 | 10 | TOTOLINK | A7100RU | CWE-119,CWE-121 | poc |
| CVE-2026-156226 | 10 | Netis | NC63 | CWE-119,CWE-121 | poc |
| CVE-2026-156245 | 10 | TRENDnet | TEW-921DAP | CWE-287,CWE-306 | poc |
| CVE-2026-156256 | 10 | Linksys | Velop LN1100 | CWE-77,CWE-78 | poc |
| CVE-2026-156281 | 10 | TOTOLINK | CA3000X-PoE | CWE-287 | poc |
| CVE-2026-156354 | 10 | D-Link | DCS-933L | CWE-77,CWE-78 | poc |
| CVE-2026-156587 | 10 | TRENDnet | TV-IP121W | CWE-259,CWE-798 | poc |
| CVE-2026-156588 | 10 | TRENDnet | TEW-751DR | CWE-77,CWE-78 | poc |
| CVE-2026-156589 | 10 | TRENDnet | TV-IP751WIC | CWE-119,CWE-121 | poc |
| CVE-2026-156590 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 | poc |
| CVE-2026-156603 | 10 | TOTOLINK | X6000R | CWE-77,CWE-78 | poc |
| CVE-2026-156605 | 10 | TOTOLINK | A3700R | CWE-912 | poc |
| CVE-2026-156833 | 10 | D-Link | DIR-882 | CWE-119,CWE-121 | poc |
| CVE-2026-156901 | 10 | GL.iNet | GL-MT3000 | CWE-77,CWE-78 | poc |
| CVE-2026-156911 | 10 | Edimax | BR-6428nS | CWE-345,CWE-347 | poc |
| CVE-2026-156912 | 10 | Edimax | BR-6428NS | CWE-287,CWE-306 | poc |
| CVE-2026-157089 | 10 | Four-Faith | F-NR100 | CWE-259,CWE-798 |  |

## Top proveedores (CVE nuevos)

- Linux: 554
- Unknown: 134
- Apache Software Foundation: 97
- Red Hat: 90
- IBM: 80
- Tanium: 77
- Dell: 62
- nltk: 57
- Adobe: 53
- Samsung Mobile: 50

## Top CWE

- CWE-79: 443
- CWE-862: 249
- CWE-863: 208
- CWE-22: 118
- CWE-78: 105
- CWE-639: 104
- CWE-787: 98
- CWE-89: 97
- CWE-306: 97
- CWE-125: 95

## Estado de fuentes

```json
{
  "kev": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json",
    "catalogVersion": "2026.12.23"
  },
  "cvelist": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/deltaLog.json",
    "fetched": 4044,
    "errors": 0
  },
  "epss": {
    "ok": true,
    "scored": 3905
  }
}
```