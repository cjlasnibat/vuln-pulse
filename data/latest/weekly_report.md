# Reporte semanal de vulnerabilidades — 2026-12-15 a 2026-12-21

## Resumen

- KEV agregadas: **37** (catálogo total: 1861; ransomware conocido: 0)
- CVE nuevos publicados: **4741** (rechazados: 24; registros actualizados: 11293)
- Por severidad CVSS: {'HIGH': 1694, 'MEDIUM': 1975, 'CRITICAL': 454, 'LOW': 268, 'SIN_CVSS': 350}  — con CVSS: 92.6%
- SSVC (CISA ADP) explotación PoC/activa: 450; automatizable + impacto total: 181
- EPSS ≥ 10%: 0

## KEV agregadas en la semana

| Fecha | CVE | Proveedor / Producto | Vulnerabilidad | Vence (FCEB) | Ransomware |
|---|---|---|---|---|---|
| 2026-12-15 | CVE-2026-142119 | ONLYOFFICE Workspace | ONLYOFFICE Workspace Insufficient Verification of Data Authenticity Vulnerability | 2026-12-18 | Unknown |
| 2026-12-15 | CVE-2026-123903 | Broadcom VMware vCenter Server | Broadcom VMware vCenter Server Improper Authentication Vulnerability | 2026-12-18 | Unknown |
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
| CVE-2025-33021 | 10 | Nokia | ZTS | CWE-20 | none |
| CVE-2026-115258 | 10 | Unknown | Chat AI with Dispatcher | CWE-73 | none |
| CVE-2026-116373 | 10 | Apache Software Foundation | Apache SpamAssassin | CWE-770 | none |
| CVE-2026-128897 | 10 | Secomea | GateManager | CWE-918 | none |
| CVE-2026-128899 | 10 | Secomea | GateManager | CWE-73 | none |
| CVE-2026-131524 | 10 | Cisco | Cisco Secure Firewall Adaptive Security  | CWE-122 | active |
| CVE-2026-132058 | 10 | Perfex | Perfex CRM | CWE-502 | none |
| CVE-2026-149353 | 10 | secunet Security Networks AG | secunet konnektor PTV6 | CWE-1188,CWE-1392 | none |
| CVE-2026-151568 | 10 | D-Link | DIR-505L | CWE-285,CWE-863 | poc |
| CVE-2026-151571 | 10 | D-Link | DIR-651 | CWE-862,CWE-863 | poc |
| CVE-2026-151621 | 10 | Belkin | F7D4301 | CWE-287,CWE-306 | poc |
| CVE-2026-151622 | 10 | Linksys | WRT54GL | CWE-287,CWE-306 | poc |
| CVE-2026-151623 | 10 | Linksys | E2500 | CWE-287,CWE-306 |  |
| CVE-2026-151937 | 10 | DrayTek | Vigor2962 | CWE-119,CWE-121 | poc |
| CVE-2026-152158 | 10 | Netis | NC63 | CWE-287,CWE-306 | poc |
| CVE-2026-152159 | 10 | Netis | NC63 | CWE-119,CWE-121 | poc |
| CVE-2026-152160 | 10 | Netis | NC63 | CWE-77,CWE-78 | poc |
| CVE-2026-152161 | 10 | Netis | NC63 | CWE-77,CWE-78 | poc |
| CVE-2026-152163 | 10 | D-Link | DIR-629 | CWE-77,CWE-78 | poc |
| CVE-2026-152164 | 10 | D-Link | AQUILA PRO AI M60 | CWE-77,CWE-78 | poc |
| CVE-2026-152461 | 10 | HustleWP | Ultra Addons for Contact Form 7 Pro | CWE-434 | none |
| CVE-2026-152979 | 10 | sooperset | mcp-atlassian | CWE-288 | poc |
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
| CVE-2026-155991 | 10 | Linksys | MR6350 | CWE-345,CWE-347 |  |
| CVE-2026-156190 | 10 | Symetrix | Edge Audio DSP | CWE-77,CWE-78 | none |
| CVE-2026-156191 | 10 | Symetrix | Edge Audio DSP | CWE-119,CWE-121 |  |

## Top proveedores (CVE nuevos)

- Linux: 314
- Google: 258
- Apache Software Foundation: 214
- Red Hat: 177
- Oracle Corporation: 161
- IBM: 129
- Unknown: 117
- Symfony: 105
- Wikimedia Foundation: 81
- Tanium: 77

## Top CWE

- CWE-79: 523
- CWE-862: 301
- CWE-863: 273
- CWE-416: 201
- CWE-200: 146
- CWE-284: 130
- CWE-306: 128
- CWE-89: 118
- CWE-78: 110
- CWE-22: 110

## Estado de fuentes

```json
{
  "kev": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json",
    "catalogVersion": "2026.12.18"
  },
  "cvelist": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/deltaLog.json",
    "fetched": 4765,
    "errors": 0
  },
  "epss": {
    "ok": true,
    "scored": 4412
  }
}
```