<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:005571,100:d94f00&height=180&section=header&text=Marwane%20El%20Jaafari&fontSize=40&fontColor=ffffff&fontAlignY=38&desc=DevSecOps%20%26%20Cybersecurity%20Engineering%20Student%20%40%20ESIEA&descAlignY=60&descSize=16" width="100%"/>

**Building hardened bare-metal cybersecurity infrastructure, automated security pipelines, and distributed Python orchestration systems.**

<p>
  <a href="https://www.linkedin.com/in/marwane-el-jaafari/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/marwane14/Homelab-Experiments/actions/workflows/devsecops-security.yml">
    <img src="https://github.com/marwane14/Homelab-Experiments/actions/workflows/devsecops-security.yml/badge.svg" alt="DevSecOps Security"/>
  </a>
</p>

</div>

---

## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">
        <a href="https://github.com/marwane14/Homelab-Experiments">🛡️ Homelab-Experiments</a>
      </h3>
      <p align="center">
        <a href="https://github.com/marwane14/Homelab-Experiments">
          <img src="https://raw.githubusercontent.com/marwane14/Homelab-Experiments/main/assets/wazuh-discover-opnsense-logs.jpg" alt="Wazuh SIEM & OPNsense Homelab" width="100%"/>
        </a>
      </p>
      <ul>
        <li><b>Perimeter &amp; Segmentation:</b> Protectli OPNsense, 802.1Q VLANs (<code>VLAN_SERVEURS</code> / <code>VLAN_PERSONNEL</code>), Default Deny policies.</li>
        <li><b>SIEM &amp; IDS:</b> Containerized <b>Wazuh v4.14.9</b> + OpenSearch ingesting OPNsense &amp; <b>Suricata</b> (<code>eve.json</code>, Syslog <code>UDP/514</code>).</li>
        <li><b>Zero-Trust Access &amp; PKI:</b> WireGuard Full-Tunnel + Wake-on-LAN, Tailscale Wayland RDP, automated Let's Encrypt DNS-01 TLS (Cloudflare).</li>
        <li><b>Shift-Left CI/CD:</b> GitHub Actions running <b>Trivy</b> &amp; <b>Checkov</b> on every push.</li>
      </ul>
      <p align="center">
        <a href="https://github.com/marwane14/Homelab-Experiments/tree/main/writeups/Homelab-Experiments/01-OPNsense-VLAN-Segmentation-DHCP-Migration">Lab 01 VLANs</a> ·
        <a href="https://github.com/marwane14/Homelab-Experiments/tree/main/writeups/Homelab-Experiments/03-WireGuard-Full-Tunnel-WoL">Lab 03 WireGuard</a> ·
        <a href="https://github.com/marwane14/Homelab-Experiments/tree/main/writeups/Homelab-Experiments/04-Proxmox-ACME-TLS-Cloudflare">Lab 04 ACME TLS</a> ·
        <a href="https://github.com/marwane14/Homelab-Experiments/tree/main/writeups/Homelab-Experiments/06-Wazuh-SIEM-OPNsense-Suricata">Lab 06 Wazuh SIEM</a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center">
        <a href="https://github.com/marwane14/noctarium-ai-pipeline">🤖 Noctarium AI Pipeline</a>
      </h3>
      <p align="center">
        <a href="https://github.com/marwane14/noctarium-ai-pipeline">
          <img src="https://raw.githubusercontent.com/marwane14/noctarium-ai-pipeline/main/docs/mission-control.jpg" alt="Noctarium Mission Control" width="100%"/>
        </a>
      </p>
      <ul>
        <li><b>Distributed Orchestration:</b> Human-in-the-Loop pipeline automating 2D → 3D asset generation (<code>.glb</code>) and sandboxed Godot validation.</li>
        <li><b>Backend &amp; Real-Time UI:</b> <b>Python 3.12</b>, <b>FastAPI</b>, WebSockets, and Mission Control dashboard for side-by-side 2D/3D review.</li>
        <li><b>Automation &amp; Alerts:</b> <b>Docker Compose</b>, <b>MCP</b> (Model Context Protocol), <b>ComfyUI</b> (Hunyuan3D 2.1 ROCm), and <b>n8n</b> SMTP alerting.</li>
        <li><b>Guardrails:</b> Strict sandbox isolation (<code>res://sandbox/</code>, <code>res://addons/</code>) with automated headless checks.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🧰 Technical Stack

| Domain | Tools &amp; Technologies |
| :--- | :--- |
| **Security &amp; Networking** | ![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?style=flat-square&logo=opnsense&logoColor=white) ![Suricata](https://img.shields.io/badge/Suricata_IDS-E33B2B?style=flat-square) ![Wazuh](https://img.shields.io/badge/Wazuh_SIEM-005571?style=flat-square) ![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white) ![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white) ![Nmap](https://img.shields.io/badge/Nmap-004043?style=flat-square) ![Wireshark](https://img.shields.io/badge/Wireshark-1678F2?style=flat-square&logo=wireshark&logoColor=white) |
| **Infrastructure &amp; DevSecOps** | ![Proxmox](https://img.shields.io/badge/Proxmox_VE-E57000?style=flat-square&logo=proxmox&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square) ![Checkov](https://img.shields.io/badge/Checkov-4A154B?style=flat-square) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white) ![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=flat-square&logo=archlinux&logoColor=white) ![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white) |
| **Development &amp; Automation** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white) ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) |

---

## 🔭 Currently Building Next

* Provisioning a lightweight 3-node **K3s** cluster on Proxmox via **Terraform** (`bpg/proxmox`) &amp; **Ansible** hardening playbooks
* Deploying **ArgoCD** GitOps with pod-level `NetworkPolicies` and TLS Ingress
* Feeding Kubernetes telemetry into **Wazuh SIEM** + Python log anomaly detection
