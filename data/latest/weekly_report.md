# Reporte semanal de vulnerabilidades — 2026-11-23 a 2026-11-29

## Resumen

- KEV agregadas: **18** (catálogo total: 1808; ransomware conocido: 0)
- CVE nuevos publicados: **2909** (rechazados: 30; registros actualizados: 6753)
- Por severidad CVSS: {'MEDIUM': 1421, 'HIGH': 946, 'CRITICAL': 255, 'LOW': 121, 'SIN_CVSS': 166}  — con CVSS: 94.3%
- SSVC (CISA ADP) explotación PoC/activa: 176; automatizable + impacto total: 59
- EPSS ≥ 10%: 2

## KEV agregadas en la semana

| Fecha | CVE | Proveedor / Producto | Vulnerabilidad | Vence (FCEB) | Ransomware |
|---|---|---|---|---|---|
| 2026-11-23 | CVE-2026-133968 | Project MONAI MONAI Label | Project MONAI MONAI Label Path Traversal Vulnerability | 2026-11-26 | Unknown |
| 2026-11-23 | CVE-2026-134624 | N-able MailAssure | N-able MailAssure (SpamExperts) Server-Side Request Forgery (SSRF) Vulnerability | 2026-11-26 | Unknown |
| 2026-11-24 | CVE-2026-132224 | Optimizely Web Experimentation | Optimizely Web Experimentation External Control of Critical State Data Vulnerability | 2026-11-27 | Unknown |
| 2026-11-24 | CVE-2026-131914 | Idunno AntiCsrf | Idunno AntiCsrf Deserialization of Untrusted Data Vulnerability | 2026-11-27 | Unknown |
| 2026-11-24 | CVE-2026-132165 | Drupal Core | Drupal Core Remote Code Execution Vulnerability | 2026-11-27 | Unknown |
| 2026-11-25 | CVE-2026-103406 | Hewlett Packard Enterprise (HPE) Juniper Session Smart Conductor and Session Smart Router | Hewlett Packard Enterprise (HPE) Juniper Session Smart Conductor and Session Smart Router OS Command Injection Vulnerability | 2026-11-28 | Unknown |
| 2026-11-25 | CVE-2026-133469 | Vates Xen Orchestra | Vates Xen Orchestra Improper Validation of Specified Type of Input Vulnerability | 2026-11-28 | Unknown |
| 2026-11-25 | CVE-2025-41450 | Danfoss AK-SM 800A Series | Danfoss AK-SM 800A Series Improper Authentication Vulnerability | 2026-12-09 | Unknown |
| 2026-11-25 | CVE-2023-25914 | Danfoss AK-SM 800A Series | Danfoss AK-SM 800A Series Path Traversal Vulnerability | 2026-11-28 | Unknown |
| 2026-11-25 | CVE-2023-25915 | Danfoss AK-SM 800A Series | Danfoss AK-SM 800A Series Improper Input Validation Vulnerability | 2026-11-28 | Unknown |
| 2026-11-25 | CVE-2026-133324 | Mitel MiCollab | Mitel MiCollab Not Failing Securely Vulnerability | 2026-11-28 | Unknown |
| 2026-11-25 | CVE-2026-133275 | Mitel MiCollab | Mitel MiCollab Unrestricted Upload of File with Dangerous Type Vulnerability | 2026-11-28 | Unknown |
| 2026-11-25 | CVE-2026-133311 | Mitel MiCollab | Mitel MiCollab Weak Authentication Vulnerability | 2026-12-09 | Unknown |
| 2026-11-25 | CVE-2026-133303 | Mitel MiCollab | Mitel MiCollab XML Injection Vulnerability | 2026-11-28 | Unknown |
| 2026-11-25 | CVE-2026-133323 | Mitel MiCollab | Mitel MiCollab OS Command Injection Vulnerability | 2026-11-28 | Unknown |
| 2026-11-27 | CVE-2026-120705 | OSGeo GeoServer | OSGeo GeoServer XML Injection Vulnerability | 2026-11-30 | Unknown |
| 2026-11-27 | CVE-2026-129243 | OSGeo GeoServer | OSGeo GeoServer Incorrect Authorization Vulnerability | 2026-11-30 | Unknown |
| 2026-11-27 | CVE-2026-136716 | Drupal Core | Drupal Core Improper Check for Unusual or Exceptional Conditions Vulnerability | 2026-11-30 | Unknown |

## CVE críticos (CVSS ≥ 9.0) publicados

| CVE | Score | Proveedor | Producto | CWE | SSVC expl. |
|---|---|---|---|---|---|
| CVE-2026-109484 | 10 | Microsoft | Azure App Service for Linux | CWE-75 | none |
| CVE-2026-126984 | 10 | Pulp | pulp_python | CWE-918 |  |
| CVE-2026-128791 | 10 | Acer | Connect M6E 5G Portable WiFi Router | CWE-306 | none |
| CVE-2026-128797 | 10 | Acer | Connect M6E 5G Portable WiFi Router | CWE-668 | none |
| CVE-2026-128798 | 10 | Acer | Connect M6E 5G Portable WiFi Router | CWE-306 | none |
| CVE-2026-129514 | 10 | hexpm | hexpm | CWE-502 |  |
| CVE-2026-130169 | 10 | Significant-Gravitas | AutoGPT | CWE-287,CWE-330 | poc |
| CVE-2026-134882 | 10 | TOTOLINK | A7100RU | CWE-77,CWE-78 | none |
| CVE-2026-135792 | 10 | Panabit | Smart Application Gateway | CWE-77,CWE-78 | poc |
| CVE-2026-135797 | 10 | Volans | NGFW Next-Generation Firewall | CWE-77,CWE-78 |  |
| CVE-2026-136136 | 10 | Netis | WF2409E | CWE-287 |  |
| CVE-2026-136547 | 10 | Tenda | RX3 | CWE-287 | poc |
| CVE-2026-136548 | 10 | Tenda | RX3 | CWE-119,CWE-121 | poc |
| CVE-2026-136549 | 10 | Tenda | RX3 | CWE-74,CWE-77 |  |
| CVE-2026-136553 | 10 | Tenda | RX3 | CWE-287 | poc |
| CVE-2026-136823 | 10 | D-Link | R32 | CWE-77,CWE-78 |  |
| CVE-2026-137043 | 10 | TOTOLINK | N350RT | CWE-285,CWE-639 | poc |
| CVE-2026-137721 | 10 | Mitel | OpenScape 4000 | CWE-78 | none |
| CVE-2026-137724 | 10 | Mitel | OpenScape 4000 | CWE-306 |  |
| CVE-2026-138004 | 10 | TRENDnet | TEW-751DR | CWE-77,CWE-78 |  |
| CVE-2026-138005 | 10 | TRENDnet | TEW-751DR | CWE-77,CWE-78 |  |
| CVE-2026-138082 | 10 | Tenda | AC10U | CWE-77,CWE-78 |  |
| CVE-2026-138090 | 10 | Tenda | AC10U | CWE-77,CWE-78 |  |
| CVE-2026-138091 | 10 | Tenda | AC10U | CWE-287,CWE-306 |  |
| CVE-2026-138165 | 10 | D-Link | R15 | CWE-77,CWE-78 |  |
| CVE-2026-138223 | 10 | David-Crty | Databasement | CWE-1336,CWE-791 |  |
| CVE-2026-138225 | 10 | D-Link | R95 | CWE-77,CWE-78 |  |
| CVE-2026-138226 | 10 | D-Link | R95 | CWE-77,CWE-78 |  |
| CVE-2026-138227 | 10 | D-Link | R95 | CWE-77,CWE-78 |  |
| CVE-2026-138274 | 10 | Tenda | W12 | CWE-287 |  |
| CVE-2026-138278 | 10 | D-Link | DIR-X1860Z | CWE-119,CWE-121 |  |
| CVE-2026-138279 | 10 | D-Link | DIR-X1860Z | CWE-77,CWE-78 |  |
| CVE-2026-138280 | 10 | Tenda | FH1201 | CWE-287 |  |
| CVE-2026-138286 | 10 | ComputerUseAgent | AutoCua | CWE-287 |  |
| CVE-2026-138287 | 10 | D-Link | DSL-2640B | CWE-77,CWE-78 |  |
| CVE-2026-138288 | 10 | D-Link | DSL-2640B | CWE-77,CWE-78 |  |
| CVE-2026-138290 | 10 | D-Link | DSL-2640B | CWE-77,CWE-78 |  |
| CVE-2026-59415 | 10 | Spring | Spring AI | CWE-74 | none |
| CVE-2026-62841 | 10 | Microsoft | Azure Event Grid System | CWE-287 | none |
| CVE-2026-78114 | 10 | Apache Software Foundation | Apache JSPWiki | CWE-384 |  |

## Top proveedores (CVE nuevos)

- Dell: 123
- Mozilla: 120
- Adobe: 113
- Wikimedia Foundation: 75
- Apache Software Foundation: 66
- Joomla! Project: 58
- Google: 54
- FFmpeg: 53
- Drupal: 50
- webmin: 47

## Top CWE

- CWE-79: 488
- CWE-862: 193
- CWE-863: 124
- CWE-89: 96
- CWE-78: 86
- CWE-22: 84
- CWE-639: 81
- CWE-416: 78
- CWE-74: 75
- CWE-918: 70

## Estado de fuentes

```json
{
  "kev": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json",
    "catalogVersion": "2026.11.27"
  },
  "cvelist": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/deltaLog.json",
    "fetched": 2939,
    "errors": 0
  },
  "epss": {
    "ok": true,
    "scored": 2860
  }
}
```