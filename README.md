<p align="center">
<img src="assets/banner.svg" alt="Luca Arbia, security architect: PAM, secrets management, self-hosted infrastructure" width="100%">
</p>

## Hi, I'm Luca

Security architect based in Italy. My day job is privileged access management. In my spare time I run a homelab where every service lives in Git, updates arrive as merge requests, and secrets stay out of the repositories and out of `.env` files.

Some of what I build there turns out to be useful beyond my own rack. This is where I publish it.

## Projects

![Map of the projects: compose-gitops and infisical-systemd-tpm around Docker Compose hosts, privx-onprem-ha for privileged access, strix-halo-llm-server for local AI](docs/images/map.svg)

| Project | What it does | Status |
| --- | --- | --- |
| [infisical-systemd-tpm](https://github.com/LukArby/infisical-systemd-tpm) | Docker Compose secrets from Infisical with no `.env` files on disk, and the machine credential sealed by the host's TPM | Released |
| [privx-onprem-ha](https://github.com/LukArby/privx-onprem-ha) | Install kit for SSH PrivX 46 on-premises in high availability: one variables file, one script per node role, HAProxy template and production runbooks | Released |
| [strix-halo-llm-server](https://github.com/LukArby/strix-halo-llm-server) | Local LLM server on an AMD Strix Halo mini PC: BIOS, GPU memory tuning to 84 GiB, llama.cpp over Vulkan in router mode, benchmarks and firewall | Released |
| [compose-gitops](https://github.com/LukArby/compose-gitops) | Docker Compose updates without Kubernetes: Renovate merge requests, Ansible deploy with health check and rollback, secrets masked in logs | Released |
| [conjur-oss-lab](https://github.com/LukArby/conjur-oss-lab) | Conjur for people who already know PAM: a study guide in eight chapters and a Conjur Open Source lab you can rebuild with Docker Compose | Released |
| [cyberark-pam-install-guide](https://github.com/LukArby/cyberark-pam-install-guide) | Installing CyberArk PAM Self-Hosted component by component, with firewall flows, checklists and troubleshooting, plus a 14.x to 15.2 upgrade guide and runbook | Released |

## What I work with

| Area | Tools |
| --- | --- |
| Privileged access | CyberArk, PrivX |
| Secrets | Infisical, Conjur, systemd-creds with TPM 2.0 |
| Infrastructure as code | OpenTofu, Ansible |
| Delivery | Docker Compose, GitLab CI, Renovate |
| Platform | Proxmox, OPNsense, Traefik |
| Local AI | llama.cpp on AMD Strix Halo |

## Ground rules

Everything here is personal work, written on my own time and shared as is under the MIT license. Nothing in these repositories comes from an employer or a customer.
