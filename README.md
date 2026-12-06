<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:005571,100:d94f00&height=180&section=header&text=Marwane%20El%20Jaafari&fontSize=40&fontColor=ffffff&fontAlignY=38&desc=Cybersecurity%20%E2%80%A2%20Systems%20Infrastructure%20%E2%80%A2%20Local%20AI%20Automation%20%40%20ESIEA&descAlignY=60&descSize=15" width="100%"/>

**Building hardened bare-metal cybersecurity infrastructure, local generative AI pipelines, and automated workflows.**

<p>
  <a href="https://www.linkedin.com/in/marwane-eljaafari">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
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
        <li><b>IaC Exploration:</b> Proxmox VE 8.x provisioning workflows with Terraform.</li>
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
        <li><b>Local 3D Generation:</b> <b>ComfyUI</b> (AMD ROCm) with <b>Hunyuan3D 2.1</b> &amp; <b>Tripo</b> to generate 3D meshes and PBR textures locally.</li>
        <li><b>MCP Automation:</b> Interconnected <b>Blender</b> &amp; <b>Godot Engine</b> via Model Context Protocol (<b>MCP</b>) for automated asset import.</li>
        <li><b>Orchestration &amp; Alerts:</b> <b>Docker Compose</b>, <b>n8n</b> SMTP alerts, and AI agent governance (<code>ROADMAP.md</code>, <code>STATE.md</code>, Git sprints).</li>
        <li><b>Guardrails:</b> Strict sandbox isolation (<code>res://sandbox/</code>, <code>res://addons/</code>) with automated headless checks.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🧰 Technical Stack

| Domain | Tools &amp; Technologies |
| :--- | :--- |
| **Security &amp; Networking** | ![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?style=flat-square&logo=opnsense&logoColor=white) ![Suricata](https://img.shields.io/badge/Suricata_IDS-E33B2B?style=flat-square) ![Wazuh](https://img.shields.io/badge/Wazuh_SIEM-005571?style=flat-square) ![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white) ![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white) ![Nmap](https://img.shields.io/badge/Nmap-004043?style=flat-square) ![Wireshark](https://img.shields.io/badge/Wireshark-1678F2?style=flat-square&logo=wireshark&logoColor=white) |
| **Infrastructure &amp; Systems** | ![Proxmox](https://img.shields.io/badge/Proxmox_VE-E57000?style=flat-square&logo=proxmox&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=flat-square&logo=archlinux&logoColor=white) ![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform_(in_progress)-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |
| **Local AI &amp; Automation** | ![ComfyUI](https://img.shields.io/badge/ComfyUI_(ROCm)-EE4C2C?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![Open WebUI](https://img.shields.io/badge/Open_WebUI-111827?style=flat-square) ![MCP](https://img.shields.io/badge/MCP-6366F1?style=flat-square) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![Blender](https://img.shields.io/badge/Blender-F5792A?style=flat-square&logo=blender&logoColor=white) ![Godot](https://img.shields.io/badge/Godot-478CBF?style=flat-square&logo=godotengine&logoColor=white) |
| **Languages &amp; Databases** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Oracle SQL](https://img.shields.io/badge/Oracle_SQL_(coursework)-F80000?style=flat-square&logo=oracle&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white) ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square) |

---

## 🔭 Currently Learning & Building Next

* Deploying a lightweight 3-node **K3s** cluster on Proxmox via **Terraform** &amp; **Ansible**
* Expanding **PyTorch / NumPy** and local LLM / agent workflows (**Ollama**, **MCP**)
* Building practical database projects with **Oracle SQL**
