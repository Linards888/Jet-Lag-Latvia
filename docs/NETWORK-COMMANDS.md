# Network and system commands

Useful commands for the internet side of the game (Tailscale, Funnel, ports, DNS, SSH) and for looking after the Raspberry Pi and your Windows PC.
Commands for the game itself are in [GAME-COMMANDS.md](GAME-COMMANDS.md).

> Commands marked **Pi** run in the Raspberry Pi terminal (Linux). Commands marked **Win** run in Windows PowerShell.
> `sudo` means "run as administrator" on Linux; it may ask for the Pi password.

---

## Contents

1. [Tailscale](#1-tailscale)
2. [Tailscale Funnel (the public game link)](#2-tailscale-funnel-the-public-game-link)
3. [Is the internet working?](#3-is-the-internet-working)
4. [IP addresses and network cards](#4-ip-addresses-and-network-cards)
5. [DNS (names to addresses)](#5-dns-names-to-addresses)
6. [Ports: who is listening, is a port open](#6-ports-who-is-listening-is-a-port-open)
7. [curl: testing web addresses](#7-curl-testing-web-addresses)
8. [SSH: controlling the Pi from your PC](#8-ssh-controlling-the-pi-from-your-pc)
9. [Copying files between PC and Pi](#9-copying-files-between-pc-and-pi)
10. [Wi-Fi](#10-wi-fi)
11. [Firewall](#11-firewall)
12. [Pi health: CPU, memory, disk, temperature](#12-pi-health-cpu-memory-disk-temperature)
13. [Processes](#13-processes)
14. [Updating and rebooting the Pi](#14-updating-and-rebooting-the-pi)
15. [Handy Linux commands](#15-handy-linux-commands)
16. [Handy Windows commands](#16-handy-windows-commands)
17. [Troubleshooting checklist](#17-troubleshooting-checklist)

---

## 1. Tailscale

Tailscale is a private network between your own devices (PC, phone, Pi). It works from anywhere, no router setup needed.

| Command | Where | What it does |
|---|---|---|
| `tailscale status` | Pi / Win | Lists every device in your tailnet, its Tailscale IP and whether it is online |
| `tailscale ip -4` | Pi / Win | This device's Tailscale IP (starts with `100.`) |
| `tailscale ping <device-name>` | Pi / Win | Checks that you can reach another device through Tailscale and shows if the connection is direct or relayed |
| `sudo tailscale up` | Pi | Connects to Tailscale (first time it prints a login link) |
| `sudo tailscale down` | Pi | Disconnects from Tailscale (the game link stops working) |
| `sudo tailscale up --ssh` | Pi | Also lets you SSH into the Pi through Tailscale without passwords/keys |
| `tailscale netcheck` | Pi / Win | Tests your internet connection for Tailscale: UDP, NAT type, nearest relay and its speed |
| `tailscale whois <100.x.y.z>` | Pi / Win | Who owns a Tailscale IP |
| `tailscale version` | Pi / Win | Installed version |
| `sudo tailscale update` | Pi | Updates Tailscale to the newest version |
| `sudo tailscale logout` | Pi | Logs the Pi out of your account (you'll need to log in again) |
| `sudo systemctl restart tailscaled` | Pi | Restarts the Tailscale background service if it acts weird |
| `journalctl -u tailscaled -n 50 --no-pager` | Pi | Tailscale's own log |

Admin pages in the browser:

* Devices: https://login.tailscale.com/admin/machines
* DNS (MagicDNS, HTTPS certificates): https://login.tailscale.com/admin/dns
* Access controls (Funnel permission): https://login.tailscale.com/admin/acls

---

## 2. Tailscale Funnel (the public game link)

Funnel gives the Pi a public `https://<name>.<tailnet>.ts.net` address that anyone can open. That's the link players use.

| Command | What it does |
|---|---|
| `sudo tailscale funnel --bg 8080` | Publishes the game (port 8080) on the internet and keeps it on in the background, also after reboots |
| `tailscale funnel status` | Shows the public link and where it points (should say `proxy http://127.0.0.1:8080`) |
| `sudo tailscale funnel --https=443 off` | Turns off the public link. The game still runs, but nobody outside can reach it |
| `sudo tailscale funnel reset` | Removes all Funnel/Serve settings (start again from scratch) |
| `sudo tailscale serve --bg 8080` | Like Funnel, but **only** for devices in your tailnet (private testing link) |
| `tailscale serve status` | Shows private Serve settings |
| `sudo tailscale serve reset` | Removes all Serve settings |
| `sudo tailscale funnel 8080` | Funnel in the foreground: works only while the terminal is open (`Ctrl+C` stops it). Good for a quick test |

If you change the game port (for example to 8090), run `sudo tailscale funnel --https=443 off` and then `sudo tailscale funnel --bg 8090`.

---

## 3. Is the internet working?

| Command | Where | What it does |
|---|---|---|
| `ping -c 4 1.1.1.1` | Pi | Sends 4 test packets to Cloudflare. Replies = the internet works |
| `ping 1.1.1.1` | Win | Same on Windows (sends 4 by default) |
| `ping -c 4 google.com` | Pi | If the IP ping works but this doesn't, DNS is broken |
| `traceroute google.com` | Pi | Shows every hop between you and the server, finds where the connection breaks (`sudo apt install traceroute`) |
| `tracert google.com` | Win | Same on Windows |
| `mtr google.com` | Pi | Live traceroute with packet loss per hop (`sudo apt install mtr`) |
| `curl -s https://ifconfig.me` | Pi / Win | Your **public** internet IP address |
| `Test-NetConnection google.com -Port 443` | Win | Checks that a website and port can be reached |
| `speedtest-cli` | Pi | Download/upload speed test (`sudo apt install speedtest-cli`) |

---

## 4. IP addresses and network cards

| Command | Where | What it does |
|---|---|---|
| `hostname -I` | Pi | All IP addresses of the Pi, short (the first one is usually the home network IP) |
| `ip -br addr` | Pi | Every network card with its IP, short form |
| `ip addr` | Pi | Every network card in detail |
| `ip route` | Pi | Routes; the `default via ...` line is your router |
| `ip neigh` | Pi | Other devices the Pi has recently talked to on the home network |
| `hostname` | Pi / Win | Name of this computer |
| `ipconfig` | Win | IP addresses of your PC |
| `ipconfig /all` | Win | Full details: MAC address, DNS servers, DHCP |
| `ipconfig /release` then `ipconfig /renew` | Win | Get a new IP from the router (fixes some "no internet" cases) |
| `arp -a` | Win | Devices on your home network that your PC knows about (find the Pi's IP) |
| `Get-NetIPAddress -AddressFamily IPv4` | Win | IPv4 addresses, PowerShell way |

---

## 5. DNS (names to addresses)

| Command | Where | What it does |
|---|---|---|
| `nslookup <name>.ts.net` | Pi / Win | Which IP a name points to |
| `dig <name>.ts.net` | Pi | Same, more detail (`sudo apt install dnsutils`) |
| `dig +short <name>.ts.net` | Pi | Only the IP |
| `cat /etc/resolv.conf` | Pi | Which DNS servers the Pi uses |
| `resolvectl status` | Pi | DNS settings per network card (newer systems) |
| `ipconfig /flushdns` | Win | Clears the Windows DNS cache (after a link changed and the old one is still used) |
| `Resolve-DnsName <name>` | Win | PowerShell DNS lookup |

A new Funnel link can take up to ~10 minutes before DNS works everywhere.

---

## 6. Ports: who is listening, is a port open

| Command | Where | What it does |
|---|---|---|
| `sudo ss -ltnp` | Pi | Every program waiting for connections (listening) and its port |
| `sudo ss -ltnp \| grep 8080` | Pi | Who is using port 8080 |
| `sudo ss -tnp` | Pi | Current open connections |
| `sudo lsof -i :8080` | Pi | Which process holds port 8080 |
| `nc -zv 127.0.0.1 8080` | Pi | Quick "is port 8080 open?" check |
| `netstat -ano \| findstr :8080` | Win | Who is using port 8080 (last column is the process ID) |
| `Get-NetTCPConnection -LocalPort 8080` | Win | Same, PowerShell way |
| `Test-NetConnection <pi-ip> -Port 8080` | Win | Can your PC reach the game on the Pi over the home network? |
| `taskkill /PID <id> /F` | Win | Kill the program using the port (use the PID from netstat) |

---

## 7. curl: testing web addresses

`curl` is available on the Pi and on Windows 10/11 (`curl.exe` in PowerShell).

| Command | What it does |
|---|---|
| `curl -s <url>` | Download a page and print it (`-s` = no progress bar) |
| `curl -I <url>` | Only the headers (status code, content type, caching) |
| `curl -sv <url>` | Verbose: shows DNS, connection, HTTPS certificate and headers. Best for debugging |
| `curl -s --max-time 20 <url>` | Give up after 20 seconds instead of hanging |
| `curl -o file.html <url>` | Save to a file |
| `curl -L <url>` | Follow redirects |
| `curl -s -o /dev/null -w "%{http_code}\n" <url>` | Print only the status code (200 = OK, 404 = not found, 502 = backend down) |
| `curl -s -o /dev/null -w "dns %{time_namelookup}  connect %{time_connect}  total %{time_total}\n" <url>` | Where the time goes when loading a page |
| `curl -X POST -H "Content-Type: application/json" -d '{"a":1}' <url>` | Send JSON (like the app does) |

Example for the game: `curl -sv --max-time 20 https://<your-name>.ts.net/api/health`

---

## 8. SSH: controlling the Pi from your PC

| Command | Where | What it does |
|---|---|---|
| `ssh pi@<pi-ip>` | Win | Log into the Pi over the home network (user `pi`, change if yours is different) |
| `ssh pi@<pi-tailscale-name>` | Win | Log in from anywhere through Tailscale |
| `exit` | Pi | Leave the SSH session |
| `ssh-keygen -t ed25519` | Win | Create an SSH key (so you don't type a password every time) |
| `type $env:USERPROFILE\.ssh\id_ed25519.pub \| ssh pi@<pi-ip> "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"` | Win | Copy your key to the Pi (PowerShell) |
| `ssh-copy-id pi@<pi-ip>` | Git Bash | Same thing, simpler, from Git Bash |
| `ssh pi@<pi-ip> "systemctl status jetlag --no-pager"` | Win | Run one command on the Pi without staying logged in |
| `sudo systemctl status ssh` | Pi | Is the SSH server running on the Pi |
| `sudo systemctl enable --now ssh` | Pi | Turn on SSH |
| `ssh-keygen -R <pi-ip>` | Win | Fix the "REMOTE HOST IDENTIFICATION HAS CHANGED" error after reinstalling the Pi |

**Keep things running after you close SSH:** use `tmux` (`sudo apt install tmux`).

| Command | What it does |
|---|---|
| `tmux new -s game` | Start a session called "game" |
| `Ctrl+B` then `D` | Detach: leave it running in the background |
| `tmux attach -t game` | Come back to it |
| `tmux ls` | List sessions |

---

## 9. Copying files between PC and Pi

| Command | Where | What it does |
|---|---|---|
| `scp file.txt pi@<pi-ip>:~/` | Win | Copy a file from your PC to the Pi's home folder |
| `scp pi@<pi-ip>:~/jetlag-data/games.json .` | Win | Copy a file from the Pi to the current PC folder |
| `scp -r pi@<pi-ip>:~/jetlag-data ./backup` | Win | Copy a whole folder from the Pi |
| `rsync -av ~/jetlag-data/ /mnt/usb/jetlag-data/` | Pi | Copy only what changed (to a USB stick, for example) |
| `rsync -av pi@<pi-ip>:~/jetlag-data/ ./backup/` | Git Bash / WSL | Same, from the Pi to your PC |

---

## 10. Wi-Fi

| Command | Where | What it does |
|---|---|---|
| `nmcli dev wifi list` | Pi | Wi-Fi networks nearby with signal strength |
| `sudo nmcli dev wifi connect "Name" password "pass"` | Pi | Connect to a Wi-Fi network |
| `nmcli con show` | Pi | Saved connections |
| `iwconfig` | Pi | Current Wi-Fi link: network name, signal, speed |
| `sudo raspi-config` | Pi | Raspberry Pi settings menu (Wi-Fi, SSH, hostname, timezone) |
| `netsh wlan show interfaces` | Win | Your PC's current Wi-Fi network and signal |
| `netsh wlan show profiles` | Win | Wi-Fi networks your PC has saved |

For the game the Pi is best on a **network cable**: more stable than Wi-Fi.

---

## 11. Firewall

The game listens on `127.0.0.1` and goes out through Tailscale, so it normally needs no firewall rules.

| Command | Where | What it does |
|---|---|---|
| `sudo ufw status verbose` | Pi | Is the firewall on, and which ports are allowed |
| `sudo ufw allow ssh` | Pi | Allow SSH **before** turning the firewall on, otherwise you lock yourself out |
| `sudo ufw allow 8080/tcp` | Pi | Allow the game on the home network (only needed with `--host 0.0.0.0`) |
| `sudo ufw enable` / `sudo ufw disable` | Pi | Turn the firewall on / off |
| `Get-NetFirewallProfile \| Select Name,Enabled` | Win | Is the Windows firewall on |

---

## 12. Pi health: CPU, memory, disk, temperature

| Command | What it does |
|---|---|
| `htop` | Live view of CPU, memory and programs (`q` to quit; `sudo apt install htop`) |
| `top` | Same, always installed |
| `uptime` | How long the Pi has been on and its load |
| `free -h` | Memory used and free |
| `df -h` | Disk space on every drive. If `/` is over 90 %, clean up |
| `du -sh ~/*` | Size of each folder in your home folder |
| `vcgencmd measure_temp` | CPU temperature (Raspberry Pi). Above ~80 °C it slows down |
| `vcgencmd get_throttled` | `throttled=0x0` = fine. Anything else = it was too hot or the power supply is too weak |
| `cat /sys/class/thermal/thermal_zone0/temp` | Temperature on other boards (Rock Pi), in thousandths of °C |
| `dmesg -T \| tail -30` | Last system messages (USB, disk, power problems) |
| `sudo journalctl --disk-usage` | How much space logs take |
| `sudo journalctl --vacuum-size=100M` | Shrink old logs to 100 MB |
| `lsblk` | List drives and SD cards |

---

## 13. Processes

| Command | Where | What it does |
|---|---|---|
| `ps aux \| grep app.py` | Pi | Is the game server process running (and how many copies) |
| `pgrep -af python` | Pi | Every Python program running |
| `pkill -f "server/app.py"` | Pi | Stop every game server started by hand |
| `kill <pid>` | Pi | Politely stop a process by ID (it saves first) |
| `kill -9 <pid>` | Pi | Force stop (no saving, last resort) |
| `Get-Process python` | Win | Running Python programs |
| `Stop-Process -Name python` | Win | Stop every Python program on the PC |

---

## 14. Updating and rebooting the Pi

| Command | What it does |
|---|---|
| `sudo apt update` | Get the list of new package versions |
| `sudo apt upgrade -y` | Install all updates |
| `sudo apt autoremove -y` | Remove packages that are no longer needed |
| `sudo reboot` | Restart the Pi. The game and Funnel start again by themselves |
| `sudo shutdown now` | Turn off safely (always do this before pulling the power) |
| `sudo shutdown -r +5` | Restart in 5 minutes |
| `cat /etc/os-release` | Which Linux version is installed |
| `python3 --version` | Python version (game needs 3.8+) |
| `timedatectl` | Date, time and timezone. Should be `Europe/Riga` |
| `sudo timedatectl set-timezone Europe/Riga` | Set the timezone to Latvia (game day windows depend on it) |

---

## 15. Handy Linux commands

| Command | What it does |
|---|---|
| `pwd` | Which folder you are in |
| `ls -lah` | List files, including hidden ones, with sizes |
| `cd ~` / `cd ..` / `cd -` | Go home / up one folder / back to the previous folder |
| `cat file` | Print a file |
| `less file` | Read a long file (arrows to scroll, `/word` to search, `q` to quit) |
| `tail -f file` | Watch a file grow live |
| `nano file` | Simple text editor (`Ctrl+O` save, `Ctrl+X` quit) |
| `cp a b` / `mv a b` / `rm file` | Copy / move or rename / delete (no recycle bin!) |
| `mkdir -p folder` | Make a folder |
| `grep -rn "text" .` | Find text in every file in this folder |
| `find . -name "*.json"` | Find files by name |
| `history` | Commands you typed before. `!123` runs number 123 again |
| `Ctrl+R` | Search your command history while typing |
| `Ctrl+C` | Stop the running command |
| `Ctrl+L` or `clear` | Clear the screen |
| `sudo !!` | Run the last command again with sudo |
| `man <command>` | Manual for any command (`q` to quit) |
| `<command> --help` | Short help for most commands |

---

## 16. Handy Windows commands (PowerShell)

| Command | What it does |
|---|---|
| `cd C:\Users\linar\Documents\GitHub\Jet-Lag-Latvia` | Go to the project |
| `ls` / `dir` | List files |
| `python --version` | Python version |
| `python server/app.py --port 8080` | Run the game on your PC |
| `start http://localhost:8080` | Open the game in your browser |
| `Get-Content file -Tail 20 -Wait` | Watch the end of a file live (like `tail -f`) |
| `Select-String -Path *.py -Pattern "text"` | Find text in files (like `grep`) |
| `Get-Command <name>` | Where a program is installed |
| `winget install Tailscale.Tailscale` | Install Tailscale on Windows |
| `winget upgrade --all` | Update every program installed with winget |
| `Clear-DnsClientCache` | Clear the DNS cache (same as `ipconfig /flushdns`) |
| `Get-NetAdapter` | Network cards and whether they are up |
| `Restart-NetAdapter -Name "Wi-Fi"` | Restart Wi-Fi (run PowerShell as administrator) |

---

## 17. Troubleshooting checklist

Go from top to bottom. The first step that fails is where the problem is.

| # | Check | Command (Pi) | Good answer |
|---|---|---|---|
| 1 | Pi has internet | `ping -c 3 1.1.1.1` | Replies, no "100% packet loss" |
| 2 | DNS works | `ping -c 3 google.com` | Replies |
| 3 | Game is running | `systemctl is-active jetlag` | `active` |
| 4 | Game answers locally | `curl -s http://127.0.0.1:8080/api/health` | `{"ok":true,...}` |
| 5 | Port is the right one | `sudo ss -ltnp \| grep 8080` | A `python3` line |
| 6 | Tailscale is connected | `tailscale status` | First line is the Pi, no "Logged out" |
| 7 | Funnel is on | `tailscale funnel status` | `https://...ts.net` with `proxy http://127.0.0.1:8080` |
| 8 | Public link works | `curl -s --max-time 20 https://<your-name>.ts.net/api/health` | `{"ok":true,...}` |
| 9 | Phone can open it | Open the link on **mobile data** (Wi-Fi off) | Game start screen |
| 10 | Pi is healthy | `vcgencmd get_throttled`, `df -h`, `free -h` | `0x0`, disk not full, memory free |

Fixes for the most common failures:

* Step 3 or 4 fails: `sudo systemctl restart jetlag` and `journalctl -u jetlag -n 50 --no-pager`.
* Step 6 fails: `sudo tailscale up`.
* Step 7 fails: `sudo tailscale funnel --bg 8080`. If it says "Funnel is not enabled", open the link it prints and approve it.
* Step 8 fails but 7 is fine: wait up to 10 minutes (new certificate / DNS), then `sudo systemctl restart tailscaled`.
* Step 10 shows throttling: use a better power supply (official 5V 3A) and a fan or heatsink.
