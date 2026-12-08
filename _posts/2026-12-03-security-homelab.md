---
layout: post
title: "Building a Security Homelab from Scratch: Proxmox, Packer, Terraform & Ansible"
description: "A Proxmox lab with an isolated attack network, five VM templates built from code, VMs deployed with Terraform and Ansible, a lab firewall and a Splunk SIEM."
categories: projects
tags: [homelab, proxmox, infrastructure-as-code, siem, splunk, projects]
image: /assets/images/01-architecture.png
stack: "Proxmox VE · OPNsense · Packer · Terraform · Ansible · KeePassXC · Tailscale · Docker · Splunk"
---

I now have a working security lab where I can build Windows and Linux machines from code, deploy them with one command, and configure them automatically. It runs on Proxmox on an old mini PC that used to be my dad's, and I can reach it remotely from school.

## Why I built this

I've tinkered with homelabs for years with a friend. This time I wanted something closer to how real infrastructure is run: templates instead of hand-built VMs, secrets kept out of plain text, and an isolated network for attack and malware practice.

To get there, I followed The Homelab Almanac from the Taggart Institute, chapter by chapter.

This post covers everything through Chapter 21: the network, the jumpbox, DNS, a private certificate authority, five Packer templates, Terraform, Ansible, a Docker host, a Kali attack box, a lab firewall and a Splunk SIEM. I also kept notes on what broke along the way, which taught me more than the parts that worked.

## How the lab is laid out

Everything runs on one Proxmox node named `pve`. An OPNsense VM routes between my home network and two internal lab networks. Infrastructure holds the tools I trust, and the Isolation Lab holds machines I plan to attack or infect.

{% include figure.html src="/assets/images/01-architecture.png" alt="Lab architecture: a home network with Tailscale feeds an OPNsense router on the Proxmox host, which serves an Infrastructure network with the jumpbox and an Isolation Lab network with the lab VMs." caption="One Proxmox host, two lab networks behind OPNsense." %}

The jumpbox is the only place I work from. It holds the build tools and the Seclab repo, and it reaches both networks, so lab machines never need direct access to my home network.

## Laying the foundation

Before building any lab machines, I set up the services everything else depends on. These were Chapters 4 through 9 of the Almanac.

1. **Jumpbox.** I moved the jumpbox to static addresses on both networks (192.168.99.3 and 10.1.99.3) and installed the QEMU guest agent so Proxmox can see inside the VMs.
2. **DNS.** OPNsense runs Dnsmasq for DHCP and Unbound for DNS. Machines on Infrastructure get `sec.lab` names, and machines on the Isolation Lab get `iso.sec.lab` names, so I can reach anything by hostname instead of IP.
3. **Tooling.** I installed Packer, Terraform, Ansible and the lab scripts on the jumpbox, cloned the Seclab repo, and made my own `mylab` branch for my changes.
4. **Secrets.** Every password and API token lives in a KeePassXC database. The build scripts pull secrets from it at runtime, so nothing sensitive sits in a config file.
5. **PKI.** I created a private certificate authority with easy-rsa (`ca.sec.lab`), issued the router a certificate, and stood up Caddy as an ACME server so lab services can request their own certificates automatically.

For remote access, I put Tailscale on the Proxmox host itself. That lets me reach the lab from GMU without opening any ports on my home network.

## Building templates with Packer

I now have five VM templates, all built from code. Packer boots each OS installer in Proxmox, answers the setup prompts automatically, and converts the finished VM into a template.

| Template | VM ID | How it was built |
| --- | --- | --- |
| seclab-ubuntu-24-04 | 102 | Packer, Ubuntu autoinstall |
| seclab-kali | 103 | Packer, Debian preseed |
| seclab-win11-ws | 104 | Packer, Windows Autounattend |
| seclab-win-server-25 | 105 | Packer, Windows Autounattend |
| seclab-dc-25 | 106 | Full clone of 105, then Sysprep |

Every build follows the same pattern. First, I get the install ISO onto Proxmox, name it to match the config, and put its SHA256 hash into `config.pkr.hcl`. For Windows, `seclab-mkiso` then builds a small Autounattend ISO with my KeePassXC secrets injected. Last, `seclab-packer build .` runs the build.

I skipped Windows 10 because my copy of the repo has no `win-10-ws` folder. I also built only Server 2025 and skipped 2019 and 2022 for now. I'll add 2019 later as a weaker target for Active Directory attack practice.

**The domain controller template.** Every clone of a Windows template shares the same machine SID, and a domain join fails if the DC has the same SID as the joining machine. So I made a full clone of the Server 2025 template, then ran:

```
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /reboot /unattend:E:\autounattend.xml
```

That reset the SID and reapplied my answer file. After a short out-of-box setup, I confirmed `sshd` was running and converted the VM into its own template.

## Deploying with Terraform and configuring with Ansible

Templates are only useful once you can stamp out machines from them. Terraform deploys VMs from the templates, and Ansible configures them after they boot.

**Terraform.** The `single-workstation` plan clones the Windows 11 template and gives the new VM a network card on both Infrastructure and the Isolation Lab. A provisioner then SSHes in to rename the machine. Because my Proxmox node is named `pve` instead of the book's default, I pass both values on the command line:

```
tf apply -var template_id=104 -var proxmox_host=pve
```

The VM came up with `192.168.99.100` on Infrastructure and `10.1.99.204` on the Isolation Lab. After a reboot to apply the rename, it was reachable as `workstation.sec.lab`.

One thing to know: Terraform's state file stores secrets in cleartext. That's a long-standing Terraform issue, so I keep `terraform.tfstate` out of git and out of screenshots.

**Ansible.** Ansible pushes configuration to machines over SSH, using an inventory of hostnames and credentials looked up from KeePassXC. My first playbook installs Sysmon with a community config for better Windows logging. The second enables RDP so I can use a remote desktop instead of the Proxmox console. Both playbooks ran cleanly: Sysmon is running as an automatic service, and I can RDP into the workstation from the jumpbox with its local account. Once that was confirmed, I tore the workstation down with `terraform destroy`.

## Two permanent machines: a Docker host and an attack box

With the pipeline working, I deployed the first two VMs that stay up for good. Both followed the same pattern: Terraform builds the VM from a template, then an Ansible playbook turns it into what it's meant to be.

**Docker host.** Terraform cloned the Ubuntu template and gave the VM a NIC on each network. A provisioner drops in a Netplan file that sets a static `192.168.99.4` on Infrastructure, while the Isolation Lab NIC uses DHCP so lab machines can reach its services without extra firewall rules. I added a `docker.sec.lab` override in Unbound so the name resolves. Then the `docker` playbook installed Docker, and `docker container run hello-world` confirmed it works.

**Kali attack box.** Terraform cloned the Kali template, and the `attack-box` playbook installed my tools from apt and Flatpak and enabled RDP. RDP failed at first, which turned into the most useful fix of the chapter (in the table below). Once it was fixed, I could open a full Kali desktop from the jumpbox with FreeRDP.

The important part: I didn't just fix RDP by hand. I added the fix to the shared `rdp` Ansible role, so every future Linux box that gets RDP will work from the first deploy.

## Locking down the lab and adding a SIEM

The last two chapters of the build gave the lab a firewall layer on the Proxmox host and a Splunk SIEM that collects logs from lab machines.

**Lab firewall.** Turning on the Proxmox firewall can lock you out of the web UI, so I added the allow rules first: ports 8006 and 22 from my home network (`192.168.1.0/24`) and from Tailscale (`100.64.0.0/10`). Then I created aliases for the SIEM, jumpbox and Docker host, and built a reusable security group called `Isolation`:

| Direction | Action | What it matches |
| --- | --- | --- |
| in | ACCEPT | SSH and RDP from the jumpbox to `10.1.99.0/24` |
| out | ACCEPT | TCP to the SIEM on 8220, 9200 and 9997 (log shipping) |
| in | DROP | everything else to `10.1.99.0/24` |
| out | DROP | everything else from `10.1.99.0/24` |

Proxmox applies the first rule that matches, so the DROP rules have to sit last. My first draft had them on top, which would have blocked everything; I caught it before turning the firewall on. I enabled the firewall at home, then tested the web UI and SSH from my home network, from the jumpbox and over Tailscale from a phone on cellular. The group isn't applied to any VM yet; later labs use it to lock down Isolation Lab machines.

**Splunk SIEM.** The lab's SIEM is Splunk, one of the most widely used platforms in real SOCs. Its search language, SPL, makes it fast to slice logs by host, source and time, and its Universal Forwarder can ship logs from both Windows and Linux machines. Terraform cloned the Ubuntu template into a 4 vCPU, 8 GB VM with a static `192.168.99.2` on Infrastructure and a DHCP address on the Isolation Lab. The `splunk-server` playbook installed Splunk behind Caddy, which requests a certificate from my lab CA so the UI loads at `https://siem.sec.lab`. Getting that certificate to work was the hardest fix of the build (in the table below).

In Splunk I created a `winevent` index for Windows logs and a `syslog` index for Linux. Then the `splunk-uf` playbook installed the Universal Forwarder on Kali, and Kali's syslog and audit events showed up under `index="syslog"`. The lab now has a working SIEM that any new machine can feed with one playbook run.

## What broke, and how I fixed it

Almost every chapter broke at least once. Most problems came down to three things: names that didn't match, a network service listening in the wrong place, or an upstream project that had changed since the book was written. These eight taught me the most.

| Stage | Problem | Cause | Fix | What it taught me |
| --- | --- | --- | --- | --- |
| Ubuntu template | Packer got a 401 from the Proxmox API | The stored token secret was 12 characters instead of the full 36 | Recreated the `jumpbox@pve!api` token and fixed the KeePassXC entry | When auth fails, check the secret itself before the permissions |
| Kali template | Installer stopped at the hostname prompt | The preseed answers were ignored at the default question priority | Added `priority=critical` to the `boot_command` | Unattended installs need every question answered or skipped |
| Windows 11 template | Build timed out waiting for SSH | Dnsmasq only served DHCP on Infrastructure, so the VM got no IP on the Isolation Lab | Added the IsolationLab interface to Dnsmasq | A "timeout" is often a network problem one layer down |
| Terraform | Provisioner couldn't connect over SSH | A stale `SSH_AUTH_SOCK` pointed to an SSH agent that didn't exist | Ran `unset SSH_AUTH_SOCK` and applied again | Environment variables can quietly change how tools behave |
| Terraform | `workstation.sec.lab` didn't resolve | Windows applies a rename only after a reboot, so DHCP registered the old name | Rebooted the VM and renewed its lease | DNS is only as current as the last DHCP registration |
| Ansible | Sysmon config download returned 404 | sysmon-modular moved its configs to release assets | Pointed the playbook at the latest release download | Guides age; upstream projects change under you |
| Kali attack box | RDP logged in, then immediately disconnected | The `xrdp` user couldn't read its TLS key, so XRDP fell back to old RDP security that FreeRDP rejected | Added `xrdp` to the `ssl-cert` group, then added that fix to the Ansible `rdp` role | The real error is often in a different log than the one you check first |
| Splunk SIEM | `https://siem.sec.lab` failed with `SSL_ERROR_INTERNAL_ERROR_ALERT`, and Caddy logged "certificate signed by unknown authority" | The jumpbox's Caddy ACME server was still signing with a root and intermediate it had auto-generated on first start, not with `ca.sec.lab` | Traced the chain with `openssl s_client`, moved Caddy's stored CA files and cached certificates aside, and restarted it so it rebuilt the chain from `ca.sec.lab` | A correct config file doesn't prove the running service uses it; check what it actually serves |

## What I learned and what's next

The biggest lesson: most failures are a mismatch between two things that are supposed to agree. A filename and the config that references it, a hash and the file it describes, a hostname and its DNS record, or the book and the current version of a tool.

- **Check the obvious first.** A truncated token and a VM with no IP address were both visible at a glance once I knew to look.
- **Infrastructure as code pays off on rebuilds.** Once a template works, rebuilding it after the Windows eval license expires is one command.
- **Secrets need a home from day one.** KeePassXC plus wrapper scripts kept passwords out of configs. The one leak is Terraform's state file, which is worth knowing about before you use it at work.
- **Write problems down as they happen.** The table above would have been impossible to reconstruct from memory.
- **Fix it in code, not by hand.** A manual fix disappears on the next rebuild. A fix in an Ansible role applies to every machine from then on.

Next come the deployments in Part 3 of the Almanac, starting with a web server and WordPress, then a malware analysis lab, OWASP Juice Shop and Velociraptor. Each one will ship its logs to Splunk. After that, I'll build an Active Directory domain on the DC template and attack it from Kali in the Isolation Lab.
