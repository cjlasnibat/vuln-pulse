# Reporte semanal de vulnerabilidades — 2026-12-16 a 2026-12-22

## Resumen

- KEV agregadas: **35** (catálogo total: 1861; ransomware conocido: 0)
- CVE nuevos publicados: **4775** (rechazados: 24; registros actualizados: 7990)
- Por severidad CVSS: {'HIGH': 1469, 'MEDIUM': 1854, 'CRITICAL': 399, 'SIN_CVSS': 815, 'LOW': 238}  — con CVSS: 82.9%
- SSVC (CISA ADP) explotación PoC/activa: 521; automatizable + impacto total: 173
- EPSS ≥ 10%: 1

## KEV agregadas en la semana

| Fecha | CVE | Proveedor / Producto | Vulnerabilidad | Vence (FCEB) | Ransomware |
|---|---|---|---|---|---|
| 2026-12-16 | CVE-2022-32793 | Apple Multiple Products | Apple Multiple Products Out-of-Bounds Write Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2022-26771 | Apple Multiple Products | Apple Multiple Products Out-of-Bounds Write Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2024-3157 | Google Chromium | Google Chromium Out-of-Bounds Write Vulnerability | 2026-12-30 | Unknown |
| 2026-12-16 | CVE-2026-120017 | SAP NetWeaver AS ABAP and ABAP Platform | SAP NetWeaver AS ABAP and ABAP Platform Improper Verification of Cryptographic Signature Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2025-29927 | Vercel Next.js | Vercel Next.js Improper Authorization Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2026-86934 | Claris FileMaker Server | Claris FileMaker Server Authorization Bypass Through User-Controlled Key Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2026-58072 | Veeam Service Provider Console | Veeam Service Provider Console Path Traversal Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2026-58073 | Veeam Service Provider Console | Veeam Service Provider Console Authentication Bypass Using an Alternate Path or Channel Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2026-41225 | F5 BIG-IP | F5 BIG-IP Incorrect Use of Privileged APIs Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2025-54249 | Adobe Experience Manager | Adobe Experience Manager Server-Side Request Forgery Vulnerability | 2026-12-30 | Unknown |
| 2026-12-16 | CVE-2025-4576 | Liferay Portal and DXP | Liferay Portal and DXP Cross-Site Scripting Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2025-4123 | Grafana Grafana | Grafana Cross-Site Scripting and Open Redirect Vulnerability | 2026-12-30 | Unknown |
| 2026-12-16 | CVE-2025-4388 | Liferay Portal and DXP | Liferay Portal and DXP Cross-Site Scripting Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2025-46337 | ADOdb ADOdb | ADOdb SQL Injection Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2024-38474 | Apache HTTP Server | Apache HTTP Server Improper Encoding or Escaping of Output Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2024-25608 | Liferay Portal and DXP | Liferay Portal and DXP Open Redirect Vulnerability | 2026-12-30 | Unknown |
| 2026-12-16 | CVE-2024-37152 | Argo Project Argo CD | Argo Project Argo CD Improper Authentication Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2023-45648 | Apache Tomcat | Apache Tomcat Improper Input Validation Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2022-0342 | Zyxel Multiple Firewalls | Zyxel Multiple Firewalls Improper Authentication Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2026-142383 | Fortinet FortiWeb | Fortinet FortiWeb Path Traversal Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2026-131524 | Cisco Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software | Cisco Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software Heap-based Buffer Overflow Vulnerability | 2026-12-19 | Unknown |
| 2026-12-16 | CVE-2026-145705 | Microsoft Windows | Microsoft Windows Out-of-bounds Read Vulnerability | 2026-12-19 | Unknown |
| 2026-12-17 | CVE-2026-151754 | Barracuda Networks Email Security Gateway (ESG) | Barracuda Email Security Gateway OS Command Injection Vulnerability | 2026-12-20 | Unknown |
| 2026-12-17 | CVE-2026-154269 | Drupal Core | Drupal Core Missing Authorization Vulnerability | 2026-12-20 | Unknown |
| 2026-12-17 | CVE-2026-133146 | Ping Identity PingAM | Ping Identity PingAM Incomplete List of Disallowed Inputs Vulnerability | 2026-12-20 | Unknown |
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

## CVE críticos (CVSS ≥ 9.0) publicados

| CVE | Score | Proveedor | Producto | CWE | SSVC expl. |
|---|---|---|---|---|---|
| CVE-2026-115258 | 10 | Unknown | Chat AI with Dispatcher | CWE-73 | none |
| CVE-2026-116373 | 10 | Apache Software Foundation | Apache SpamAssassin | CWE-770 | none |
| CVE-2026-128897 | 10 | Secomea | GateManager | CWE-918 | none |
| CVE-2026-128899 | 10 | Secomea | GateManager | CWE-73 | none |
| CVE-2026-131524 | 10 | Cisco | Cisco Secure Firewall Adaptive Security  | CWE-122 | active |
| CVE-2026-132058 | 10 | Perfex | Perfex CRM | CWE-502 | none |
| CVE-2026-152461 | 10 | HustleWP | Ultra Addons for Contact Form 7 Pro | CWE-434 | none |
| CVE-2026-153349 | 10 | Tenda | AC6 | CWE-77,CWE-78 | poc |
| CVE-2026-153405 | 10 | Tenda | AC18 | CWE-77,CWE-78 | poc |
| CVE-2026-153406 | 10 | TOTOLINK | EX200 | CWE-266,CWE-284 | poc |
| CVE-2026-154160 | 10 | D-Link | DIR-615 | CWE-119,CWE-120 | poc |
| CVE-2026-154860 | 10 | BiJetSoft | BIOS Report | CWE-320,CWE-321 |  |
| CVE-2026-155120 | 10 | Mitel | MiCollab | CWE-78 |  |
| CVE-2026-155121 | 10 | Mitel | MiCollab | CWE-78 | none |
| CVE-2026-155217 | 10 | Tenda | HG9 | CWE-77,CWE-78 | poc |
| CVE-2026-155294 | 10 | TOTOLINK | X6000R | CWE-287,CWE-288 | none |
| CVE-2026-155295 | 10 | TOTOLINK | X6000R | CWE-287,CWE-306 |  |
| CVE-2026-155980 | 10 | TRENDnet | TEW-921DAP | CWE-77,CWE-78 | none |
| CVE-2026-155981 | 10 | TRENDnet | TEW-921DAP | CWE-77,CWE-78 | none |
| CVE-2026-155983 | 10 | TRENDnet | TEW-921DAP | CWE-287,CWE-306 | none |
| CVE-2026-155984 | 10 | TRENDnet | TEW-921DAP | CWE-287,CWE-306 | none |
| CVE-2026-155989 | 10 | Linksys | MR6350 | CWE-77,CWE-78 |  |
| CVE-2026-155991 | 10 | Linksys | MR6350 | CWE-345,CWE-347 | poc |
| CVE-2026-156190 | 10 | Symetrix | Edge Audio DSP | CWE-77,CWE-78 | none |
| CVE-2026-156191 | 10 | Symetrix | Edge Audio DSP | CWE-119,CWE-121 | poc |
| CVE-2026-156192 | 10 | Symetrix | Edge Audio DSP | CWE-287 | none |
| CVE-2026-156196 | 10 | TOTOLINK | A720R | CWE-287,CWE-306 | poc |
| CVE-2026-156211 | 10 | TOTOLINK | X5000R | CWE-287 | poc |
| CVE-2026-156212 | 10 | TOTOLINK | A7100RU | CWE-119,CWE-121 |  |
| CVE-2026-156226 | 10 | Netis | NC63 | CWE-119,CWE-121 | poc |
| CVE-2026-156245 | 10 | TRENDnet | TEW-921DAP | CWE-287,CWE-306 | poc |
| CVE-2026-156256 | 10 | Linksys | Velop LN1100 | CWE-77,CWE-78 | poc |
| CVE-2026-156281 | 10 | TOTOLINK | CA3000X-PoE | CWE-287 | poc |
| CVE-2026-156354 | 10 | D-Link | DCS-933L | CWE-77,CWE-78 | poc |
| CVE-2026-156587 | 10 | TRENDnet | TV-IP121W | CWE-259,CWE-798 |  |
| CVE-2026-156588 | 10 | TRENDnet | TEW-751DR | CWE-77,CWE-78 | poc |
| CVE-2026-156589 | 10 | TRENDnet | TV-IP751WIC | CWE-119,CWE-121 |  |
| CVE-2026-156590 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 | poc |
| CVE-2026-156603 | 10 | TOTOLINK | X6000R | CWE-77,CWE-78 | poc |
| CVE-2026-156605 | 10 | TOTOLINK | A3700R | CWE-912 | poc |

## Top proveedores (CVE nuevos)

- Linux: 862
- Apache Software Foundation: 212
- Red Hat: 143
- IBM: 129
- Unknown: 119
- Symfony: 105
- Wikimedia Foundation: 82
- Tanium: 77
- FFmpeg: 56
- n/a: 50

## Top CWE

- CWE-79: 464
- CWE-862: 284
- CWE-863: 229
- CWE-200: 120
- CWE-125: 117
- CWE-89: 117
- CWE-78: 115
- CWE-787: 110
- CWE-22: 103
- CWE-639: 102

## Estado de fuentes

```json
{
  "kev": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json",
    "catalogVersion": "2026.12.22"
  },
  "cvelist": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/deltaLog.json",
    "fetched": 4799,
    "errors": 0
  },
  "epss": {
    "ok": true,
    "scored": 3927
  }
}
```