# Game commands

Every command for running, testing, updating and looking after the Jet Lag Latvia server.
Network, Tailscale and general Linux/Windows commands are in [NETWORK-COMMANDS.md](NETWORK-COMMANDS.md).
In-game owner actions (`team_join`, `start`, `checkin` ...) are in [OWNER-CHEATSHEET.md](OWNER-CHEATSHEET.md).

> **Windows vs Raspberry Pi:** on the Pi (Linux) use `python3`. On Windows use `python` or `py`.
> Every command below is run from the project folder (`cd ~/Jet-Lag-Latvia` on the Pi).

---

## Contents

1. [Start the server by hand](#1-start-the-server-by-hand)
2. [Server options and environment variables](#2-server-options-and-environment-variables)
3. [The game as a service on the Pi (systemd)](#3-the-game-as-a-service-on-the-pi-systemd)
4. [Logs](#4-logs)
5. [Updating the game](#5-updating-the-game)
6. [Game data, backups and restoring](#6-game-data-backups-and-restoring)
7. [Owner account](#7-owner-account)
8. [Checking the server from the command line (API)](#8-checking-the-server-from-the-command-line-api)
9. [Pages in the app](#9-pages-in-the-app)
10. [Tests](#10-tests)
11. [Developer tools (`tools/`)](#11-developer-tools-tools)
12. [Git commands for this project](#12-git-commands-for-this-project)
13. [Quick fixes](#13-quick-fixes)

---

## 1. Start the server by hand

| Command | What it does |
|---|---|
| `python3 server/app.py` | Starts the game on port 8080, open to every device on your network (`0.0.0.0`). Data goes in `data/` inside the project |
| `python3 server/app.py --port 8090` | Same, but on port 8090 (use when 8080 is taken) |
| `python3 server/app.py --host 127.0.0.1 --port 8080` | Only reachable from the same computer (and through Tailscale Funnel). This is what the Pi service uses |
| `python3 server/app.py --host 0.0.0.0 --port 8080` | Reachable from phones on your home Wi-Fi at `http://<computer-ip>:8080` (but GPS needs HTTPS, so location won't work this way) |
| `Ctrl+C` | Stops the server. It saves every game to disk first and prints `Saved. Bye.` |

When it starts it prints something like:

```
Jet Lag: Latvia running on http://127.0.0.1:8080  (data: /home/pi/jetlag-data, 3 games loaded)
```

Then open `http://localhost:8080` in a browser on the same computer.

No `pip install` is needed: the server is plain Python 3.8+ with no extra libraries.

---

## 2. Server options and environment variables

| Setting | Default | What it does |
|---|---|---|
| `--host` | `0.0.0.0` | Which network address to listen on. `127.0.0.1` = this machine only |
| `--port` | `8080` | Which port to listen on |
| `HOST` | `0.0.0.0` | Same as `--host`, set as an environment variable |
| `PORT` | `8080` | Same as `--port` |
| `JETLAG_DATA` | `data/` in the project | Folder where `games.json`, `accounts.json`, `owner.json`, uploads and push keys are stored |
| `JETLAG_OWNER` | empty | Comma-separated account names that get owner rights (e.g. `linards,admin2`) |
| `JETLAG_PUSH` | `on` | Set to `off` to turn off phone push notifications |
| `JETLAG_VERBOSE` | off | Set to `1` to print every HTTP request in the log (good for debugging, noisy) |

**Linux / Pi:**

```bash
JETLAG_DATA=~/jetlag-data JETLAG_VERBOSE=1 python3 server/app.py --port 8080
```

**Windows PowerShell:**

```powershell
$env:JETLAG_DATA = "C:\jetlag-data"; $env:JETLAG_VERBOSE = "1"; python server/app.py --port 8080
```

**Windows Git Bash:** same as Linux, but with `python` instead of `python3`.

---

## 3. The game as a service on the Pi (systemd)

The service file is `/etc/systemd/system/jetlag.service` (template: [deploy/jetlag.service](../deploy/jetlag.service)). It starts the game when the Pi boots and restarts it if it crashes.

| Command | What it does |
|---|---|
| `systemctl status jetlag --no-pager` | Is the game running? Shows "active (running)" or the error |
| `sudo systemctl start jetlag` | Start the game |
| `sudo systemctl stop jetlag` | Stop the game (saves first) |
| `sudo systemctl restart jetlag` | Stop and start again. Use after every update or config change |
| `sudo systemctl enable jetlag` | Start automatically when the Pi boots |
| `sudo systemctl disable jetlag` | Don't start on boot any more |
| `sudo systemctl enable --now jetlag` | Enable on boot and start right now |
| `sudo systemctl daemon-reload` | Reload service files. Needed after you edit `jetlag.service` |
| `sudo nano /etc/systemd/system/jetlag.service` | Edit the service (port, data folder, env variables) |
| `systemctl cat jetlag` | Print the service file that is actually in use |
| `systemctl is-active jetlag` | Prints just `active` or `inactive` |
| `systemctl is-enabled jetlag` | Prints `enabled` if it will start on boot |

**Add an environment variable to the service** (for example the owner name or verbose logs):

```bash
sudo systemctl edit jetlag
```

Add these lines in the editor that opens, save, then restart:

```ini
[Service]
Environment=JETLAG_OWNER=linards
Environment=JETLAG_VERBOSE=1
```

```bash
sudo systemctl restart jetlag
```

---

## 4. Logs

| Command | What it does |
|---|---|
| `journalctl -u jetlag -f` | Watch the log live (`Ctrl+C` stops watching, the game keeps running) |
| `journalctl -u jetlag -n 100 --no-pager` | Last 100 lines |
| `journalctl -u jetlag --since "1 hour ago" --no-pager` | Everything from the last hour |
| `journalctl -u jetlag --since today --no-pager` | Everything from today |
| `journalctl -u jetlag -b --no-pager` | Everything since the Pi last booted |
| `journalctl -u jetlag -p err --no-pager` | Only errors |
| `journalctl -u jetlag --no-pager \| grep -i error` | Search the log for "error" |
| `journalctl -u jetlag --no-pager > jetlag-log.txt` | Save the whole log to a file you can send or read later |

---

## 5. Updating the game

| Command | What it does |
|---|---|
| `cd ~/Jet-Lag-Latvia && git pull && sudo systemctl restart jetlag` | Get the newest version and restart. Running games continue, because data is in `~/jetlag-data` |
| `git fetch --all` | Download info about all branches without changing anything |
| `git branch -a` | List local and remote branches |
| `git checkout delux && git pull` | Switch the Pi to the `delux` branch and update it |
| `git log --oneline -5` | Which version the Pi is on (last 5 commits) |
| `git status` | Did someone change files on the Pi by hand? |
| `git stash push -m "pi-edits" && git pull` | Put local Pi edits aside if `git pull` refuses because of them |
| `git reset --hard origin/delux` | **Throws away all local changes** and makes the Pi exactly match GitHub. Only if you are sure |

After changing translations (`tools/i18n/*.py`) on your dev computer, run `python3 tools/build_i18n.py` before committing.

---

## 6. Game data, backups and restoring

Everything is in the data folder (`~/jetlag-data` on the Pi, `data/` when run by hand):

| File / folder | What it holds |
|---|---|
| `games.json` | Every game: teams, cards, check-ins, scores |
| `accounts.json` | Player accounts, achievements, collections |
| `owner.json` | Owner account names (optional) |
| `uploads/` | Photos players uploaded as proof |
| `vapid.json` | Keys for push notifications. **Don't delete**, or every phone has to allow notifications again |
| `backups/` | Daily copies of `games.json` (kept 14 days) |

| Command | What it does |
|---|---|
| `ls -lh ~/jetlag-data` | See the files and their sizes |
| `ls -lh ~/jetlag-data/backups` | List the backups |
| `du -sh ~/jetlag-data` | Total size of the game data |
| `~/Jet-Lag-Latvia/deploy/backup.sh` | Make a backup right now |
| `crontab -l` | Show scheduled jobs (should list the 4:00 `jetlag-backup`) |
| `crontab -e` | Edit scheduled jobs |
| `python3 -m json.tool ~/jetlag-data/games.json \| less` | Read `games.json` nicely formatted (`q` to quit) |
| `python3 -m json.tool ~/jetlag-data/games.json > /dev/null && echo OK` | Check that `games.json` is valid JSON |

**Restore a backup:**

```bash
sudo systemctl stop jetlag
cp ~/jetlag-data/games.json ~/jetlag-data/games-before-restore.json
cp ~/jetlag-data/backups/games-20261112-0400.json ~/jetlag-data/games.json
sudo systemctl start jetlag
```

Always stop the server first, otherwise it overwrites your restored file with what it has in memory.

**Full backup to your Windows PC** (run on the PC, in PowerShell or Git Bash):

```bash
scp -r pi@<pi-name-or-ip>:~/jetlag-data ./jetlag-data-backup
```

---

## 7. Owner account

The owner gets the Owner console at `#/owner` (all games, change any value, act as a player).

Two ways to make an account the owner:

1. **Environment variable** `JETLAG_OWNER=yourname` (see section 3 for adding it to the service).
2. **File** `owner.json` in the data folder. It is re-read automatically, no restart needed:

```bash
echo '{"owner": ["linards"]}' > ~/jetlag-data/owner.json
```

Several owners: `{"owner": ["linards", "friend"]}`. Names are not case-sensitive.

Rebuild the owner cheat sheet after changing `public/cheatsheet.json`:

```bash
python3 tools/make_cheatsheet.py
```

---

## 8. Checking the server from the command line (API)

| Command | What it does |
|---|---|
| `curl -s http://127.0.0.1:8080/api/health` | Is the server alive? Answers `{"ok":true,"games":N}` |
| `curl -s http://127.0.0.1:8080/api/meta` | Game metadata: card effects, shop items, settings |
| `curl -s http://127.0.0.1:8080/api/push/key` | Public push key (if this works, push notifications are set up) |
| `curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" http://127.0.0.1:8080/` | Status code and load time of the main page |
| `curl -s https://<your-name>.ts.net/api/health` | Same health check, but through the public internet address |
| `curl -s http://127.0.0.1:8080/api/health \| python3 -m json.tool` | Health check, nicely formatted |

**Windows PowerShell:**

```powershell
Invoke-RestMethod http://127.0.0.1:8080/api/health
```

---

## 9. Pages in the app

Add these to the end of the game address, e.g. `https://<your-name>.ts.net/#/owner`.

| Address | What opens |
|---|---|
| `/` | Start screen |
| `#/create` | Create a new game |
| `#/join` | Join a game |
| `#/join/ABCDE` | Join the game with code `ABCDE` (this is the invite link) |
| `#/g/...` | The game screen |
| `#/me` | Your account, collection and achievements |
| `#/u/...` | Someone else's profile |
| `#/people` | List of players |
| `#/owner` | Owner console (owner accounts only) |

---

## 10. Tests

| Command | What it does |
|---|---|
| `python3 -m unittest discover -s tests -v` | Run every test (rules, cheating protection, HTTP, live updates) |
| `python3 -m unittest discover -s tests` | Same, shorter output |
| `python3 -m unittest tests.test_core -v` | Only core rules tests |
| `python3 -m unittest tests.test_flow -v` | Only full-game flow tests |
| `python3 -m unittest tests.test_http -v` | Only the web server tests |
| `python3 -m unittest tests.test_accounts -v` | Only account / achievement tests |
| `python3 -m unittest tests.test_push -v` | Only push notification tests |
| `python3 -m unittest tests.test_flow.<ClassName>.<test_name>` | One single test |

Run the tests before pushing big changes. `OK` at the end means everything passed.

---

## 11. Developer tools (`tools/`)

| Command | What it does |
|---|---|
| `python3 tools/build_i18n.py` | Builds the translation files (`public/i18n/*.js`) and reports missing or broken translations |
| `python3 tools/extract_errors.py` | Collects every server error message so it can be translated |
| `python3 tools/make_cheatsheet.py` | Rebuilds `docs/OWNER-CHEATSHEET.md` from `public/cheatsheet.json` |
| `python3 tools/seed_demo.py http://localhost:8080` | Creates demo games on a running server, for trying out the UI |
| `python3 tools/build_cities.py` | Rebuilds the city list (`server/geodata/cities.json`) |
| `python3 tools/build_geodata.py` | Rebuilds municipality borders from the raw files in `tools/raw` |
| `python3 tools/fetch_fonts.py` | Downloads the fonts into `public/vendor/fonts` (needs internet) |
| `python3 tools/make_icons.py` | Redraws the app icons |
| `python3 tools/make_logo.py` | Redraws the logo (`public/icon.svg` + PNG icons) |
| `python3 tools/make_theme_art.py` | Regenerates the theme background pictures |
| `python3 tools/prepare_art.py <theme>=<image>` | Cuts a character out of a picture for a theme. Needs `pip install rembg pillow` first |

---

## 12. Git commands for this project

| Command | What it does |
|---|---|
| `git status` | What changed and which branch you are on |
| `git diff` | Exactly what changed in the files |
| `git add -A && git commit -m "message"` | Save all changes as a commit |
| `git push origin delux` | Upload your commits to GitHub (`delux` branch) |
| `git pull` | Download and merge the newest commits |
| `git log --oneline --graph -15` | Recent history as a small tree |
| `git restore <file>` | Undo uncommitted changes to one file |
| `git show <commit>` | What a commit changed |
| `git branch` | List branches, `*` marks the current one |
| `git switch <branch>` | Change branch |

---

## 13. Quick fixes

| Problem | Commands |
|---|---|
| Game doesn't open at all | `systemctl status jetlag --no-pager`, then `sudo systemctl restart jetlag` |
| `Address already in use` | `sudo ss -ltnp \| grep 8080` shows who uses the port, `pkill -f "server/app.py"` kills an old copy, then restart the service |
| Server running but frozen | `sudo systemctl restart jetlag` and `journalctl -u jetlag -n 50 --no-pager` |
| Something broke after an update | `git log --oneline -5`, then `git checkout <older-commit>` and `sudo systemctl restart jetlag` to go back |
| `games.json` broken | Stop the service, restore a backup (section 6), start again |
| Phones get no notifications | Check `curl -s http://127.0.0.1:8080/api/push/key`, check `JETLAG_PUSH` is not `off`, the page must be `https://` |
| Pi disk full | `df -h` shows free space, `du -sh ~/jetlag-data/*` finds what is big, `sudo journalctl --vacuum-size=100M` shrinks old logs |
