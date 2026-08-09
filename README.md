<h1 align="center">Lucas Turossi · @xn0kkx</h1>

<h3 align="center">Offensive Security · DevSecOps · Exploit Dev</h3>

<p align="center">
  <img src="assets/hacking.gif" width="200" alt="pixel-art hacker" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/xn0kkx/"><img src="https://img.shields.io/badge/Open_to-Remote-brightgreen?style=flat-square"/></a>
  <img src="https://img.shields.io/badge/Location-Brazil-009c3b?style=flat-square"/>
  <img src="https://img.shields.io/badge/Focus-Offensive_Security_+_Red_Team-red?style=flat-square"/>
  <img src="https://img.shields.io/badge/Certified-AWS-orange?style=flat-square"/>
  <img src="https://img.shields.io/badge/DCPT-in_progress-blue?style=flat-square"/>
</p>

###

## Who I am

I am an offensive security professional who finds how systems, applications, and networks fail
before real attackers do. **My edge is range** — I don't just discover vulnerabilities, I understand
how environments are built, operated, monitored, attacked, and recovered.

###

## What I do

I run **penetration tests, vulnerability assessments, and red team-style engagements** across web
applications, APIs, and infrastructure. I map attack surface, exploit real weaknesses, then help
teams prioritize and fix what actually matters.

- **Exploitation depth** — SSRF into cloud metadata, HTTP Host header attacks, and request smuggling
  at the infra-application boundary.
- **Crisis work** — incident investigation, malware and ransomware recovery, and hardening to stop
  recurrence.
- **Operator's range** — 7+ years across telecom networks, network operations, and administering
  thousands of production servers (Linux, AWS, Kubernetes) for enterprise clients. I have lived both
  sides, attacker and operator, so my findings are realistic and my recommendations are actually
  shippable.
- **Automation-first** — co-founder of **Cyberforce Security**, an AI-assisted pentesting platform
  with autonomous LLM agents (FastAPI, PostgreSQL, Kubernetes, RAG, MCP), pairing offensive depth
  with heavy automation to make security testing scalable.

###

## Stack

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" height="40" alt="linux" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/amazonwebservices/amazonwebservices-line-wordmark.svg" height="40" alt="aws" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kubernetes/kubernetes-plain.svg" height="40" alt="kubernetes" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/terraform/terraform-original.svg" height="40" alt="terraform" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/ansible/ansible-original.svg" height="40" alt="ansible" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jenkins/jenkins-line.svg" height="40" alt="jenkins" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/githubactions/githubactions-original.svg" height="40" alt="github actions" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/grafana/grafana-original.svg" height="40" alt="grafana" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="40" alt="python" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" height="40" alt="bash" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" height="40" alt="c" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" height="40" alt="go" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" height="40" alt="fastapi" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="40" alt="postgresql" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original.svg" height="40" alt="redis" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nginx/nginx-original.svg" height="40" alt="nginx" />
</div>

**Security tooling:** `Burp Suite` · `Metasploit` · `Nmap` · `Wireshark` · `ProjectDiscovery (subfinder/httpx/nuclei)` · `ffuf` · `BloodHound` · `Wazuh` · `SonarQube` · `Snyk`

**Methodologies:** `OWASP Top 10` · `OWASP API Top 10` · `MITRE ATT&CK` · `Cyber Kill Chain` · `Diamond Model` · `PortSwigger Academy`

###

## Featured Work

### Exploit development & security research
- **[CVE-2026-31431 · CopyFail Linux Kernel LPE](https://github.com/xn0kkx/CVE-2026-31431_CopyFail_LinuxKernel_LPE)** — Educational rewrite of the Copy Fail PoC: Linux kernel local privilege escalation via `algif_aead` in-place crypto + `splice()` page-cache write.
- **[Exploit_Sync_Breeze · CVE-2017-14980](https://github.com/xn0kkx/Exploit_Sync_Breeze_v10.0.28_CVE-2017-14980)** — Public PoC: stack-based buffer overflow in Sync Breeze Enterprise 10.0.28 (`/login` `username` parameter). Reversing, shellcode, reproduction.
- **[ClaudeStealer](https://github.com/xn0kkx/ClaudeStealer)** — Research on the attack surface of LLM coding-assistant runtimes.

### Offensive tooling (where infra meets attack)
- **[SSH_C2C](https://github.com/xn0kkx/SSH_C2C)** — Command-and-control over the SSH protocol, multi-host orchestration.
- **[CNPJHarvest](https://github.com/xn0kkx/CNPJHarvest)** — Brazilian corporate OSINT pipeline.
- **[ShinobiRecon](https://github.com/xn0kkx/ShinobiRecon)** — Reconnaissance automation.

### Infrastructure & DevSecOps
- **[SysAdmin-Toolkit](https://github.com/xn0kkx/SysAdmin-Toolkit)** — Linux automation for provisioning, hardening, and monitoring.
- **[terraform-security-baseline](https://github.com/xn0kkx/terraform-security-baseline)** — Hardened AWS baseline (IAM least-privilege, S3 SSE-KMS, CloudTrail, security groups, KMS rotation) with `tfsec` + `checkov` CI.
- **[k8s-security-hardening](https://github.com/xn0kkx/k8s-security-hardening)** — Pod Security Standards, NetworkPolicies, OPA Gatekeeper, Falco rules, Cosign verification.

### Studies & content
- **[DCPT-Studies-Notes](https://github.com/xn0kkx/DCPT-Studies-Notes)** — Public study log for the DESEC Certified Pentester.

###

## Stats

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=xn0kkx&show_icons=true&theme=react&hide_border=true&count_private=true" height="170"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=xn0kkx&layout=compact&theme=react&hide_border=true" height="170"/>
</div>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=xn0kkx&radius=16&theme=react&area=true&order=5" height="300" alt="activity-graph"/>
</div>

###

## Contact

<div align="center">
  <a href="https://www.linkedin.com/in/xn0kkx/" target="_blank">
    <img src="https://raw.githubusercontent.com/maurodesouza/profile-readme-generator/master/src/assets/icons/social/linkedin/default.svg" width="52" height="40" alt="linkedin" />
  </a>
  <a href="https://x.com/xn0kkx" target="_blank">
    <img src="https://raw.githubusercontent.com/maurodesouza/profile-readme-generator/master/src/assets/icons/social/twitter/default.svg" width="52" height="40" alt="twitter" />
  </a>
  <a href="https://discord.com/users/687705571834462221" target="_blank">
    <img src="https://raw.githubusercontent.com/maurodesouza/profile-readme-generator/master/src/assets/icons/social/discord/default.svg" width="52" height="40" alt="discord" />
  </a>
  <a href="https://tryhackme.com/p/N0KK" target="_blank">
    <img src="https://raw.githubusercontent.com/maurodesouza/profile-readme-generator/master/src/assets/icons/social/tryhackme/default.svg" width="52" height="40" alt="tryhackme" />
  </a>
</div>

<p align="center">
  <strong>Email:</strong> lturossi at proton dot me · <strong>GitHub:</strong> @xn0kkx
</p>

<p align="center">
  <em>Open to remote Penetration Testing · Red Team · Offensive Security · AI Security roles · AWS Certified · DCPT in progress · Fluent English · US/EU overlap · Brazil-based</em>
</p>
