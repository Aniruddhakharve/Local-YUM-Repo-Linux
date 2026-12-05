# Local YUM/DNF Repository Server on CentOS Stream 10 — Reproducible Lab Guide

## What is a YUM / DNF Repository Server?

A **YUM/DNF repository server** is an internal server (usually running Apache `httpd` or Nginx over HTTP/HTTPS) that stores Linux `.rpm` software packages and a searchable index (`repodata/`) so other RHEL, CentOS Stream, or Fedora machines on your network can install and update software from it.

---

## Why Use a Local YUM Server & What Problem Does It Solve?

In enterprise data centers, labs, and air-gapped networks, letting every Linux server download packages directly from public internet mirrors creates real problems:

* **Air-gapped / offline servers cannot install software:** Production servers in isolated VLANs have no internet access, so `dnf install` fails unless an internal repository exists.
* **Slow, repeated internet downloads:** Downloading gigabytes of identical RPMs across 50 or 100 servers wastes external bandwidth and slows down patching.
* **No place to host internal or custom RPMs:** Teams need a central, version-indexed location to distribute custom-built or third-party `.rpm` packages internally.

A local YUM/DNF server solves all three problems by **hosting official OS packages (`BaseOS` and `AppStream`) plus custom RPMs on your LAN**, giving every client fast local installs (`15–45 MB/s`) with full GPG signature verification.

---

## Lab Setup Used in This Guide

| Component | Value Used in This Lab |
| :--- | :--- |
| **Repository Server Hostname** | `Alpha` |
| **Repository Server OS** | CentOS Stream 10 (`Kernel 6.12.0-289.el10.x86_64`) |
| **Repository Server IP** | `192.168.93.131/24` (interface `ens33`) |
| **Client VM Hostname & IP** | `Client` (`192.168.93.130/24`) |
| **Web Server & Repo Tool** | `httpd-2.4.63-18.el10.x86_64` & `createrepo_c-1.1.2-4.el10.x86_64` |
| **HTTP Repository URLs** | `http://192.168.93.131/centos10-repo/` & `http://192.168.93.131/custom-repo/` |

> **Note for reproducing on RHEL, CentOS Stream, or Fedora:** Replace `192.168.93.131` and `192.168.93.130` with your own VM IP addresses, and adjust the GPG key path in `/etc/yum.repos.d/*.repo` if using RHEL (`RPM-GPG-KEY-redhat-release`) or Fedora.

---

## Step-by-Step Instructions

### Step 1: Check System Info, IP Address, Disk Space, & Attached ISO

**Why we do this:** Confirm the server's LAN IP address, ensure at least `12 GB` of free disk space is available for RPM storage, and verify that the installation ISO (`/dev/sr0`) is attached to the VM.

```bash
hostnamectl
ip -br a
df -h /
lsblk
```

**What to look for:**
* `ip -br a` shows `192.168.93.131/24` on `ens33`.
* `df -h /` shows `12G` available.
* `lsblk` shows `sr0` (`7.6G` CentOS Stream 10 ISO).

![System Pre-Flight and Storage Check](../screenshots/01-system-preflight-storage.png)

---

### Step 2: Install Apache (`httpd`) & `createrepo_c`

**Why we do this:** `httpd` serves the RPM files and metadata over HTTP (`80/tcp`), while `createrepo_c` builds and updates the `repodata/` index that `dnf` reads.

```bash
dnf install -y httpd createrepo_c
rpm -q httpd createrepo_c
systemctl enable --now httpd
systemctl status httpd --no-pager
```

**What to look for:**
* Both `httpd` and `createrepo_c` are installed.
* `httpd.service` is `active (running)` and listening on port `80`.

![Install httpd and createrepo_c](../screenshots/02-install-httpd-createrepo.png)

---

### Step 3: Mount the ISO Cleanly & Copy `BaseOS` and `AppStream` Packages

**Why we do this:** Desktop auto-mounts under `/run/media/...` disappear on reboot or logout. Mounting `/dev/sr0` read-only at `/mnt/iso` and copying `BaseOS` and `AppStream` into `/var/www/html/centos10-repo/` makes the repository permanent on disk even if the ISO is later detached.

```bash
mkdir -p /mnt/iso /var/www/html/centos10-repo
umount /dev/sr0 2>/dev/null || true
mount -o ro /dev/sr0 /mnt/iso
ls -la /mnt/iso/
cp -rv /mnt/iso/AppStream /mnt/iso/BaseOS /var/www/html/centos10-repo/ | tail -n 10
du -sh /var/www/html/centos10-repo/*
```

**What to look for:**
* `AppStream` (`5.5G`) and `BaseOS` (`1.3G`) are copied into `/var/www/html/centos10-repo/`.

![Mount ISO and Copy Packages](../screenshots/03-mount-iso-copy-packages.png)

---

### Step 4: Update Repository Metadata, Set Permissions & SELinux, & Open `firewalld`

**Why we do this:**
* `createrepo_c --update` refreshes the `repodata/` metadata for `BaseOS` (947 packages) and `AppStream` (4,476 packages).
* Setting `root:root` ownership with `755` directories and `644` files plus `restorecon -Rv` (`httpd_sys_content_t`) lets Apache serve files cleanly with SELinux in `Enforcing` mode.
* Opening `http` in `firewalld` allows client VMs on the LAN to reach port `80`.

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

**What to look for:**
* `ls -ldZ` displays `httpd_sys_content_t`.
* `firewall-cmd --list-services` includes `http`.

![createrepo_c, SELinux, and firewalld](../screenshots/04-createrepo-selinux-firewall.png)

---

### Step 5: Verify HTTP Access & Test Local `dnf repolist` on `Alpha`

**Why we do this:** Confirm Apache returns `HTTP/1.1 200 OK` for both `repomd.xml` files and verify that `dnf` reads `/etc/yum.repos.d/local-centos10.repo` without relying on internet mirrors.

```bash
curl -I [http://192.168.93.131/centos10-repo/BaseOS/repodata/repomd.xml](http://192.168.93.131/centos10-repo/BaseOS/repodata/repomd.xml)
curl -I [http://192.168.93.131/centos10-repo/AppStream/repodata/repomd.xml](http://192.168.93.131/centos10-repo/AppStream/repodata/repomd.xml)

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
EOF

dnf clean all
dnf repolist
```

**What to look for:**
* Both `curl -I` commands return `HTTP/1.1 200 OK`.
* `dnf repolist` lists `local-appstream` and `local-baseos`.

![Verify HTTP and Local Repolist](../screenshots/05-verify-http-local-repolist.png)

---

### Step 6: Configure a Client VM (`192.168.93.130`) & Install Packages Over LAN

**Why we do this:** Prove that a second machine (`Client`, `192.168.93.130`) with all online repositories moved to `/root/repo-backup/` can install RPM packages (`zsh`) directly from `Alpha` over HTTP.

On **`Client` (`192.168.93.130`)**:

```bash
hostnamectl set-hostname Client
ip -br a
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
EOF

dnf clean all
dnf repolist
dnf install -y zsh
rpm -q zsh
```

![Client DNF Install from Alpha](../screenshots/06a-client-dnf-install.png)

On **`Alpha` (`192.168.93.131`)**, verify the HTTP download in Apache's access log:

```bash
tail -n 5 /var/log/httpd/access_log
```

**What to look for:**
* `192.168.93.130` appears in `/var/log/httpd/access_log` downloading `repomd.xml`, `primary.xml.zst`, and `zsh-5.9-15.el10.x86_64.rpm` with HTTP `200`.

![Server httpd Access Log](../screenshots/06b-server-httpd-access-log.png)

---

### Step 7: Create a Standalone Custom RPM Repository From Scratch

**Why we do this:** When hosting internal or third-party `.rpm` files that do not come with pre-built ISO metadata, `createrepo_c` generates a brand-new `repodata/` directory from scratch.

On **`Alpha` (`192.168.93.131`)**:

```bash
mkdir -p /var/www/html/custom-repo
cp /var/www/html/centos10-repo/BaseOS/Packages/tmux-*.rpm /var/www/html/custom-repo/
createrepo_c /var/www/html/custom-repo/
ls -la /var/www/html/custom-repo/repodata
chown -R root:root /var/www/html/custom-repo
chmod -R 755 /var/www/html/custom-repo
restorecon -Rv /var/www/html/custom-repo
```

![Custom Repo createrepo_c Generation](../screenshots/07a-custom-repo-createrepo.png)

On **`Client` (`192.168.93.130`)**, append `[local-custom]` to `/etc/yum.repos.d/local-centos10.repo` and install `tmux`:

```bash
cat << 'EOF' >> /etc/yum.repos.d/local-centos10.repo

[local-custom]
name=CentOS Stream 10 - Local Custom RPMs
baseurl=[http://192.168.93.131/custom-repo](http://192.168.93.131/custom-repo)
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-centosofficial
EOF

dnf clean all
dnf repolist
dnf install -y tmux
rpm -q tmux
```

![Client Custom Repo Install](../screenshots/07b-client-custom-repo-install.png)

---

## Common Issues & Quick Fixes

| Problem | Why It Happens | Fix |
| :--- | :--- | :--- |
| **Client gets `Failed to download metadata` / connection timeout** | Port `80/tcp` (`http`) is blocked by `firewalld` or `httpd` is stopped. | Run `systemctl enable --now httpd` and `firewall-cmd --add-service=http --permanent && firewall-cmd --reload` on `Alpha`. |
| **Apache returns `403 Forbidden` when fetching `repomd.xml`** | Wrong file permissions or SELinux context (`iso9660_t` instead of `httpd_sys_content_t`). | Run `chmod -R 755 /var/www/html/centos10-repo && restorecon -Rv /var/www/html/centos10-repo`. |
| **Added a new `.rpm` to `/var/www/html/custom-repo` but `dnf` doesn't see it** | `repodata/` index was not regenerated after adding the `.rpm`. | Run `createrepo_c --update /var/www/html/custom-repo` on `Alpha` and `dnf clean all` on `Client`. |
| **`GPG check FAILED` during `dnf install`** | Unsigned custom RPM or mismatched `gpgkey` path in `.repo` file. | Import the signing key with `rpm --import` or set `gpgcheck=0` only for trusted internal unsigned builds. |