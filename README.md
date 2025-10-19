# Kali Offensive Provisioner

Automated provisioning framework for **Kali Linux** designed to build a fully-tooled Red Team and OSCP-ready environment.
This project uses **Vagrant** and **Ansible** to deploy a reproducible Kali VM across multiple providers (VirtualBox, Libvirt/Proxmox, VMware).

---

## Overview

This repository automates the installation and configuration of a Kali Linux virtual machine with custom tooling, hardening, and workflow improvements.
It includes the setup of shell environments, package updates, and installation of offensive tools not available in official Kali repositories — all through reproducible Ansible roles.

The main goal is to create a **stable, consistent, and exam-ready Kali lab** for penetration testers preparing for the **OffSec OSCP** or similar certifications.

---

## Features

- **Multi-provider Vagrant support**
  - VirtualBox, Libvirt (Proxmox/QEMU-KVM), and VMware Workstation/Fusion
- **Automated provisioning with Ansible**
  - Installs core packages, Docker, and user configuration
- **Pre-configured environment**
  - Zsh, Tmux, and quality-of-life shell improvements
- **Custom tools management**
  - Git-based or binary releases managed via Ansible (see `tools.yml`)
- **Guest Additions / VM agents**
  - Optional installation of VirtualBox Guest Additions or QEMU tools

---

## Directory Structure

```text
.
├── ansible
│ ├── group_vars
│ │ └── all.yml
│ ├── playbook.yml
│ ├── roles
│ │ ├── guest_additions/
│ │ ├── os_prep/
│ │ ├── system_update/
│ │ ├── tmux/
│ │ ├── tools/
│ │ └── zsh/
│ └── vars/
│ └── tools.yml
├── provision.sh
├── README.md
└── Vagrantfile
```

Each Ansible role focuses on a separate aspect of system preparation:

- `system_update`: updates base system and installs core packages
- `os_prep`: creates users, locale, Docker, keyboard settings, and sudo permissions
- `tools`: handles installation of external tools defined in `tools.yml`
- `zsh` and `tmux`: deploy customized terminal environments
- `guest_additions`: installs integration packages depending on the provider

---

## Tool Management (`ansible/vars/tools.yml`)

All third-party tools are defined inside `ansible/vars/tools.yml`.
Each entry describes how the tool is retrieved (Git, release URL, or both), and optionally how to run post-installation commands.

Example definition:

```yaml
tools_list:
  - name: "BloodHound"
    category: "windows/active_directory"
    repo: "https://github.com/SpecterOps/BloodHound.git"
    version: "main"
    release_url:
      - "https://github.com/SpecterOps/bloodhound-cli/releases/latest/download/bloodhound-cli-linux-amd64.tar.gz"
    post_install: "bash -c 'tar -xvzf bloodhound-cli-linux-amd64.tar.gz && ./bloodhound-cli install'"
```

### Available Fields

| Field        | Description                                                        | col3 |
| ------------ | ------------------------------------------------------------------ | ---- |
| name         | Tool name (folder name will match this)                            |      |
| category     | Subfolder under /home/vagrant/Tools/ where the tool will be stored |      |
| repo         | Git repository to clone                                            |      |
| release_url  | List of direct download links for release binaries                 |      |
| version      | Git branch or tag (default: HEAD)                                  |      |
| post_install | Command to run after download (optional)                           |      |

### Kali Tools

In addition to external repositories, native Kali packages can be listed under `kali_tools`:

```yml
kali_tools:
  - nmap
  - feroxbuster
  - john
  - hydra
  - burpsuite
```

These are installed using `apt`.

---

## Vagrant Multi-Provider Configuration

This project supports *VirtualBox*, *Libvirt* (Proxmox / QEMU-KVM), and *VMware* providers using the included `Vagrantfile`.

### Supported Providers

| Provider                    | Command                                  |
| --------------------------- | ---------------------------------------- |
| VirtualBox                  | `vagrant up --provider=virtualbox`     |
| Libvirt / Proxmox           | `vagrant up --provider=libvirt`        |
| VMware (Workstation/Fusion) | `vagrant up --provider=vmware_desktop` |

### Customization

Override VM resources via environment variables before running `vagrant up`:

```bash
export KALI_VM_MEMORY=8192
export KALI_VM_CPUS=4
vagrant up
```

---

## Provisioning Logic

If `ansible/playbook.yml` exists and ansible can be executed correctly, the VM installs Ansible locally and runs it to configure the system.
Alternatively, a custom provision.sh script can be executed instead.

> In the repository, the script is left empty for fallback cases.

---

## Access

```bash
vagrant ssh
```

Default credentials:

`vagrant`:`vagrant`

Tools and scripts will be available under `/home/vagrant/Tools/`.

---

## Packaging

After customizing your environment, you can export it as a reusable box:

```bash
vagrant package --output kali-custom.box
vagrant box add kali-custom kali-custom.box
```

---

## Requirements

- Vagrant ≥ 2.3.x
- Ansible ≥ 2.14 (auto-installed inside the VM)
- One of the supported providers:
    1. VirtualBox
    2. Libvirt (via Proxmox or QEMU/KVM)
    3. VMware Workstation / Fusion

---

## Notes

- Docker is installed and configured for the vagrant user.
- Some tools (e.g., BloodHound) require Docker to be running during installation.
- Provisioning can be safely re-run with:

    ```bash
    vagrant provision
    ```

---
