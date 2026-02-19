# Pre-Built Ludus Environments

## Table of Contents

- [Official Ludus Documentation](#official-ludus-documentation)
- [Active Directory Environments](#active-directory-environments)
- [Security Tool Environments](#security-tool-environments)
- [Vulnerability Labs](#vulnerability-labs)
- [Quick Reference: Environment by Goal](#quick-reference-environment-by-goal)

## Official Ludus Documentation

- Environment Guides: https://docs.ludus.cloud/docs/category/environment-guides
- Build Templates (quick start): https://docs.ludus.cloud/docs/quick-start/build-templates
- General Configuration: https://docs.ludus.cloud/docs/configuration

## Active Directory Environments

### GOAD (Game of Active Directory)

**Description:** Multi-domain AD environment with 5 VMs for practicing AD attacks. Based on the popular GOAD project by Orange Cyberdefense.

**Templates Required:**
- `win2019-server-x64-template`
- `win2016-server-x64-template`

**Roles/Collections:**
- External GOAD provisioning (ansible playbooks run from local machine)

**Resources:** ~40GB RAM, 10+ CPUs recommended

**Setup:**
```bash
git clone https://github.com/Orange-Cyberdefense/GOAD
cd GOAD
# Use the ludus provider
ludus range config set -f ad/GOAD/providers/ludus/config.yml
ludus range deploy
# After deploy, run GOAD ansible from local machine
```

**Ref:** https://github.com/Orange-Cyberdefense/GOAD

---

### GOAD-NHA (GOAD - NHA Variant)

**Description:** An alternative GOAD lab topology (NHA - Not Hardened Active Directory). Different domain structure for varied attack practice.

**Templates Required:**
- `win2019-server-x64-template`

**Setup:** Same workflow as GOAD but uses `ad/NHA/providers/ludus/` config.

---

### GOAD-SCCM

**Description:** GOAD variant that includes SCCM (System Center Configuration Manager) for practicing SCCM-specific attacks.

**Templates Required:**
- `win2019-server-x64-template`
- `win2016-server-x64-template`

**Setup:** Same workflow as GOAD but uses `ad/SCCM/providers/ludus/` config.

---

### Basic AD Network

**Description:** Simple Active Directory network with a DC, workstation, and Kali attack box. Good starting point for AD beginners.

**Templates Required:**
- `win2022-server-x64-template` or `win2019-server-x64-template`
- `win11-22h2-x64-enterprise-template`
- `kali-x64-desktop-template`

**Config:**
```yaml
ludus:
  - vm_name: "{{ range_id }}-ad-dc-win2022"
    hostname: "{{ range_id }}-DC01"
    template: win2022-server-x64-template
    vlan: 10
    ip_last_octet: 11
    ram_gb: 4
    cpus: 2
    windows:
      sysprep: true
    domain:
      fqdn: ludus.network
      role: primary-dc

  - vm_name: "{{ range_id }}-ad-win11"
    hostname: "{{ range_id }}-WIN11"
    template: win11-22h2-x64-enterprise-template
    vlan: 10
    ip_last_octet: 21
    ram_gb: 4
    cpus: 2
    windows:
      sysprep: true
    domain:
      fqdn: ludus.network
      role: member

  - vm_name: "{{ range_id }}-kali"
    hostname: "{{ range_id }}-kali"
    template: kali-x64-desktop-template
    vlan: 99
    ip_last_octet: 1
    ram_gb: 4
    cpus: 2
    linux: true
    testing:
      snapshot: false
      block_internet: false
```

---

### SANS Workshop: AD Privilege Escalation with Empire

**Description:** Self-guided AD security exercise covering Kerberos-based privilege escalation: Kerberoasting, DCSync, SID History Abuse, Unconstrained Delegation.

**Templates Required:**
- `win2019-server-x64-template`
- `kali-x64-desktop-template`

**Setup:**
```bash
git clone https://github.com/aleemladha/SANS-Workshop-Lab
ludus range config set -f SANS-Workshop-Lab/ad/SANS/providers/ludus/config.yml
ludus range deploy
# Then run external ansible playbooks
```

**Workbook:** https://logout.gitbook.io/ad-privesc-with-empire

---

### BarbHack CTF 2024 (Gotham City AD Lab)

**Description:** CTF-style AD lab with multiple domains, trusts, and misconfigurations. Reproduces the BarbHack 2024 CTF environment.

**Templates Required:**
- `win2019-server-x64-template`

**Setup:**
```bash
git clone https://github.com/Fromusic/GothamCity
ludus range config set -f GothamCity/ludus/config.yml
ludus range deploy
# Then run external ansible from local machine
```

---

### Netexec Workshop (leHACK 2024)

**Description:** Workshop environment for practicing with NetExec (formerly CrackMapExec) across an AD environment.

**Templates Required:**
- `win2019-server-x64-template`
- `win2016-server-x64-template`
- `kali-x64-desktop-template`

**Setup:** Uses external ansible playbooks from the workshop repo.

---

## Security Tool Environments

### SCCM Lab

**Description:** Full Microsoft Configuration Manager (SCCM) environment with site server, SQL, distribution point, management point, DC, and workstation.

**Templates Required:**
- `win2022-server-x64-template`
- `win11-22h2-x64-enterprise-template`

**Collection:** `synzack.ludus_sccm`

**Important Notes:**
- `.local` domain suffixes do NOT work with SCCM - use `.domain` or `.lab`
- All 4 site server roles required (no standalone option)
- All SCCM hostnames must be 15 chars or less

**Setup:**
```bash
ludus ansible collection add synzack.ludus_sccm
ludus range config get > config.yml
# Edit config to add SCCM roles (see docs for full config)
ludus range config set -f config.yml
ludus range deploy
```

**Resources:** 6 VMs, ~24GB RAM minimum

---

### ADCS Lab (Active Directory Certificate Services)

**Description:** AD environment with misconfigured certificate services for practicing ADCS attacks (ESC1-ESC8).

**Templates Required:**
- `win2022-server-x64-template`
- `win11-22h2-x64-enterprise-template`

**Roles:** `badsectorlabs.ludus_adcs`

**Setup:**
```bash
ludus ansible roles add badsectorlabs.ludus_adcs
# Edit config to add ADCS role to DC
ludus range deploy
```

---

### Elastic Security Lab

**Description:** Elastic SIEM with Elastic Agent deployed to Windows endpoints. Includes Elasticsearch, Kibana, and Fleet Server.

**Templates Required:**
- `debian-12-x64-server-template`
- `win2019-server-x64-template` (or any Windows template)

**Roles:**
- `badsectorlabs.ludus_elastic_container` (on Linux server)
- `badsectorlabs.ludus_elastic_agent` (on Windows endpoints, depends on container)

**Config Example:**
```yaml
ludus:
  - vm_name: "{{ range_id }}-elastic"
    hostname: "{{ range_id }}-elastic"
    template: debian-12-x64-server-template
    vlan: 20
    ip_last_octet: 2
    ram_gb: 8
    cpus: 4
    linux: true
    roles:
      - badsectorlabs.ludus_elastic_container

  - vm_name: "{{ range_id }}-dc"
    hostname: "{{ range_id }}-DC01"
    template: win2019-server-x64-template
    vlan: 10
    ip_last_octet: 11
    ram_gb: 4
    cpus: 2
    windows:
      sysprep: true
    domain:
      fqdn: ludus.network
      role: primary-dc
    roles:
      - name: badsectorlabs.ludus_elastic_agent
        depends_on:
          - vm_name: "{{ range_id }}-elastic"
            role: badsectorlabs.ludus_elastic_container
```

---

### Splunk Attack Range

**Description:** Splunk instance with forwarders on Windows and Linux endpoints for detection engineering and threat hunting.

**Templates Required:**
- `ubuntu-22.04-x64-server-template` (must be added and built)
- `win2022-server-x64-template`

**Roles:**
- `p4t12ick.ludus_ar_splunk` (Splunk server)
- `p4t12ick.ludus_ar_windows` (Windows forwarder)
- `p4t12ick.ludus_ar_linux` (Linux forwarder)

**Setup:**
```bash
# Add Ubuntu 22.04 template first
git clone https://gitlab.com/badsectorlabs/ludus
cd ludus/templates
ludus templates add -d ubuntu-22.04-x64-server
ludus templates build

# Add roles
ludus ansible roles add p4t12ick.ludus_ar_splunk
ludus ansible roles add p4t12ick.ludus_ar_windows
ludus ansible roles add p4t12ick.ludus_ar_linux
```

**Resources:** Splunk server needs 16GB RAM, 8 CPUs

**Access:** Splunk web at `http://10.X.20.1:8000` (admin:changeme123!)

---

## Vulnerability Labs

### Malware Lab (xz Backdoor)

**Description:** Lab environment for analyzing the xz-utils backdoor (CVE-2024-3094). Includes a vulnerable system and analysis tools.

**Templates Required:**
- `debian-12-x64-server-template`

**Roles:** `badsectorlabs.ludus_xz_backdoor`

**Setup:**
```bash
ludus ansible roles add badsectorlabs.ludus_xz_backdoor
# Add role to Debian VM in config
ludus range deploy
```

---

### Vulhub

**Description:** Deploy Docker-based vulnerable environments from the Vulhub project. Supports hundreds of CVEs.

**Templates Required:**
- `debian-12-x64-server-template`

**Role:** `badsectorlabs.ludus_vulhub`

**Config:**
```yaml
ludus:
  - vm_name: "{{ range_id }}-vulhub"
    hostname: "{{ range_id }}-vulhub"
    template: debian-12-x64-server-template
    vlan: 20
    ip_last_octet: 1
    ram_gb: 4
    cpus: 2
    linux: true
    testing:
      snapshot: false
      block_internet: false
    roles:
      - badsectorlabs.ludus_vulhub
    role_vars:
      vulhub_envs:
        - confluence/CVE-2023-22527
        - airflow/CVE-2020-11978
```

**Setup:**
```bash
ludus ansible roles add badsectorlabs.ludus_vulhub
ludus range config set -f config.yml
ludus range deploy -t user-defined-roles
```

---

### Pivot Lab

**Description:** Comprehensive network pivoting training lab with multiple network segments, exploitable services, and various pivoting tools pre-installed (chisel, ligolo-ng, socat, SSF, sshuttle, etc.).

**Templates Required:**
- `kali-x64-desktop-template`
- `debian-12-x64-server-template`
- `win2022-server-x64-template`

**Roles:**
- `badsectorlabs.ludus_vulhub`
- `geerlingguy.docker`

**Resources:** Multiple VMs across 3+ VLANs

**Covers:**
- SSH tunneling (local, remote, dynamic port forwarding)
- Chisel (forward/reverse SOCKS, port forwarding)
- Ligolo-ng (TUN-based pivoting)
- Socat (bidirectional relay)
- SSF (Secure Socket Funneling)
- sshuttle (VPN over SSH)
- Neo-reGeorg (HTTP tunneling)
- Weevely (web shell pivoting)
- CVE exploitation (CVE-2024-47176, CVE-2025-32433, CVE-2022-3229)

---

## Quick Reference: Environment by Goal

| Goal | Recommended Environment |
|------|------------------------|
| Learn AD attacks | Basic AD Network, GOAD |
| Practice Kerberos attacks | SANS Workshop |
| SCCM attacks | SCCM Lab, GOAD-SCCM |
| Certificate attacks (ADCS) | ADCS Lab |
| Detection engineering | Elastic Security Lab, Splunk Attack Range |
| Network pivoting | Pivot Lab |
| Malware analysis | Malware Lab |
| Web vulnerability practice | Vulhub |
| CTF practice | BarbHack CTF 2024 |
| Tool workshop (NetExec) | Netexec Workshop |
