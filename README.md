<div align="center">

# Local-YUM-Repo-Linux

### Internal HTTP YUM / DNF Package Repository Server on CentOS Stream 10

A reproducible Linux system administration lab building an internal **YUM/DNF RPM repository server** on **CentOS Stream 10** using **Apache (`httpd-2.4.63`)** and **`createrepo_c` (`1.1.2`)**, serving full `BaseOS` & `AppStream` repositories plus custom standalone RPMs with SELinux enforcement, `firewalld` rules, and two-VM LAN client verification.

[![Status](https://img.shields.io/badge/Status-Verified%20Lab-brightgreen?style=for-the-badge)](docs/yum-repo-lab-guide.md)
[![Version](https://img.shields.io/badge/Version-v1.0.0-informational?style=for-the-badge)](docs/yum-repo-lab-guide.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Demo](https://img.shields.io/badge/Demo-Screenshots-blue?style=for-the-badge)](#screenshots--demonstration)

![OS](https://img.shields.io/badge/OS-CentOS%20Stream%2010-262577?style=for-the-badge&logo=centos&logoColor=white)
![Apache](https://img.shields.io/badge/Apache%20httpd-v2.4.63-D22128?style=for-the-badge&logo=apache&logoColor=white)

**Mount. Index. Secure. Distribute.**

<br />

<img src="screenshots/06a-client-dnf-install.png" alt="Client VM installing zsh over LAN at 45 MB/s from local BaseOS HTTP repository" width="85%" />

<br />

[Overview](#overview) • [Tech Stack](#tech-stack) • [Architecture](#architecture) • [Implementation](#implementation) • [Screenshots](#screenshots--demonstration) • [Troubleshooting](#troubleshooting) • [Roadmap](#roadmap)

</div>

---

## Overview

In enterprise data centers, air-gapped VLANs, and multi-VM lab environments, relying on public internet mirrors for every `dnf install` wastes external bandwidth, slows down patching, and leaves offline servers unable to install packages or internal RPMs. This project deploys and verifies an internal **HTTP YUM/DNF Repository Server** on **CentOS Stream 10** (`Alpha`, `192.168.93.131/24`, Kernel `6.12.0-289.el10.x86_64`) and validates zero-internet package installation from a second CentOS Stream 10 VM (`Client`, `192.168.93.130/24`).

### What I Built

* **Persistent Offline `BaseOS` & `AppStream` Mirror (`6.8 GB`):** Mounted the CentOS Stream 10 installation ISO (`/dev/sr0`) read-only at `/mnt/iso` and copied `BaseOS` (`1.3 GB`, 947 packages) and `AppStream` (`5.5 GB`, 4,476 packages) into `/var/www/html/centos10-repo/` so repositories remain permanently available without mounted optical media.
* **Metadata Indexing (`createrepo_c`):** Updated `BaseOS` and `AppStream` metadata while preserving `comps` group XML files, and built a standalone custom repository (`/var/www/html/custom-repo/`) from scratch to index internal/third-party `.rpm` packages (`repomd.xml` + `.zst` primary/filelists/other metadata).
* **SELinux Enforcing, Least-Privilege Permissions, & `firewalld`:** Applied `root:root` ownership with `755` directories and `644` files across `/var/www/html/`, restored `httpd_sys_content_t` SELinux labels via `restorecon -Rv` (replacing `iso9660_t`), and persistently enabled the `http` service (`80/tcp`) in `firewalld`.
* **Two-VM End-to-End Verification (`45 MB/s` LAN Throughput):** Moved default online `.repo` files to `/root/repo-backup/` on both `Alpha` and `Client`, verified `HTTP/1.1 200 OK` on `repomd.xml`, installed `zsh` (`local-baseos`) and `tmux` (`local-custom`) with `gpgcheck=1`, and audited downloads in `/var/log/httpd/access_log`.

---

## Tech Stack

<div align="center">

<a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=linux,redhat,bash,git,github" alt="Linux, Red Hat, Bash, Git, GitHub" height="48" /></a>
<img src="assets/icons/yum-dnf-icon.svg" alt="YUM and DNF RPM Repository" height="48" />

</div>

| Component / Tool | Version / Package | Architectural Role |
| :--- | :--- | :--- |
| **CentOS Stream 10** | Kernel `6.12.0-289.el10.x86_64` | RHEL-family Linux repository server (`Alpha`, `192.168.93.131`) and LAN client (`Client`, `192.168.93.130`) |
| **Apache HTTP Server** | `httpd-2.4.63-18.el10.x86_64` | Serves `/var/www/html/centos10-repo` and `/custom-repo` over TCP port `80` and logs client requests |
| **createrepo_c** | `createrepo_c-1.1.2-4.el10.x86_64` | Generates and updates XML/Zstandard `repodata/` (`repomd.xml`, `primary`, `filelists`, `other`) |
| **DNF / libdnf & RPM** | `dnf` + `RPM-GPG-KEY-centosofficial` | Client package manager resolving local HTTP repositories with cryptographic GPG signature verification |
| **firewalld** | `http` service profile (`80/tcp`) | Host firewall persistently allowing LAN clients on `192.168.93.0/24` to reach Apache |
| **SELinux & File Modes** | `httpd_sys_content_t` + `755`/`644` | Confines Apache read-only access to repository directories while keeping SELinux `Enforcing` |
| **systemd & Diagnostics** | `systemctl`, `curl`, `lsblk`, `du` | Manages `httpd.service` lifecycle, storage verification, HTTP header checks, and `access_log` auditing |

---

## Architecture

### 1. Local YUM / DNF HTTP Repository Architecture

The CentOS Stream 10 ISO (`/dev/sr0`) is mounted read-only at `/mnt/iso` and copied into Apache's web root (`/var/www/html/centos10-repo/`), alongside a standalone `/var/www/html/custom-repo/` directory. `createrepo_c` indexes all `repodata/`, `restorecon` enforces `httpd_sys_content_t`, and Apache `2.4.63` serves packages over `80/tcp` to LAN clients.

<div align="center">
  <img src="assets/diagrams/yum-repo-architecture.svg" alt="Local YUM/DNF HTTP Repository Architecture on CentOS Stream 10" width="100%" />
</div>

<details>
<summary>View Mermaid Source Diagram</summary>

```mermaid
flowchart LR
    ISO[Installation ISO<br/>/dev/sr0 -> /mnt/iso] --> REPO[Repository Storage<br/>BaseOS • AppStream • custom-repo<br/>createrepo_c • httpd_sys_content_t]
    REPO --> HTTPD[Apache httpd 2.4.63<br/>TCP :80 • firewalld http]
    HTTPD --> CLIENT[LAN Client VM<br/>192.168.93.130 • dnf install]
```

</details>

### 2. DNF Client Transaction Lifecycle (Zero Internet Dependency)

With online `.repo` files isolated in `/root/repo-backup/`, `Client` (`192.168.93.130`) queries `Alpha` (`192.168.93.131`) for `repomd.xml` and `primary.xml.zst`, downloads `.rpm` packages at `45 MB/s` over the LAN, verifies signatures against `RPM-GPG-KEY-centosofficial`, and leaves an auditable trail in `/var/log/httpd/access_log`.

<div align="center">
  <img src="assets/diagrams/yum-client-dnf-flow.svg" alt="Client DNF Metadata Resolution, GPG Verification, and Package Download Flow" width="100%" />
</div>

<details>
<summary>View Mermaid Source Diagram</summary>

```mermaid
flowchart LR
    S1[1. Client: dnf repolist] --> M1[GET repodata/repomd.xml] --> O1[HTTP 200 OK Indexed]
    S2[2. Client: dnf install -y zsh] --> M2[GET zsh-5.9-15.el10.x86_64.rpm<br/>45 MB/s LAN] --> O2[GPG Check & RPM Install]
    S3[3. Server Audit Trail] --> M3[Client IP: 192.168.93.130] --> O3[/var/log/httpd/access_log<br/>HTTP 200]
```

</details>

### 3. Standalone Custom RPM Repository Workflow (`createrepo_c` From Scratch)

When distributing internal or third-party `.rpm` packages that lack pre-built ISO metadata, placing the `.rpm` files into `/var/www/html/custom-repo` and running `createrepo_c` builds a brand-new `repodata/` index from scratch for immediate client consumption.

<div align="center">
  <img src="assets/diagrams/yum-custom-createrepo-flow.svg" alt="Standalone Custom RPM Repository Workflow with createrepo_c" width="100%" />
</div>

<details>
<summary>View Mermaid Source Diagram</summary>

```mermaid
flowchart LR
    S1["1. Client: dnf repolist"] --> M1["GET repodata/repomd.xml"] --> O1["HTTP 200 OK Indexed"]
    S2["2. Client: dnf install -y zsh"] --> M2["GET zsh-5.9-15.el10.x86_64.rpm<br/>45 MB/s LAN"] --> O2["GPG Check & RPM Install"]
    S3["3. Server Audit Trail"] --> M3["Client IP: 192.168.93.130"] --> O3["/var/log/httpd/access_log<br/>HTTP 200"]
```

</details>

---

## Repository Structure

```text
Local-YUM-Repo-Linux/
├── README.md                                        # Portfolio overview, architecture, walkthrough & evidence
├── LICENSE                                          # Repository license (MIT)
├── .gitignore                                       # Ignore OS and editor metadata
├── assets/
│   ├── diagrams/
│   │   ├── yum-repo-architecture.svg                # Animated HTTP YUM/DNF repository architecture diagram
│   │   ├── yum-client-dnf-flow.svg                  # Animated client DNF transaction lifecycle diagram
│   │   └── yum-custom-createrepo-flow.svg           # Animated standalone createrepo_c workflow diagram
│   └── icons/
│       └── yum-dnf-icon.svg                         # Custom YUM/DNF RPM package icon for Tech Stack
├── docs/
│   └── yum-repo-lab-guide.md                        # Complete 7-step reproducible lab runbook
└── screenshots/
    ├── 01-system-preflight-storage.png              # Hostname, IP, 12G disk space, and sr0 ISO check
    ├── 02-install-httpd-createrepo.png              # httpd & createrepo_c install + systemd status
    ├── 03-mount-iso-copy-packages.png               # /mnt/iso mount & BaseOS/AppStream copy (6.8G)
    ├── 04-createrepo-selinux-firewall.png           # createrepo_c metadata, SELinux context, & firewalld
    ├── 05-verify-http-local-repolist.png            # curl 200 OK & local dnf repolist on Alpha
    ├── 06a-client-dnf-install.png                   # Client VM installing zsh from Alpha at 45 MB/s
    ├── 06b-server-httpd-access-log.png              # Alpha httpd access_log showing Client RPM fetch
    ├── 07a-custom-repo-createrepo.png               # Standalone /custom-repo repodata generation
    └── 07b-client-custom-repo-install.png           # Client VM installing tmux from local-custom
```

---

## Implementation

For the full command-by-command procedure, explanations, and screenshots, see [`docs/yum-repo-lab-guide.md`](docs/yum-repo-lab-guide.md).

<details>
<summary><b>Environment Variables & Configuration Parameters</b></summary>

> **Operational Reminder:** Never commit internal server credentials or private SSL keys to Git. Adjust IP addresses if your lab subnet differs from `192.168.93.0/24`.

| Parameter | Lab Value | Purpose |
| :--- | :--- | :--- |
| `REPO_SERVER` | `Alpha` (`192.168.93.131/24`) | CentOS Stream 10 repository server (`ens33`) |
| `CLIENT_VM` | `Client` (`192.168.93.130/24`) | Second CentOS Stream 10 VM testing local `dnf` installs |
| `ISO_DEVICE` | `/dev/sr0` -> `/mnt/iso` | Read-only mount of the `7.6 GB` CentOS Stream 10 DVD ISO |
| `MAIN_REPO_DIR` | `/var/www/html/centos10-repo` | Web root hosting `BaseOS` (`1.3G`) and `AppStream` (`5.5G`) |
| `CUSTOM_REPO_DIR` | `/var/www/html/custom-repo` | Standalone directory for custom RPMs indexed from scratch |
| `REPO_CONFIG_FILE` | `/etc/yum.repos.d/local-centos10.repo` | Client/server DNF repository definitions (`local-baseos`, `local-appstream`, `local-custom`) |
| `GPG_KEY_PATH` | `file:///etc/pki/rpm-gpg/RPM-GPG-KEY-centosofficial` | Official CentOS GPG public key used when `gpgcheck=1` |
| `HTTP_PORT` | `80/tcp` (`firewalld` `http` service) | Apache HTTP port serving `repodata/` and `.rpm` packages |

</details>

### 1. Install `httpd` & `createrepo_c` and Start the Web Server

```bash
dnf install -y httpd createrepo_c
rpm -q httpd createrepo_c
systemctl enable --now httpd
systemctl status httpd --no-pager
```

### 2. Mount the Installation ISO & Copy `BaseOS` + `AppStream`

```bash
mkdir -p /mnt/iso /var/www/html/centos10-repo
umount /dev/sr0 2>/dev/null || true
mount -o ro /dev/sr0 /mnt/iso
cp -rv /mnt/iso/AppStream /mnt/iso/BaseOS /var/www/html/centos10-repo/ | tail -n 10
du -sh /var/www/html/centos10-repo/*
```

### 3. Update Metadata, Harden Permissions & SELinux, & Open `firewalld`

```bash
createrepo_c --update /var/www/html/centos10-repo/BaseOS
createrepo_c --update /var/www/html/centos10-repo/AppStream
chown -R root:root /var/www/html/centos10-repo
find /var/www/html/centos10-repo -type d -exec chmod 755 {} +
find /var/www/html/centos10-repo -type f -exec chmod 644 {} +
restorecon -Rv /var/www/html/centos10-repo | head -n 10
ls -ldZ /var/www/html/centos10-repo /var/www/html/centos10-repo/BaseOS
firewall-cmd --add-service=http --permanent
firewall-cmd --reload
firewall-cmd --list-services
```

### 4. Configure `/etc/yum.repos.d/local-centos10.repo` on Clients & Verify

```bash
mkdir -p /root/repo-backup
mv /etc/yum.repos.d/*.repo /root/repo-backup/

cat << 'EOF' > /etc/yum.repos.d/local-centos10.repo
[local-baseos]
name=CentOS Stream 10 - Local BaseOS
baseurl=[http://192.168.93.131/centos10-repo/BaseOS](http://192.168.93.131/centos10-repo/BaseOS)
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-centosofficial

[local-appstream]
name=CentOS Stream 10 - Local AppStream
baseurl=[http://192.168.93.131/centos10-repo/AppStream](http://192.168.93.131/centos10-repo/AppStream)
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-centosofficial

[local-custom]
name=CentOS Stream 10 - Local Custom RPMs
baseurl=[http://192.168.93.131/custom-repo](http://192.168.93.131/custom-repo)
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-centosofficial
EOF

dnf clean all
dnf repolist
dnf install -y zsh tmux
```

**Observed Output (`Alpha` & `Client`):**

```text
# Alpha (192.168.93.131)
drwxr-xr-x. 4 root root unconfined_u:object_r:httpd_sys_content_t:s0 37 Dec  5 19:55 /var/www/html/centos10-repo
192.168.93.130 - - [05/Dec/2026:20:32:32 +0530] "GET /centos10-repo/BaseOS/Packages/zsh-5.9-15.el10.x86_64.rpm HTTP/1.1" 200 3519047 "-" "libdnf (CentOS Stream 10; generic; Linux.x86_64)"

# Client (192.168.93.130)
Installed:
  zsh-5.9-15.el10.x86_64
tmux-3.3a-14.20230918gitb202a2f.el10.x86_64
```

---

## Skills Demonstrated

* **Linux Package & Repository Engineering:** Building internal RHEL-family `BaseOS`, `AppStream`, and custom standalone RPM repositories using `createrepo_c`, `dnf`, and `/etc/yum.repos.d/*.repo` definitions with `gpgcheck=1`.
* **Web Server & Storage Administration:** Mounting ISO block devices (`/dev/sr0` -> `/mnt/iso`), managing `httpd.service` via `systemd`, and validating HTTP headers (`curl -I`) and access logs (`/var/log/httpd/access_log`).
* **SELinux & Host Firewall Hardening:** Resolving cross-filesystem `iso9660_t` label mismatches with `restorecon -Rv` (`httpd_sys_content_t`), enforcing `755`/`644` permissions, and managing persistent `firewalld` rules while keeping SELinux `Enforcing`.
* **Multi-Host Client Verification:** Isolating online repositories and validating end-to-end LAN RPM resolution and installation speed across two CentOS Stream 10 virtual machines.

---

## Screenshots & Demonstration

| Stage | Verification Proof |
| :--- | :--- |
| **1. System Pre-Flight & ISO Storage Check** | ![System Pre-Flight and Storage](screenshots/01-system-preflight-storage.png) |
| **2. Install `httpd` & `createrepo_c`** | ![Install httpd and createrepo_c](screenshots/02-install-httpd-createrepo.png) |
| **3. Mount `/mnt/iso` & Copy `6.8 GB` RPMs** | ![Mount ISO and Copy Packages](screenshots/03-mount-iso-copy-packages.png) |
| **4. `createrepo_c`, SELinux, & `firewalld`** | ![createrepo_c, SELinux, and firewalld](screenshots/04-createrepo-selinux-firewall.png) |
| **5. HTTP `200 OK` & Local `dnf repolist`** | ![Verify HTTP and Local Repolist](screenshots/05-verify-http-local-repolist.png) |
| **6a. Client VM Installing `zsh` Over LAN** | ![Client DNF Install](screenshots/06a-client-dnf-install.png) |
| **6b. `Alpha` Apache `access_log` Proof** | ![Server httpd Access Log](screenshots/06b-server-httpd-access-log.png) |
| **7a. Standalone Custom Repo Indexing** | ![Custom Repo createrepo_c](screenshots/07a-custom-repo-createrepo.png) |
| **7b. Client Installing `tmux` From `local-custom`** | ![Client Custom Repo Install](screenshots/07b-client-custom-repo-install.png) |

---

## Troubleshooting

Full troubleshooting notes are documented in [`docs/yum-repo-lab-guide.md#common-issues--quick-fixes`](docs/yum-repo-lab-guide.md#common-issues--quick-fixes).

| Symptom | Root Cause | Verified Resolution |
| :--- | :--- | :--- |
| `Failed to download metadata` / connection timeout on client | Port `80/tcp` (`http`) is blocked by `firewalld` or `httpd` is stopped | Run `systemctl enable --now httpd` and `firewall-cmd --add-service=http --permanent && firewall-cmd --reload` on `Alpha` |
| Apache returns `403 Forbidden` on `repomd.xml` | Files copied from `/mnt/iso` retained `iso9660_t` SELinux labels or restrictive permissions | Run `chmod -R 755 /var/www/html/centos10-repo && restorecon -Rv /var/www/html/centos10-repo` |
| Newly added `.rpm` in `/custom-repo` is invisible to `dnf` | `repodata/` metadata was not regenerated after adding the `.rpm` | Run `createrepo_c --update /var/www/html/custom-repo` on `Alpha` and `dnf clean all` on `Client` |
| `GPG check FAILED` during `dnf install` | Custom RPM is unsigned or `.repo` points to the wrong GPG key path | Import the vendor key with `rpm --import` or set `gpgcheck=0` only for trusted internal builds |

---

## Security & Operational Considerations

* **Cryptographic Package Integrity (`gpgcheck=1`):** Every repository definition enforces `gpgcheck=1` against `file:///etc/pki/rpm-gpg/RPM-GPG-KEY-centosofficial` so clients verify RPM signatures before installation.
* **SELinux Enforcing (`httpd_sys_content_t`):** Copying files from an ISO mount (`/mnt/iso`) preserves `iso9660_t` labels that Apache cannot serve; running `restorecon -Rv` assigns `httpd_sys_content_t` without weakening SELinux.
* **Read-Only Web Root Ownership:** Setting `root:root` ownership with `755` directories and `644` files prevents the `apache` worker user from modifying hosted RPMs or `repodata/`.
* **Lab Cost & Resource Cleanup:** This lab runs locally on VMware Workstation with zero cloud cost. To restore online repositories on `Alpha` or `Client`: `rm -f /etc/yum.repos.d/local-centos10.repo && mv /root/repo-backup/*.repo /etc/yum.repos.d/ && dnf clean all`.

---

## Key Learnings

* **Copying from `/mnt/iso` eliminates media dependency:** Serving directly from `/run/media/...` breaks after reboots; copying `BaseOS` and `AppStream` to `/var/www/html/centos10-repo/` makes the repository persistent across reboots.
* **SELinux context restoration is mandatory after ISO copies:** Even when Unix permissions are `755`/`644`, Apache returns `403 Forbidden` until `restorecon -Rv` updates labels from `iso9660_t` to `httpd_sys_content_t`.
* **`createrepo_c` powers both full mirrors and custom RPMs:** Running `createrepo_c` on an empty folder of `.rpm` files generates a complete `repomd.xml` + `.zst` index in seconds, making internal software distribution effortless.

---

## Roadmap

- [x] Install Apache `httpd` and `createrepo_c` on CentOS Stream 10 (`Alpha`)
- [x] Mount installation ISO at `/mnt/iso` and host persistent `BaseOS` & `AppStream` repositories (`6.8 GB`)
- [x] Enforce `755`/`644` permissions, `httpd_sys_content_t` SELinux labels, and persistent `firewalld` `http` rules
- [x] Validate zero-internet `dnf install` (`zsh`) from a second CentOS Stream 10 VM (`Client`) at `45 MB/s`
- [x] Build and verify a standalone custom RPM repository (`/var/www/html/custom-repo`) from scratch
- [ ] Automate upstream security errata syncing with `dnf reposync --download-metadata` and a `systemd` timer
- [ ] Restrict port `80/tcp` in `firewalld` exclusively to `192.168.93.0/24` using rich rules
- [ ] Enable HTTPS (`mod_ssl`) with an internal CA certificate for encrypted repository transport
