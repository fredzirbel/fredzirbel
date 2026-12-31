# Hey, I'm Fred!

Here's where I build projects to learn how different areas of cybersecurity work: SOC, detection engineering, DFIR, and whatever else catches my interest. I come up with the ideas and test the results, AI writes the code, and I learn how it all fits together along the way.

## 👨‍💻 Projects

- <b>[SOC Box](https://github.com/fredzirbel/SOCBox)</b> - Containerized toolbox for SOC analysts. Runs suspicious URLs through 8 analyzers at once, enriches IPs from multiple OSINT sources, and generates KQL hunting queries for Defender XDR and Sentinel from any indicator.
- <b>[SIGIL](https://github.com/fredzirbel/SIGIL)</b> - Detection-as-Code framework for Sigma rules. Validates them, converts them to Splunk SPL and Sentinel KQL, tests them against sample logs, and maps ATT&CK coverage gaps in a web dashboard. Plugs into CI/CD pipelines.
- <b>[HomeSOC](https://github.com/fredzirbel/HomeSOC)</b> - Homelab detection platform built on the ELK stack in a Proxmox LXC. Collects Proxmox logs and Suricata alerts from OPNsense, checks the Proxmox logs for failed root and SSH logins, and stores ATT&CK-mapped alerts in Elasticsearch to review in Kibana.

## 🧰 Tools
### 🔍 EDRs/XDRs
<p>
  <img src="https://img.shields.io/badge/-Microsoft%20Defender-0078D4?style=flat&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTIgM2g5djlIMnptOSAxOUgydi05aDl6TTIxIDN2OWgtOVYzem0wIDE5aC05di05aDl6Ii8%2BPC9zdmc%2B" height="25" alt="Microsoft Defender">
  <img src="https://img.shields.io/badge/-CrowdStrike%20Falcon-FC0000?style=flat&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA1MTIgNTEyIiBmaWxsPSIjZmZmIj48cGF0aCBmaWxsPSIjZmZmIiBkPSJNNTAzLjIgNTEyYy0xNy43LTM4LjgtNTMtOTAtMTkwLjctMTYyLjRjLTYzLjYtMzUuMy0xNzEuMy04OC4zLTI2OC40LTE5MC43YzguOSAzNy4xIDU0LjggMTE4LjMgMjQ5IDIxOC45QzM0NiA0MDYuMSA0MzcuOCA0MzQuMyA1MDMuMiA1MTJtLTE3LjctNzAuNmMtMTUuOS00Ny43LTQ0LjEtMTA3LjctMTgxLjgtMTk2QzIzNi42IDIwMS4zIDEzNy43IDE0NC44IDguOCAwYzguOCAzOC44IDQ5LjQgMTM5LjUgMjU2IDI3MC4xYzY3LjEgNDcuNyAxNTUuNCA3NS45IDIyMC43IDE3MS4zIi8%2BPC9zdmc%2B" height="25" alt="CrowdStrike Falcon">
  <img src="https://img.shields.io/badge/-Cortex%20XDR-FA582D?style=flat&logo=paloaltonetworks&logoColor=white" height="25" alt="Cortex XDR">
  <img src="https://img.shields.io/badge/-SentinelOne-6B21A8?style=flat&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0ibTEwIDE3bC00LTRsMS40MS0xLjQxTDEwIDE0LjE3bDYuNTktNi41OUwxOCA5bS02LThMMyA1djZjMCA1LjU1IDMuODQgMTAuNzQgOSAxMmM1LjE2LTEuMjYgOS02LjQ1IDktMTJWNXoiLz48L3N2Zz4%3D" height="25" alt="SentinelOne">
</p>
 
### 🛡️ SIEMs
<p>
  <img src="https://img.shields.io/badge/-Microsoft%20Sentinel-0078D4?style=flat&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTIgM2g5djlIMnptOSAxOUgydi05aDl6TTIxIDN2OWgtOVYzem0wIDE5aC05di05aDl6Ii8%2BPC9zdmc%2B" height="25" alt="Microsoft Sentinel">
  <img src="https://img.shields.io/badge/-Splunk-000000?style=flat" height="25" alt="Splunk">
  <img src="https://img.shields.io/badge/-Falcon%20Next--Gen%20SIEM-FC0000?style=flat&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA1MTIgNTEyIiBmaWxsPSIjZmZmIj48cGF0aCBmaWxsPSIjZmZmIiBkPSJNNTAzLjIgNTEyYy0xNy43LTM4LjgtNTMtOTAtMTkwLjctMTYyLjRjLTYzLjYtMzUuMy0xNzEuMy04OC4zLTI2OC40LTE5MC43YzguOSAzNy4xIDU0LjggMTE4LjMgMjQ5IDIxOC45QzM0NiA0MDYuMSA0MzcuOCA0MzQuMyA1MDMuMiA1MTJtLTE3LjctNzAuNmMtMTUuOS00Ny43LTQ0LjEtMTA3LjctMTgxLjgtMTk2QzIzNi42IDIwMS4zIDEzNy43IDE0NC44IDguOCAwYzguOCAzOC44IDQ5LjQgMTM5LjUgMjU2IDI3MC4xYzY3LjEgNDcuNyAxNTUuNCA3NS45IDIyMC43IDE3MS4zIi8%2BPC9zdmc%2B" height="25" alt="Falcon Next-Gen SIEM">
  <img src="https://img.shields.io/badge/-Cortex%20XSIAM-FA582D?style=flat&logo=paloaltonetworks&logoColor=white" height="25" alt="Cortex XSIAM">
  <img src="https://img.shields.io/badge/-Sumo%20Logic-000080?style=flat" height="25" alt="Sumo Logic">
</p>
 
### 🔧 Network Analysis
<p>
  <img src="https://img.shields.io/badge/-Wireshark-1679A7?style=flat&logo=wireshark&logoColor=white" height="25" alt="Wireshark">
  <img src="https://img.shields.io/badge/-Nmap-4682B4?style=flat&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0ibTE5LjA3IDQuOTNsLTEuNDEgMS40MUE4IDggMCAwIDEgMjAgMTJhOCA4IDAgMCAxLTggOGE4IDggMCAwIDEtOC04YzAtNC4wOCAzLjA1LTcuNDQgNy03LjkzdjIuMDJDOC4xNiA2LjU3IDYgOS4wMyA2IDEyYTYgNiAwIDAgMCA2IDZhNiA2IDAgMCAwIDYtNmMwLTEuNjYtLjY3LTMuMTYtMS43Ni00LjI0bC0xLjQxIDEuNDFDMTUuNTUgOS45IDE2IDEwLjkgMTYgMTJhNCA0IDAgMCAxLTQgNGE0IDQgMCAwIDEtNC00YzAtMS44NiAxLjI4LTMuNDEgMy0zLjg2djIuMTRjLS42LjM1LTEgLjk4LTEgMS43MmEyIDIgMCAwIDAgMiAyYTIgMiAwIDAgMCAyLTJjMC0uNzQtLjQtMS4zOC0xLTEuNzJWMmgtMUExMCAxMCAwIDAgMCAyIDEyYTEwIDEwIDAgMCAwIDEwIDEwYTEwIDEwIDAgMCAwIDEwLTEwYzAtMi43Ni0xLjEyLTUuMjYtMi45My03LjA3Ii8%2BPC9zdmc%2B" height="25" alt="Nmap">
</p>
 
### ☁️ Cloud & Identity
<p>
  <img src="https://img.shields.io/badge/-Azure-0078D4?style=flat&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTEzLjA1IDQuMjRMNi41NiAxOC4wNUwyIDE4bDUuMDktOC43NnptLjcgMS4wOUwyMiAxOS43Nkg2Ljc0bDkuMy0xLjY2bC00Ljg3LTUuNzl6Ii8%2BPC9zdmc%2B" height="25" alt="Azure">
  <img src="https://img.shields.io/badge/-Microsoft%20Entra%20ID-0078D4?style=flat&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTIgM2g5djlIMnptOSAxOUgydi05aDl6TTIxIDN2OWgtOVYzem0wIDE5aC05di05aDl6Ii8%2BPC9zdmc%2B" height="25" alt="Microsoft Entra ID">
</p>
 
## 📜 Certifications
<p>
  <a href="https://www.credly.com/badges/c4409a6b-cbc3-440c-ba25-13d478bd55e5"><img src="https://img.shields.io/badge/-SecurityX%20(CASP%2B)-C8202F?style=flat&logo=comptia&logoColor=white&logoSize=auto" height="25" alt="CompTIA SecurityX (CASP+)"></a>
  <a href="https://www.credly.com/badges/169e383d-80ba-4a0a-b12b-b1cf447bac8e"><img src="https://img.shields.io/badge/-CySA%2B-C8202F?style=flat&logo=comptia&logoColor=white&logoSize=auto" height="25" alt="CompTIA CySA+"></a>
  <a href="https://www.credly.com/badges/8ed7f32d-6a82-4aab-9079-8fec5bcef846"><img src="https://img.shields.io/badge/-PenTest%2B-C8202F?style=flat&logo=comptia&logoColor=white&logoSize=auto" height="25" alt="CompTIA PenTest+"></a>
  <a href="https://www.credly.com/badges/9283e8db-5d15-40a4-af14-5b44b5fcc42c"><img src="https://img.shields.io/badge/-Security%2B-C8202F?style=flat&logo=comptia&logoColor=white&logoSize=auto" height="25" alt="CompTIA Security+"></a>
</p>

