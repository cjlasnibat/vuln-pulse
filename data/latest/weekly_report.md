# Reporte semanal de vulnerabilidades — 2026-11-26 a 2026-12-02

## Resumen

- KEV agregadas: **5** (catálogo total: 1810; ransomware conocido: 0)
- CVE nuevos publicados: **3417** (rechazados: 185; registros actualizados: 3280)
- Por severidad CVSS: {'HIGH': 909, 'MEDIUM': 1041, 'LOW': 138, 'CRITICAL': 195, 'SIN_CVSS': 1134}  — con CVSS: 66.8%
- SSVC (CISA ADP) explotación PoC/activa: 378; automatizable + impacto total: 68
- EPSS ≥ 10%: 3

## KEV agregadas en la semana

| Fecha | CVE | Proveedor / Producto | Vulnerabilidad | Vence (FCEB) | Ransomware |
|---|---|---|---|---|---|
| 2026-11-27 | CVE-2026-120705 | OSGeo GeoServer | OSGeo GeoServer XML Injection Vulnerability | 2026-11-30 | Unknown |
| 2026-11-27 | CVE-2026-129243 | OSGeo GeoServer | OSGeo GeoServer Incorrect Authorization Vulnerability | 2026-11-30 | Unknown |
| 2026-11-27 | CVE-2026-136716 | Drupal Core | Drupal Core Improper Check for Unusual or Exceptional Conditions Vulnerability | 2026-11-30 | Unknown |
| 2026-11-30 | CVE-2026-125160 | TYPO3 TYPO3 CMS | TYPO3 CMS Information Disclosure Vulnerability | 2026-12-14 | Unknown |
| 2026-11-30 | CVE-2026-61500 | Rejetto HTTP File Server (HFS) | Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability | 2026-12-03 | Unknown |

## CVE críticos (CVSS ≥ 9.0) publicados

| CVE | Score | Proveedor | Producto | CWE | SSVC expl. |
|---|---|---|---|---|---|
| CVE-2026-126984 | 10 | Pulp | pulp_python | CWE-918 | none |
| CVE-2026-137285 | 10 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) |  |  |
| CVE-2026-137286 | 10 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) |  |  |
| CVE-2026-137721 | 10 | Mitel | OpenScape 4000 | CWE-78 | none |
| CVE-2026-137724 | 10 | Mitel | OpenScape 4000 | CWE-306 | poc |
| CVE-2026-138004 | 10 | TRENDnet | TEW-751DR | CWE-77,CWE-78 | poc |
| CVE-2026-138005 | 10 | TRENDnet | TEW-751DR | CWE-77,CWE-78 | poc |
| CVE-2026-138082 | 10 | Tenda | AC10U | CWE-77,CWE-78 |  |
| CVE-2026-138090 | 10 | Tenda | AC10U | CWE-77,CWE-78 |  |
| CVE-2026-138091 | 10 | Tenda | AC10U | CWE-287,CWE-306 | poc |
| CVE-2026-138165 | 10 | D-Link | R15 | CWE-77,CWE-78 | poc |
| CVE-2026-138223 | 10 | David-Crty | Databasement | CWE-1336,CWE-791 |  |
| CVE-2026-138225 | 10 | D-Link | R95 | CWE-77,CWE-78 | poc |
| CVE-2026-138226 | 10 | D-Link | R95 | CWE-77,CWE-78 | poc |
| CVE-2026-138227 | 10 | D-Link | R95 | CWE-77,CWE-78 |  |
| CVE-2026-138274 | 10 | Tenda | W12 | CWE-287 | poc |
| CVE-2026-138278 | 10 | D-Link | DIR-X1860Z | CWE-119,CWE-121 |  |
| CVE-2026-138279 | 10 | D-Link | DIR-X1860Z | CWE-77,CWE-78 | poc |
| CVE-2026-138280 | 10 | Tenda | FH1201 | CWE-287 | poc |
| CVE-2026-138286 | 10 | ComputerUseAgent | AutoCua | CWE-287 |  |
| CVE-2026-138287 | 10 | D-Link | DSL-2640B | CWE-77,CWE-78 | poc |
| CVE-2026-138288 | 10 | D-Link | DSL-2640B | CWE-77,CWE-78 | poc |
| CVE-2026-138290 | 10 | D-Link | DSL-2640B | CWE-77,CWE-78 |  |
| CVE-2026-138355 | 10 | D-Link | R95 | CWE-77,CWE-78 |  |
| CVE-2026-138361 | 10 | D-Link | R18 | CWE-119,CWE-121 | poc |
| CVE-2026-138362 | 10 | D-Link | R18 A1 | CWE-119,CWE-121 | poc |
| CVE-2026-138365 | 10 | D-Link | R18 A1 | CWE-119,CWE-121 | poc |
| CVE-2026-138366 | 10 | D-Link | R18 A1 | CWE-119,CWE-121 | poc |
| CVE-2026-138391 | 10 | D-Link | DI-8100 | CWE-119,CWE-122 |  |
| CVE-2026-138407 | 10 | Beetel | 777VR1 Broadband Router | CWE-287 |  |
| CVE-2026-138417 | 10 | Tenda | AX9 | CWE-77,CWE-78 | poc |
| CVE-2026-138424 | 10 | TOTOLINK | N350RT | CWE-287,CWE-306 | poc |
| CVE-2026-140263 | 10 | TOTOLINK | X6000R | CWE-287,CWE-306 | poc |
| CVE-2026-85259 | 10 | Google | Gemini CLI | CWE-78 |  |
| CVE-2026-134963 | 9.9 | Webdeclic | WPMasterToolKit | CWE-94 | none |
| CVE-2026-137180 | 9.9 | LanternOps | breeze | CWE-78 |  |
| CVE-2026-137287 | 9.9 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) |  |  |
| CVE-2026-137288 | 9.9 | Hewlett Packard Enterprise (HPE) | Central On-Premises (COP) |  |  |
| CVE-2026-137498 | 9.9 | budibase | server | CWE-943 | poc |
| CVE-2026-140094 | 9.9 | Red Hat | Red Hat OpenShift Container Platform 4 | CWE-842 |  |

## Top proveedores (CVE nuevos)

- Linux: 1261
- Spring: 86
- Google: 86
- Dell: 85
- Red Hat: 58
- Apache Software Foundation: 45
- Canonical: 43
- n/a: 35
- itsourcecode: 33
- isaacs: 31

## Top CWE

- CWE-79: 276
- CWE-862: 128
- CWE-89: 111
- CWE-74: 86
- CWE-863: 81
- CWE-22: 74
- CWE-639: 61
- CWE-78: 61
- CWE-287: 58
- CWE-306: 53

## Estado de fuentes

```json
{
  "kev": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json",
    "catalogVersion": "2026.11.30"
  },
  "cvelist": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/deltaLog.json",
    "fetched": 3602,
    "errors": 0
  },
  "epss": {
    "ok": true,
    "scored": 2797
  }
}
```