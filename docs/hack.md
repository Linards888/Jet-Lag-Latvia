# hack.md

Cool shortcuts, functions and terminal tricks for the Raspberry Pi. They make running the Jet Lag server faster and the terminal more fun.
The plain command lists are in [GAME-COMMANDS.md](GAME-COMMANDS.md) and [NETWORK-COMMANDS.md](NETWORK-COMMANDS.md).

---

## Contents

1. [How functions and aliases work](#1-how-functions-and-aliases-work)
2. [The big paste: install everything at once](#2-the-big-paste-install-everything-at-once)
3. [What every shortcut does](#3-what-every-shortcut-does)
4. [Keyboard tricks](#4-keyboard-tricks)
5. [History tricks](#5-history-tricks)
6. [Power one-liners](#6-power-one-liners)
7. [Cool things from the internet with curl](#7-cool-things-from-the-internet-with-curl)
8. [Fun terminal toys](#8-fun-terminal-toys)
9. [A welcome screen when you log in](#9-a-welcome-screen-when-you-log-in)
10. [Undo / remove it all](#10-undo--remove-it-all)

---

## 1. How functions and aliases work

* An **alias** is a short name for a longer command:
  `alias ll='ls -lah'` means typing `ll` runs `ls -lah`.
* A **function** is a mini program with a name. It can take arguments (`$1` is the first, `$2` the second, `$@` all of them):

  ```bash
  hello() { echo "Hello, $1!"; }
  hello Linards      # prints: Hello, Linards!
  ```

* Typed straight into the terminal, they disappear when you log out. To keep them forever, put them in **`~/.bashrc`**. That file runs every time you open a terminal.
* After changing `~/.bashrc`, load it again with `source ~/.bashrc` (or just open a new terminal).

| Command | What it does |
|---|---|
| `alias` | List every alias you have |
| `declare -F` | List every function name |
| `type jlhealth` | Show what a command really is (alias, function or program) and its code |
| `unalias ll` | Remove an alias for this session |
| `nano ~/.bashrc` | Edit your shortcuts by hand |

---

## 2. The big paste: install everything at once

Paste this **whole block** into the Pi terminal and press Enter. It saves all the shortcuts into their own file, `~/.jetlag_hacks`, and tells `~/.bashrc` to load it. Run it only once; running it again just replaces the file.

> If your game folder, data folder or port are different, change the first three `export` lines before pasting.

```bash
cat > ~/.jetlag_hacks <<'EOF'
# ===== Jet Lag hacks (installed from docs/hack.md) =====
export JL=~/Jet-Lag-Latvia
export JLDATA=~/jetlag-data
export JLPORT=8080

# ---------- game shortcuts ----------
alias jl='cd "$JL"'
alias jlstatus='systemctl status jetlag --no-pager'
alias jllog='journalctl -u jetlag -f'
alias jlerr='journalctl -u jetlag -p err -n 50 --no-pager'
alias jlrestart='sudo systemctl restart jetlag && sleep 2 && jlhealth'
alias jlstop='sudo systemctl stop jetlag'
alias jlstart='sudo systemctl start jetlag'

jlhealth() {   # is the game answering?
  if curl -s --max-time 5 "http://127.0.0.1:$JLPORT/api/health"; then echo "  <- game OK"
  else echo "game is NOT answering. Try: jlrestart"; fi
}
jllink() {     # print the public game link
  tailscale funnel status 2>/dev/null | grep -o 'https://[^ ]*' | head -1
}
jlqr() {       # show the game link as a QR code in the terminal, friends scan it with their phone
  local link; link=$(jllink)
  [ -z "$link" ] && { echo "Funnel is off. Run: sudo tailscale funnel --bg $JLPORT"; return 1; }
  echo "$link"; curl -s "https://qrenco.de/$link"
}
jlupdate() {   # pull the newest version and restart
  ( cd "$JL" && git pull && sudo systemctl restart jetlag ) && sleep 2 && jlhealth
}
jlbackup() {   # back up games.json right now and show the newest backups
  "$JL/deploy/backup.sh" && ls -lht "$JLDATA/backups" | head -4
}
jlrestore() {  # jlrestore games-20261112-0400.json  (no argument = list backups)
  if [ -z "$1" ]; then ls -t "$JLDATA/backups"; return; fi
  [ -f "$JLDATA/backups/$1" ] || { echo "no such backup: $1"; return 1; }
  sudo systemctl stop jetlag
  cp "$JLDATA/games.json" "$JLDATA/games-before-restore.json"
  cp "$JLDATA/backups/$1" "$JLDATA/games.json"
  sudo systemctl start jetlag && sleep 2 && jlhealth
}
jlcheck() {    # whole chain check: internet -> game -> tailscale -> funnel -> public link
  printf 'internet ... '; ping -c1 -W3 1.1.1.1 >/dev/null 2>&1 && echo ok || echo FAIL
  printf 'dns      ... '; ping -c1 -W3 google.com >/dev/null 2>&1 && echo ok || echo FAIL
  printf 'service  ... '; systemctl is-active jetlag
  printf 'game     ... '; curl -s --max-time 5 "http://127.0.0.1:$JLPORT/api/health" >/dev/null && echo ok || echo FAIL
  printf 'tailscale... '; tailscale status >/dev/null 2>&1 && echo ok || echo FAIL
  local link; link=$(jllink)
  printf 'funnel   ... '; [ -n "$link" ] && echo "$link" || echo OFF
  [ -n "$link" ] && { printf 'public   ... '; curl -s --max-time 15 "$link/api/health" >/dev/null && echo ok || echo FAIL; }
}

# ---------- Pi health ----------
temp() {       # CPU temperature (Raspberry Pi and Rock Pi)
  if command -v vcgencmd >/dev/null; then vcgencmd measure_temp | cut -d= -f2
  else awk '{printf "%.1f C\n", $1/1000}' /sys/class/thermal/thermal_zone0/temp; fi
}
pi() {         # one-screen dashboard
  echo "== $(hostname)   $(date '+%d.%m.%Y %H:%M')   $(uptime -p)"
  echo "temp    $(temp)"
  echo "load    $(cut -d' ' -f1-3 /proc/loadavg)"
  echo "memory  $(free -h | awk '/Mem/ {print $3 " used of " $2}')"
  echo "disk    $(df -h / | awk 'NR==2 {print $3 " used of " $2 " (" $5 ")"}')"
  echo "lan ip  $(hostname -I | cut -d' ' -f1)"
  echo "ts ip   $(tailscale ip -4 2>/dev/null || echo n/a)"
  echo "game    $(systemctl is-active jetlag)   $(curl -s --max-time 3 "http://127.0.0.1:$JLPORT/api/health")"
  echo "link    $(jllink)"
}
alias live='watch -n 5 -c "bash -ic pi 2>/dev/null"'   # pi dashboard, refreshed every 5 s (Ctrl+C to quit)

# ---------- everyday helpers ----------
alias ll='ls -lah'
alias ..='cd ..'
alias ...='cd ../..'
alias c='clear'
alias h='history | tail -30'
alias ports='sudo ss -ltnp'
alias myip='curl -s https://ifconfig.me; echo'
alias please='sudo $(fc -ln -1)'          # run the last command again with sudo
alias update='sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y'

mkcd() { mkdir -p "$1" && cd "$1"; }      # make a folder and go into it
up()   { cd "$(printf '../%.0s' $(seq 1 "${1:-1}"))"; }   # up 3 = cd ../../..
bak()  { cp -r "$1" "$1.bak-$(date +%Y%m%d-%H%M)" && echo "saved $1.bak-$(date +%Y%m%d-%H%M)"; }
port() { sudo ss -ltnp | grep ":$1 " || echo "nothing on port $1"; }
findtxt() { grep -rn --color=auto "$1" "${2:-.}"; }   # findtxt "word" [folder]
biggest() { du -ah "${1:-.}" 2>/dev/null | sort -rh | head -15; }   # 15 biggest things in a folder
serve() {      # share the current folder as a web page: http://<pi-ip>:8000
  echo "open http://$(hostname -I | cut -d' ' -f1):${1:-8000}  (Ctrl+C to stop)"
  python3 -m http.server "${1:-8000}"
}
extract() {    # unpack any archive
  case "$1" in
    *.tar.gz|*.tgz) tar xzf "$1" ;;
    *.tar.xz)       tar xJf "$1" ;;
    *.tar.bz2)      tar xjf "$1" ;;
    *.tar)          tar xf "$1" ;;
    *.zip)          unzip "$1" ;;
    *.gz)           gunzip "$1" ;;
    *) echo "don't know how to extract '$1'" ;;
  esac
}
weather() { curl -s "https://wttr.in/${1:-Riga}?m&lang=lv"; }   # weather Liepaja
cheat()   { curl -s "https://cheat.sh/$1"; }                    # cheat tar, cheat curl, cheat python/lists
qr()      { curl -s "https://qrenco.de/$*"; }                   # qr any text or link

# ---------- nicer prompt: green user@host, blue folder, git branch in pink ----------
_branch() { git branch 2>/dev/null | sed -n 's/^\* //p'; }
PS1='\[\e[32m\]\u@\h\[\e[0m\]:\[\e[34m\]\w\[\e[35m\]$( b=$(_branch); [ -n "$b" ] && echo " ($b)")\[\e[0m\]\$ '

# ---------- bigger, smarter history ----------
HISTSIZE=10000
HISTFILESIZE=20000
HISTCONTROL=ignoreboth:erasedups   # no duplicates, commands starting with a space are not saved
shopt -s histappend                # several terminals don't overwrite each other's history
shopt -s autocd 2>/dev/null        # type a folder name to cd into it
shopt -s cdspell 2>/dev/null       # fixes small typos in cd
EOF
grep -q 'jetlag_hacks' ~/.bashrc || echo '[ -f ~/.jetlag_hacks ] && . ~/.jetlag_hacks' >> ~/.bashrc
source ~/.bashrc && echo "hacks installed - try: pi"
```

Want to change something later? `nano ~/.jetlag_hacks`, save, then `source ~/.bashrc`.

---

## 3. What every shortcut does

### Game

| Type this | What it does |
|---|---|
| `jl` | Jump to the game folder |
| `jlstatus` | Is the game service running |
| `jllog` | Watch the game log live (`Ctrl+C` to stop watching) |
| `jlerr` | Last 50 errors from the game |
| `jlstart` / `jlstop` / `jlrestart` | Start / stop / restart the game (restart also checks it came back) |
| `jlhealth` | Asks the game "are you alive?" |
| `jllink` | Prints the public game link |
| `jlqr` | **Shows the game link as a QR code in the terminal.** Friends scan it with their phone camera and they're in |
| `jlupdate` | `git pull` + restart + health check in one go |
| `jlbackup` | Back up `games.json` right now |
| `jlrestore` | Lists backups. `jlrestore games-20261112-0400.json` restores that one safely (stops the game, keeps a copy of the current file, starts again) |
| `jlcheck` | Checks the whole chain: internet, DNS, service, game, Tailscale, Funnel, public link. The first `FAIL` is your problem |

### Pi

| Type this | What it does |
|---|---|
| `pi` | Dashboard: temperature, load, memory, disk, IPs, game status and link |
| `live` | The same dashboard, refreshing every 5 seconds |
| `temp` | CPU temperature |
| `update` | Update every package on the Pi |
| `ports` | Every program listening on a port |
| `port 8080` | What is using port 8080 |
| `myip` | Your public internet IP |
| `biggest ~` | The 15 biggest files/folders (find what fills the disk) |

### Everyday

| Type this | What it does |
|---|---|
| `ll` | List files with sizes, including hidden ones |
| `..` / `...` | Up one / two folders |
| `up 3` | Up three folders |
| `mkcd test` | Make folder `test` and go into it |
| `bak games.json` | Copy a file with the date in the name before you edit it (`games.json.bak-20261112-1530`) |
| `findtxt "checkin" ~/Jet-Lag-Latvia/server` | Find text in every file of a folder |
| `extract file.zip` | Unpack any archive (zip, tar.gz, tar.xz ...) |
| `serve` | Turn the current folder into a web page on `http://<pi-ip>:8000`, handy for grabbing files from your phone |
| `please` | Forgot `sudo`? This runs the last command again with `sudo` |
| `c` | Clear the screen |
| `h` | Your last 30 commands |
| `weather` / `weather Liepaja` | Weather forecast in the terminal |
| `cheat tar` | Quick examples for any command |
| `qr "hello"` | Any text as a QR code |

---

## 4. Keyboard tricks

These work in any Linux terminal, no install needed.

| Keys | What it does |
|---|---|
| `Tab` | Auto-complete a command, file or folder name. Press twice to see all options |
| `Ctrl+R` | Search your command history. Type part of a command, press `Ctrl+R` again for older matches, `Enter` to run |
| `Ctrl+C` | Stop the running command |
| `Ctrl+Z` | Pause the running command (`fg` brings it back, `bg` keeps it running in the background) |
| `Ctrl+D` | Log out / close the terminal (same as `exit`) |
| `Ctrl+L` | Clear the screen |
| `Ctrl+A` / `Ctrl+E` | Jump to the start / end of the line |
| `Ctrl+U` | Delete everything before the cursor |
| `Ctrl+K` | Delete everything after the cursor |
| `Ctrl+W` | Delete the word before the cursor |
| `Ctrl+Y` | Paste back what you just deleted |
| `Alt+.` | Insert the last word of the previous command (press again for older ones) |
| `Alt+B` / `Alt+F` | Jump back / forward one word |
| `↑` / `↓` | Previous / next command |

---

## 5. History tricks

| Type | What it does |
|---|---|
| `!!` | The whole last command. `sudo !!` = last command with sudo |
| `!$` | The last word of the last command. `mkdir newfolder` then `cd !$` |
| `!*` | Every argument of the last command |
| `!git` | Run the most recent command that started with `git` |
| `!123` | Run command number 123 from `history` |
| `^old^new` | Run the last command again with `old` replaced by `new` |
| `history \| grep tailscale` | Find every tailscale command you ever typed |
| ` command` (space first) | With the hacks installed, a command starting with a space isn't saved in history |

---

## 6. Power one-liners

| Command | What it does |
|---|---|
| `watch -n 2 temp` | Run a command again every 2 seconds and show the result |
| `watch -d -n 1 'sudo ss -tn state established \| wc -l'` | Count of open connections, live (how many players are connected) |
| `journalctl -u jetlag -f \| grep --line-buffered -i error` | Watch the game log live, only error lines |
| `command \| tee out.txt` | Show the output on screen **and** save it to a file |
| `command > out.txt 2>&1` | Save normal output and errors to a file |
| `long-command; echo -e '\a'` | Beep when a long command is done |
| `time python3 -m unittest discover -s tests` | How long a command takes |
| `nohup python3 server/app.py --port 8090 &` | Start something that keeps running after you log out |
| `sleep 600 && sudo systemctl restart jetlag &` | Do something in 10 minutes, in the background |
| `cp games.json{,.bak}` | Brace trick: same as `cp games.json games.json.bak` |
| `mkdir -p test/{a,b,c}` | Make three folders at once |
| `ls *.json \| wc -l` | Count files |
| `du -sh * \| sort -rh` | Folder sizes, biggest first |
| `find ~ -name "*.log" -mtime +30` | Files ending in `.log` older than 30 days |
| `python3 -m json.tool games.json \| less` | Pretty-print any JSON file |
| `diff -u old.txt new.txt` | Show the differences between two files |
| `cal` | A calendar in the terminal |
| `date -d "+3 days"` | What date it is in 3 days (plan a Race end date) |
| `echo $((60*24*7))` | Quick maths: minutes in a week |

---

## 7. Cool things from the internet with curl

Nothing to install, they just need internet.

| Command | What it does |
|---|---|
| `curl wttr.in/Riga` | Weather forecast as ASCII art |
| `curl wttr.in/Riga?format=3` | One-line weather: `Riga: ☀️ +5°C` |
| `curl wttr.in/Moon` | Today's moon phase |
| `curl qrenco.de/https://example.com` | Any link as a QR code |
| `curl cheat.sh/rsync` | Examples for any command (`cheat.sh/python/read+file` works too) |
| `curl parrot.live` | A dancing party parrot (`Ctrl+C` to stop) |
| `curl ifconfig.me` | Your public IP |
| `curl ipinfo.io` | Your public IP with city and internet provider |
| `curl -s https://api.github.com/repos/Linards888/Jet-Lag-Latvia/commits?per_page=3 \| grep '"message"'` | Last 3 commit messages on GitHub, without git |

---

## 8. Fun terminal toys

Install them all at once:

```bash
sudo apt install -y cowsay figlet toilet lolcat cmatrix sl fortune-mod neofetch asciiquarium btop
```

(If one name isn't found on your system, remove it from the list and run again.)

| Command | What it does |
|---|---|
| `cmatrix` | The falling green "Matrix" code. `q` to quit. `cmatrix -C magenta` for pink |
| `cowsay "Jet Lag time"` | A cow says your text. `cowsay -f dragon hi` for a dragon (`cowsay -l` lists animals) |
| `figlet JET LAG` | Your text in big letters |
| `figlet JET LAG \| lolcat` | Big letters in rainbow colours |
| `toilet -f mono12 -F metal LATVIA` | Even bigger, coloured letters |
| `fortune \| cowsay \| lolcat` | A random quote, said by a rainbow cow |
| `sl` | A steam train drives across the screen (it's what you get when you mistype `ls`) |
| `neofetch` | System info next to a big logo of your Linux. Great for screenshots |
| `asciiquarium` | An aquarium with fish swimming in the terminal |
| `btop` | A very pretty live view of CPU, memory, disk and network |
| `yes "LATVIJA" \| lolcat` | Fills the screen with rainbow text (`Ctrl+C`) |
| `while true; do echo -n "$(temp) "; sleep 1; done` | Live temperature ticker |

---

## 9. A welcome screen when you log in

Every time you SSH into the Pi, show a big title and the dashboard. Paste once:

```bash
cat >> ~/.jetlag_hacks <<'EOF'

# ---------- welcome screen (only in interactive terminals) ----------
if [[ $- == *i* ]] && [ -z "$JL_WELCOMED" ]; then
  export JL_WELCOMED=1
  command -v figlet >/dev/null && { figlet -f small "JET LAG" | { command -v lolcat >/dev/null && lolcat || cat; }; }
  pi
  echo
fi
EOF
source ~/.bashrc
```

Log out and in again (`exit`, then `ssh` again) to see it.

---

## 10. Undo / remove it all

| Command | What it does |
|---|---|
| `nano ~/.jetlag_hacks` | Change or delete single shortcuts |
| `rm ~/.jetlag_hacks` | Remove all the hacks (open a new terminal afterwards) |
| `sed -i '/jetlag_hacks/d' ~/.bashrc` | Remove the line that loads them from `~/.bashrc` |
| `sudo apt remove cowsay figlet toilet lolcat cmatrix sl fortune-mod neofetch asciiquarium btop` | Uninstall the toys |

Nothing in this file changes the game itself. It only adds shortcuts to **your** terminal.
