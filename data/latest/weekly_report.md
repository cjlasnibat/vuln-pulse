# Reporte semanal de vulnerabilidades — 2026-12-10 a 2026-12-16

## Resumen

- KEV agregadas: **28** (catálogo total: 1849; ransomware conocido: 0)
- CVE nuevos publicados: **4362** (rechazados: 31; registros actualizados: 8358)
- Por severidad CVSS: {'HIGH': 1468, 'MEDIUM': 1740, 'CRITICAL': 374, 'LOW': 216, 'SIN_CVSS': 564}  — con CVSS: 87.1%
- SSVC (CISA ADP) explotación PoC/activa: 473; automatizable + impacto total: 149
- EPSS ≥ 10%: 1

## KEV agregadas en la semana

| Fecha | CVE | Proveedor / Producto | Vulnerabilidad | Vence (FCEB) | Ransomware |
|---|---|---|---|---|---|
| 2026-12-10 | CVE-2026-136858 | JetBrains TeamCity | JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability | 2026-12-13 | Unknown |
| 2026-12-10 | CVE-2026-147577 | Fortinet FortiAnalyzer and FortiManager | Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability | 2026-12-13 | Unknown |
| 2026-12-10 | CVE-2026-0342 | Palo Alto Networks PAN-OS | Palo Alto PAN-OS Improper Verification of Cryptographic Signature Vulnerability | 2026-12-24 | Unknown |
| 2026-12-10 | CVE-2026-105519 | Microsoft Windows | Microsoft Windows Improper Resolution of Path Equivalence Vulnerability | 2026-12-13 | Unknown |
| 2026-12-11 | CVE-2026-140097 | Vite Vite | Vite Improper Encoding or Escaping of Output Vulnerability | 2026-12-14 | Unknown |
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

## CVE críticos (CVSS ≥ 9.0) publicados

| CVE | Score | Proveedor | Producto | CWE | SSVC expl. |
|---|---|---|---|---|---|
| CVE-2025-33021 | 10 | Nokia | ZTS | CWE-20 | none |
| CVE-2026-131524 | 10 | Cisco | Cisco Secure Firewall Adaptive Security  | CWE-122 | active |
| CVE-2026-13403 | 10 | Trellix | Trellix HX Console | CWE-918 | none |
| CVE-2026-149307 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 | poc |
| CVE-2026-149308 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 | poc |
| CVE-2026-149309 | 10 | D-Link | DIR-868L | CWE-77,CWE-78 | poc |
| CVE-2026-149353 | 10 | secunet Security Networks AG | secunet konnektor PTV6 | CWE-1188,CWE-1392 | none |
| CVE-2026-150421 | 10 | WAVLINK | WL-WN570HA1-B | CWE-287,CWE-306 | poc |
| CVE-2026-150454 | 10 | NASA | Core Flight System | CWE-20 | poc |
| CVE-2026-150458 | 10 | BlackVue | K970X Plus | CWE-119,CWE-121 | poc |
| CVE-2026-150795 | 10 | TOTOLINK | A950RG | CWE-119,CWE-121 | poc |
| CVE-2026-151104 | 10 | Fanvil | i16S | CWE-77,CWE-78 |  |
| CVE-2026-151105 | 10 | Fanvil | V64 | CWE-77,CWE-78 | poc |
| CVE-2026-151106 | 10 | BlackVue | K970X Plus | CWE-119,CWE-121 | poc |
| CVE-2026-151116 | 10 | TRENDnet | TEW-635BRM | CWE-119,CWE-787 | poc |
| CVE-2026-151118 | 10 | TRENDnet | TEW-635BRM | CWE-77,CWE-78 | poc |
| CVE-2026-151302 | 10 | Tenda | W18E | CWE-77,CWE-78 | poc |
| CVE-2026-151568 | 10 | D-Link | DIR-505L | CWE-285,CWE-863 | poc |
| CVE-2026-151571 | 10 | D-Link | DIR-651 | CWE-862,CWE-863 | poc |
| CVE-2026-151621 | 10 | Belkin | F7D4301 | CWE-287,CWE-306 |  |
| CVE-2026-151622 | 10 | Linksys | WRT54GL | CWE-287,CWE-306 | poc |
| CVE-2026-151623 | 10 | Linksys | E2500 | CWE-287,CWE-306 |  |
| CVE-2026-151937 | 10 | DrayTek | Vigor2962 | CWE-119,CWE-121 | poc |
| CVE-2026-152158 | 10 | Netis | NC63 | CWE-287,CWE-306 | poc |
| CVE-2026-152159 | 10 | Netis | NC63 | CWE-119,CWE-121 | poc |
| CVE-2026-152160 | 10 | Netis | NC63 | CWE-77,CWE-78 |  |
| CVE-2026-152161 | 10 | Netis | NC63 | CWE-77,CWE-78 | poc |
| CVE-2026-152163 | 10 | D-Link | DIR-629 | CWE-77,CWE-78 | poc |
| CVE-2026-152164 | 10 | D-Link | AQUILA PRO AI M60 | CWE-77,CWE-78 |  |
| CVE-2026-152979 | 10 | sooperset | mcp-atlassian | CWE-288 | poc |
| CVE-2026-153349 | 10 | Tenda | AC6 | CWE-77,CWE-78 |  |
| CVE-2026-153405 | 10 | Tenda | AC18 | CWE-77,CWE-78 |  |
| CVE-2026-153406 | 10 | TOTOLINK | EX200 | CWE-266,CWE-284 |  |
| CVE-2026-77126 | 10 | RTI | Connext Professional | CWE-134 | none |
| CVE-2026-96785 | 10 | dromara | MaxKey | CWE-287 | none |
| CVE-2026-102440 | 9.9 | Bosch | Smart Home SHC2 (BSHC2) | CWE-787 | none |
| CVE-2026-125938 | 9.9 | Sungrow | Logger1000A | CWE-321 | none |
| CVE-2026-127430 | 9.9 | Oracle Corporation | Service Delivery Platform | CWE-306 | none |
| CVE-2026-127470 | 9.9 | Oracle Corporation | Oracle Forms | CWE-306 | none |
| CVE-2026-127506 | 9.9 | Oracle Corporation | Oracle Text | CWE-306 | none |

## Top proveedores (CVE nuevos)

- Apple: 332
- Linux: 318
- Google: 253
- Red Hat: 183
- Oracle Corporation: 156
- Symfony: 105
- Apache Software Foundation: 104
- Unknown: 49
- lxc: 48
- BaaRai: 44

## Top CWE

- CWE-79: 460
- CWE-862: 243
- CWE-863: 233
- CWE-416: 193
- CWE-787: 117
- CWE-639: 117
- CWE-22: 115
- CWE-306: 113
- CWE-78: 108
- CWE-200: 104

## Estado de fuentes

```json
{
  "kev": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json",
    "catalogVersion": "2026.12.16"
  },
  "cvelist": {
    "ok": true,
    "source": "https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/deltaLog.json",
    "fetched": 4393,
    "errors": 0
  },
  "epss": {
    "ok": true,
    "scored": 3713
  }
}
```