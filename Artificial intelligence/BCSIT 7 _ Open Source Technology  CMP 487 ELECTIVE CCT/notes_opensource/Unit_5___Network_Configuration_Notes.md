# Unit V: Network Configuration Basics (Quick Notes)

> Commands shown for RHEL/CentOS/Fedora style (`dnf`, `systemctl`). On Ubuntu/Debian use `apt` instead of `dnf`.

---

## 5.1 Adding / Removing Network Interfaces

An interface = a connection point to a network (e.g. `eth0`, `ens33`, `wlan0`, `lo`).

```bash
ip link show                  # list all interfaces
ip addr show                  # list interfaces + IPs
ip link set eth0 up           # enable (add/activate) interface
ip link set eth0 down         # disable interface
nmcli device status           # NetworkManager view
nmcli connection add type ethernet ifname eth1 con-name myeth   # add new connection
nmcli connection delete myeth # remove connection
```

Old style: `ifconfig eth0 up` / `ifdown eth0` / `ifup eth0`

---

## 5.2 IP Addressing Basics

| Term | Meaning |
|---|---|
| IPv4 | 32-bit, e.g. `192.168.1.10` |
| IPv6 | 128-bit, e.g. `2001:db8::10` |
| Subnet mask | Splits network & host part, e.g. `255.255.255.0` = `/24` |
| Gateway | Router that leads to other networks |
| DNS | Converts names to IPs |

**Private ranges:** `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`

**Classes:** A (1–126), B (128–191), C (192–223)

---

## 5.3 Static IPv4 & IPv6 Addressing

**Temporary (lost on reboot):**
```bash
ip addr add 192.168.1.50/24 dev eth0
ip route add default via 192.168.1.1
ip -6 addr add 2001:db8::50/64 dev eth0
```

**Permanent using nmcli:**
```bash
nmcli con mod eth0 ipv4.method manual \
  ipv4.addresses 192.168.1.50/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns 8.8.8.8
nmcli con mod eth0 ipv6.method manual ipv6.addresses 2001:db8::50/64
nmcli con up eth0
```

**Config file (RHEL):** `/etc/sysconfig/network-scripts/ifcfg-eth0`
```
BOOTPROTO=static
IPADDR=192.168.1.50
NETMASK=255.255.255.0
GATEWAY=192.168.1.1
DNS1=8.8.8.8
ONBOOT=yes
```

---

## 5.4 Configuring & Running Servers

### a. DHCP Server (gives IPs automatically)
```bash
dnf install dhcp-server
vi /etc/dhcp/dhcpd.conf
```
```
subnet 192.168.1.0 netmask 255.255.255.0 {
  range 192.168.1.100 192.168.1.200;
  option routers 192.168.1.1;
  option domain-name-servers 8.8.8.8;
  default-lease-time 600;
}
```
```bash
systemctl enable --now dhcpd
```

### b. DNS Server (BIND - name to IP)
```bash
dnf install bind bind-utils
vi /etc/named.conf          # main config
vi /var/named/example.zone  # zone file
```
Zone example: `www  IN  A  192.168.1.10`
```bash
named-checkconf             # check syntax
systemctl enable --now named
```

### c. Squid Proxy Server (caching / filtering web traffic)
```bash
dnf install squid
vi /etc/squid/squid.conf
```
```
acl mynet src 192.168.1.0/24
http_access allow mynet
http_port 3128
```
```bash
systemctl enable --now squid
```
Clients set proxy: `192.168.1.5:3128`

### d. Apache HTTP Server (web server)
```bash
dnf install httpd
echo "Hello World" > /var/www/html/index.html
systemctl enable --now httpd
firewall-cmd --add-service=http --permanent && firewall-cmd --reload
```
Config: `/etc/httpd/conf/httpd.conf` | Test: `curl http://localhost`

### e. Samba Server (file sharing with Windows)
```bash
dnf install samba
vi /etc/samba/smb.conf
```
```
[share]
  path = /srv/share
  writable = yes
  valid users = user1
```
```bash
smbpasswd -a user1          # add samba user
testparm                    # check config
systemctl enable --now smb nmb
```

---

## 5.5 Service Monitoring Commands

| Command | Purpose | Example |
|---|---|---|
| `uname` | System/kernel info | `uname -a` |
| `hostname` | Show/set hostname | `hostname`, `hostnamectl set-hostname srv1` |
| `dnsip` | Get IP of a domain (djbdns tool) | `dnsip google.com` |
| `nslookup` | Query DNS interactively | `nslookup google.com` |
| `dig` | Detailed DNS query | `dig google.com`, `dig MX gmail.com`, `dig +short google.com` |

---

## 5.6 Service Daemons (create / start / stop / restart)

A daemon = background service (e.g. `httpd`, `sshd`). Managed by **systemd**.

```bash
systemctl start httpd        # start
systemctl stop httpd         # stop
systemctl restart httpd      # stop + start
systemctl reload httpd       # reload config, no downtime
systemctl status httpd       # check state
systemctl enable httpd       # start at boot
systemctl disable httpd      # don't start at boot
systemctl list-units --type=service
```

**Create own service:** `/etc/systemd/system/myapp.service`
```
[Unit]
Description=My App

[Service]
ExecStart=/usr/bin/python3 /opt/app.py
Restart=always

[Install]
WantedBy=multi-user.target
```
```bash
systemctl daemon-reload
systemctl enable --now myapp
```

Old style: `service httpd start`, `chkconfig httpd on`

---

## 5.7 Scheduling Tasks

### Cron (repeated tasks)
```bash
crontab -e      # edit    |  crontab -l  # list  |  crontab -r  # remove
```
Format: `min hour day month weekday command`
```
30 2 * * *     /home/user/backup.sh     # daily 2:30 AM
0 */4 * * *    /home/user/check.sh      # every 4 hours
0 9 * * 1      echo "Monday"            # every Monday 9 AM
```

### a. at (run ONCE at a given time)
```bash
at 5pm tomorrow
at> /home/user/script.sh
at> Ctrl+D
atq            # list jobs
atrm 3         # remove job 3
```

### b. anacron (for systems not always ON, e.g. laptops)
Runs missed jobs after system boots. Config: `/etc/anacrontab`
```
# period(days)  delay(min)  job-id   command
1               5           daily    /home/user/backup.sh
7               10          weekly   /home/user/clean.sh
```

---

## 5.8 Remote File Transfer

### a. ssh (secure remote login)
```bash
ssh user@192.168.1.10
ssh -p 2222 user@host                 # custom port
ssh-keygen                            # make key pair
ssh-copy-id user@host                 # passwordless login
```

### b. scp (secure copy over ssh)
```bash
scp file.txt user@host:/home/user/          # upload
scp user@host:/home/user/file.txt .         # download
scp -r folder/ user@host:/tmp/              # copy directory
```

### c. ftp (File Transfer Protocol - not encrypted)
```bash
ftp 192.168.1.10
ftp> get file.txt      # download
ftp> put file.txt      # upload
ftp> ls / cd / bye
```
Server: `dnf install vsftpd` → `systemctl enable --now vsftpd`
*(Prefer `sftp`/`scp` for security.)*

---

## 5.9 Troubleshooting & Log Analysis

### Network troubleshooting steps (bottom-up)
```bash
ip addr                      # 1. Is IP set?
ping 127.0.0.1               # 2. TCP/IP stack OK?
ping 192.168.1.1             # 3. Gateway reachable?
ping 8.8.8.8                 # 4. Internet reachable?
ping google.com              # 5. DNS working?
traceroute google.com        # where does path break?
ss -tuln                     # open/listening ports
netstat -rn  /  ip route     # routing table
nmap localhost               # port scan
```

### Log files (`/var/log/`)
| File | Content |
|---|---|
| `messages` / `syslog` | General system logs |
| `secure` / `auth.log` | Login & SSH attempts |
| `httpd/error_log` | Apache errors |
| `dmesg` | Kernel/boot messages |
| `maillog` | Mail server |

```bash
tail -f /var/log/messages          # live view
grep "Failed" /var/log/secure      # find failed logins
journalctl -u httpd                # logs of one service
journalctl -xe                     # recent errors
journalctl --since "1 hour ago"
last                               # login history
```

---

### Quick Revision Table

| Task | Command |
|---|---|
| Show IP | `ip addr` |
| Set static IP | `nmcli con mod` / `ip addr add` |
| Start service | `systemctl start <svc>` |
| DNS lookup | `dig` / `nslookup` |
| One-time job | `at` |
| Repeating job | `crontab -e` |
| Remote login | `ssh user@host` |
| Copy file | `scp` |
| Check logs | `journalctl`, `/var/log/` |
