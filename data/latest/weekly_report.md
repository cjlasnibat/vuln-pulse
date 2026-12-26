# Reporte semanal de vulnerabilidades — 2026-12-20 a 2026-12-26

## Resumen

- KEV agregadas: **6** (catálogo total: 1867; ransomware conocido: 0)
- CVE nuevos publicados: **3553** (rechazados: 21; registros actualizados: 6737)
- Por severidad CVSS: {'MEDIUM': 1487, 'SIN_CVSS': 624, 'CRITICAL': 284, 'HIGH': 1034, 'LOW': 124}  — con CVSS: 82.4%
- SSVC (CISA ADP) explotación PoC/activa: 429; automatizable + impacto total: 135
- EPSS ≥ 10%: 1

## KEV agregadas en la semana

| Fecha | CVE | Proveedor / Producto | Vulnerabilidad | Vence (FCEB) | Ransomware |
|---|---|---|---|---|---|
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
| CVE-2026-102738 | 10 | ZoeyVid | NPMplus | CWE-22 | none |
| CVE-2026-115258 | 10 | Unknown | Chat AI with Dispatcher | CWE-73 | none |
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
| CVE-2026-158535 | 10 | TOTOLINK | N350RT | CWE-287,CWE-306 |  |
| CVE-2026-158537 | 10 | Tenda | FH1201 | CWE-287 | poc |
| CVE-2026-158539 | 10 | D-Link | DIR-823X | CWE-287,CWE-306 | poc |
| CVE-2026-158540 | 10 | Tenda | AC8 | CWE-119,CWE-121 |  |
| CVE-2026-158912 | 10 | Mitel | MiCollab | CWE-77 | none |
| CVE-2026-158921 | 10 | Mitel | MiCollab | CWE-77 | none |
| CVE-2026-158923 | 10 | Mitel | MiCollab | CWE-77 | none |
| CVE-2026-159152 | 10 | facileManager | facileManager | CWE-306 |  |
| CVE-2026-159443 | 10 | facileManager | facileManager | CWE-89 |  |

## Top proveedores (CVE nuevos)

- Linux: 554
- Unknown: 147
- Apache Software Foundation: 96
- Tanium: 77
- Red Hat: 65
- Dell: 62
- n/d: 60
- IBM: 57
- nltk: 57
- Adobe: 53

## Top CWE

- CWE-79: 387
- CWE-862: 232
- CWE-863: 193
- CWE-22: 108
- CWE-639: 94
- CWE-78: 90
- CWE-787: 88
- CWE-125: 87
- CWE-89: 86
- CWE-306: 86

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
    "fetched": 3574,
    "errors": 0
  },
  "epss": {
    "ok": true,
    "scored": 3497
  }
}
```