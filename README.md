Fail2Ban is a Python-based intrusion prevention framework that protects Linux servers from brute-force attacks by monitoring system logs for malicious patterns.

This is quick way to prevent brute-force attack in [3x-ui](https://github.com/MHSanaei/3x-ui) panel.

## 1. Install fail2ban
```bash
sudo apt update
sudo apt install fail2ban -y
```

## 2. Enable fail2ban
```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

## 3. Create a filter for 3x-ui login failures
```bash
sudo nano /etc/fail2ban/filter.d/3xui-admin.conf
```
In the file, paste the following config that make searching to filter.
```bash
[Definition]
failregex = ^.*WARNING - wrong username: ".*", password: ".*", IP: "<HOST>"$
ignoreregex =
```
In my version "v2.8.11", I found login fail logs with WARNING status in `/var/logs/x-ui/3xui.log` that I can filter to ban.

Example: 
```plaintext 
2026/03/18 12:19:05 WARNING - wrong username: "asf", password: "asf", IP: "**.***.*.**"
```

## 4. Create a jail
Now we have to create a jail to rate limit that f*cking attacker.

```bash
sudo nano /etc/fail2ban/jail.d/3xui-admin.local
```

Paste the following text in the file

```bash
[3xui-admin]
enabled  = true
filter   = 3xui-admin
logpath  = /var/log/x-ui/3xui.log
backend  = auto

# Ban after 5 failed logins within 10 minutes
maxretry = 5
findtime = 600
bantime  = 3600

# Pick the port your panel uses
port     = 2053
protocol = tcp

# Use iptables or nftables automatically
action   = %(action_)s
```

*Notice: if your version is differed from mine or if you want to filter other files, you have to replace this `/var/log/x-ui/3xui.log` with your one. `port = 2053` is the same way, you have to replace with your actual port if differ.*

## 5. Test the regex before restarting
```bash
sudo fail2ban-regex /var/log/x-ui/3xui.log /etc/fail2ban/filter.d/3xui-admin.conf
```
You should see matches for the wrong username lines if you have.
Example: 
```
Running tests
=============

Use   failregex filter file : 3xui-admin, basedir: /etc/fail2ban
Use         log file : /var/log/x-ui/3xui.log
Use         encoding : UTF-8


Results
=======

Failregex: 82 total
|-  #) [# of hits] regular expression
|   1) [82] ^.*WARNING - wrong username: ".*", password: ".*", IP: "<HOST>"$
`-

Ignoreregex: 0 total
```

## 6. Restart fail2ban
```bash
sudo systemctl restart fail2ban
sudo systemctl status fail2ban --no-pager
```

## 7. Check the jail
Login failure credentials, and check the jail with the following commands.
```bash
sudo fail2ban-client status
sudo fail2ban-client status 3xui-admin
```

Example:
```
Status for the jail: 3xui-admin
|- Filter
|  |- Currently failed: 1
|  |- Total failed:     1
|  `- File list:        /var/log/x-ui/3xui.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
```

## 8. Watch bans live
```bash
sudo tail -f /var/log/fail2ban.log
```

=================================================

*🔥 Final notice: 👉 If it does NOT log failed attempts → fail2ban won’t work.*