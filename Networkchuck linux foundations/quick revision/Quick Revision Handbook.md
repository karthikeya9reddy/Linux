**Revision edition • 29 November 2026**

Goal: revise Linux quickly, strengthen IT cybersecurity fundamentals through practical labs, and prepare for CompTIA Security+ in Australia. Use your Parrot OS VM as the practice environment. Read a section, close the notes, run commands from memory, and record mistakes. Keep OT/ICS for later.

## Learning progress

- [x] NetworkChuck Linux for Hackers — all 10 videos watched

- [x] Google Cybersecurity Professional Certificate — earned

- [ ] Revise Linux and Google course content through hands-on practice

- [ ] Build networking, detection, incident response and automation labs

- [ ] Prepare for Security+; exam not yet taken

**Evidence key:** Completed = personally reported hands-on work; Revise = command or topic to practise, not a claim that you performed every example. Video 4 is condensed directly from your supplied notes; other sections are reconstructed from retrieved conversations and the course order, not complete transcripts.

## Video 1 — Linux foundations

| Concept / command | Remember |
| - | - |
| Linux kernel / distribution | Kernel manages hardware; distro bundles tools and packages |
| Terminal / shell | Terminal hosts the shell; Bash interprets commands |
| `whoami` / `pwd` / `ls` | Current user / directory / contents |
| `cd DIR` / `clear` | Move directory / clear screen |
| `command [options] [arguments]` | Typical command structure |

**Completed:** Installed Ubuntu and Parrot Security OS in VirtualBox on Windows; navigated the terminal. **Revise:** Use a non-root shell; take a VM snapshot before risky changes.

## Video 2 — Filesystem and navigation

| Command / flag | Purpose |
| - | - |
| `pwd`, `ls`, `ls -al` | Current path; list; all entries including hidden, long format |
| `cd DIR`, `cd ..`, `cd /`, `cd ~` | Change directory; parent; root; home |
| `clear` / Ctrl+L | Clear terminal |
| `cat FILE` | Display contents |
| `cp SRC DEST`, `mv SRC DEST` | Copy / move or rename |
| `rm FILE` | Remove file; verify path first |
| `which CMD` | Find executable on PATH |
| `whoami`, `sudo CMD`, `sudo adduser USER` | Identity; authorized elevation; create user |

| Path | Purpose |
| - | - |
| `/`, `/home`, `/root` | Filesystem root; user homes; root's home |
| `/bin`, `/sbin`, `/usr/bin` | Commands; administration commands; installed executables (may be symlinked) |
| `/etc`, `/var`, `/tmp` | Configuration; variable data/logs; temporary files |
| `/dev`, `/boot` | Device files; boot files |
| `/mnt`, `/media`, `/usr` | Mount points; removable media; installed programs/data |

**Remember:** Absolute paths start at `/`; relative paths start at current directory. Linux exposes many resources as files; access depends on permissions. `/` is not `/root`.

**Completed:** Practised navigation and permissions; copied `/usr/bin/ls` to `/bin/kart` with elevated privileges, used the custom command, then removed the copy. Avoid modifying system directories outside your own lab.

## Video 3 — Help and system discovery

| Command | Purpose |
| - | - |
| `CMD --help`, `CMD -h` | Quick options (not universal) |
| `man CMD`, `apropos KEYWORD` | Manual / search manual descriptions |
| `q` | Exit manual/pager |
| `hostname`, `uname`, `uname -a` | Hostname / kernel / extended system details |
| `who`, `whoami`, `id` | Logged-in users / effective user / UID and groups |
| `ps`, `env` | Processes / environment variables |
| `ip addr`, `ifconfig` | Network interfaces and IPs (ifconfig is legacy) |
| `ss`, `netstat` | Sockets (netstat is legacy) |
| `lsblk`, `lsusb`, `lsof` | Block devices / USB / open files |

**Remember:** `$` commonly indicates non-root; `#` root; prompts are customizable. Use `whoami` or `id` to confirm. Help workflow: `--help` → `man` → `apropos` if command unknown.

**Completed:** Practised help commands including `hostname --help`, `man` and `apropos`; checked VM IP addresses.

## Video 4 — Users, groups and sudo

| Command | Purpose |
| - | - |
| `whoami`, `id` | Identity, UID/GID and groups |
| `sudo adduser thor` | Interactive account creation |
| `sudo useradd ironman` | Lower-level account creation |
| `useradd -h`, `usermod -h` | Help/options |
| `sudo useradd -m hulk` | Create account and home directory |
| `passwd`, `sudo passwd ironman` | Change own / another user's password |
| `sudo usermod --shell /bin/bash ironman` | Set default shell |
| `sudo usermod -l tony_stark ironman` | Rename login; does not rename home automatically |
| `su - ironman`, `su -` | Switch to login shell of user / root |
| `sudo su -`, `exit` / Ctrl+D | Enter root shell / return; prefer per-command sudo |
| `sudo CMD`, `sudo visudo` | Authorized elevated command / syntax-checked sudoers edit |

| Group command | Purpose |
| - | - |
| `groups`, `groups USER` | Show memberships |
| `sudo groupadd GROUP` | Create group |
| `sudo usermod -g GROUP USER` | Change primary group |
| `sudo usermod -aG GROUP USER` | Append supplementary group; retain existing memberships |
| `sudo gpasswd -d USER GROUP` | Remove supplementary membership |
| `sudo userdel USER` | Delete account; home normally remains |
| `sudo userdel -r USER` | Also remove home/mail spool; verify first (extra reference) |
| `sudo groupdel GROUP` | Delete group, not its users |

| File / command | Contains |
| - | - |
| `cat /etc/passwd` | User: x: UID: GID: info: home: shell |
| `/etc/shadow` | Restricted password hashes and aging information; `sudo cat /etc/shadow` only in your lab; never share output |
| `cat /etc/group` | Group information/members |
| `/etc/sudoers` | Sudo authorization rules; edit with `sudo visudo` |
| `cd /home` / `ls -al` | Inspect homes and hidden configuration files |

**Remember:** `-m` creates home; `-l` changes login name; `-g` primary group; `-G` replaces supplementary memberships unless paired with `-a` (append). `adduser` often creates home and personal group by default; `useradd` defaults vary. Group changes may require fresh login. `x` in passwd points to separate password info; root UID is 0. Sudo policy can restrict users and commands; sudo group access depends on configuration. Least privilege: only permissions required. `userdel` is not group removal. Use `visudo`, not a normal edit of sudoers.

**Completed:** Earlier Parrot work confirms account creation and sudo practice. The named example accounts in the source are video demonstrations, not verified personal exercises. **Revise:** Create a temporary lab user/group, set password, append/remove group, verify via `id`, then clean up.

## Video 5 — Package management

| Command | Purpose |
| - | - |
| `sudo apt update` / `sudo apt upgrade` | Refresh index / upgrade installed packages |
| `sudo apt install PKG` | Install with dependencies |
| `sudo apt remove PKG` / `sudo apt purge PKG` | Remove package / also packaged config |
| `sudo apt autoremove` | Remove unneeded automatic dependencies |
| `apt list --installed`, `apt search TERM`, `apt show PKG` | Inventory / search / details |
| `sudo dpkg -i FILE.deb` | Install local Debian package |
| `sudo apt --fix-broken install` | Repair dependency issues |
| `git clone URL` | Copy repository |
| `python3 -m pip install -r requirements.txt` | Install Python dependencies; prefer virtual environment |
| `snap install PKG`, `gem install GEM` | Snap / Ruby packages (if available) |

**Remember:** apt resolves dependencies; dpkg operates on Debian packages. Purge does not guarantee removal of user files. Verify repositories, signatures and source before installing. **Completed:** Updated Parrot; practised apt/dpkg, installed and purged Discord; checked Wireshark and tcpdump (already installed).

## Video 6 — Services and daemons

| Command | Purpose |
| - | - |
| `systemctl status SERVICE` | Check service state |
| `sudo systemctl start SERVICE` / `stop` / `restart` | Control running service |
| `sudo systemctl enable SERVICE` / `disable` | Configure boot startup |
| `systemctl is-active SERVICE` / `is-enabled SERVICE` | Runtime / boot status |
| `systemctl list-units --type=service` | List loaded service units |
| `sudo service SERVICE status` | Alternative service interface |
| `journalctl -u SERVICE` | Logs for service (extra reference) |

**Remember:** A daemon runs in the background. Start ≠ enable. Unit names vary by distribution (`ssh`, `ntp`, `ntpsec`, etc.). SSH commonly TCP 22; NTP commonly UDP 123.

**Completed:** Resolved NTP unit-not-found and SSH service issues; checked service status. Started Apache2 during web lab. Disabled preset is not necessarily an error.

## Video 7 — Processes

| Command | Purpose |
| - | - |
| `ps`, `ps aux`, `ps -ef` | Process snapshots; extended listings |
| `top`, `htop` | Live resource/process view (htop may need installation) |
| `kill PID` | Request termination (SIGTERM) |
| `kill -9 PID` | Force stop (SIGKILL); last resort |
| `pkill NAME` | Signal matching processes; confirm name first |
| Ctrl+C | Interrupt foreground command |
| Ctrl+Z, `jobs`, `bg`, `fg` | Suspend / list jobs / resume background / foreground |

**Remember:** PID identifies a process; PPID identifies its parent. Program ≠ process ≠ service. Prefer graceful stop; avoid killing unrelated processes.

**Completed:** Practised inspecting and killing processes. Later used process-to-port mapping in Video 8.

## Video 8 — Web servers and networking (major practical milestone)

| Command | Purpose |
| - | - |
| `php -S 127.0.0.1:8086` | PHP test server on loopback |
| `python3 -m http.server 8085` | Python test server in current directory |
| `python3 -m http.server 8085 --bind 0.0.0.0` | Listen on all IPv4 interfaces |
| `npx http-server` | Node.js static test server; requires Node/npm |
| `sudo systemctl start apache2` | Start Apache |
| `sudo nano /etc/apache2/ports.conf` | Change Listen port; check matching site VirtualHost settings |
| `sudo apache2ctl configtest` / `sudo systemctl restart apache2` | Validate config / apply restart |
| `ss -ltnp` / `sudo ss -ltnp` | Listening TCP sockets, numeric addresses, process info (sudo for full visibility) |
| `ip addr` / `ifconfig` | Find VM IP |
| `curl http://127.0.0.1:8085` | Test response locally (extra reference) |

**Flags:** `ss -l` listening, `-t` TCP, `-n` numeric, `-p` processes. `127.0.0.1` = local host only; `0.0.0.0` = all IPv4 interfaces, not a client destination. Use actual VM IP from another device. Reachability also depends on VM network mode, firewall and routing. A LAN server is not automatically public.

**Completed lab — multi-server hosting:**

- Ran PHP, Python, Node.js and Apache web servers; used different ports to avoid conflicts.

- Mapped listening ports to processes with `ss -ltnp`; found Parrot VM IP and changed bind addresses.

- Created `index.html` with embedded video; fixed filename mismatch (`video1` vs `video1.mp4`).

- Streamed video on a phone over the same Wi-Fi; observed server request logs. Mobile data did not reach the LAN host.

- Repeated LAN hosting on Android/Termux with Python; investigated Tailscale on Ubuntu for remote connectivity (public access not confirmed).

**Security link:** Open ports = exposed services; inspect listeners, restrict bindings and stop test servers afterward. Serve only a dedicated lab folder, never sensitive files. Do not expose development servers to the internet.

## Video 9 — Terminal productivity

| Shortcut / command | Quick reference |
| - | - |
| Tab / Up / Down | Completion / browse history |
| `history` / Ctrl+R | List / reverse-search commands |
| Ctrl+A / Ctrl+E | Beginning / end of command |
| Ctrl+U / Ctrl+K | Delete to beginning / end |
| Ctrl+W | Delete previous word |
| Ctrl+L / Ctrl+C | Clear / interrupt |
| `alias ll='ls -al'` | Temporary shortcut |
| `CMD1 && CMD2` | Run second only if first succeeds |
| Pipe (`\|`) / `>` / `>>` | Pass output / overwrite / append |

**Revise:** Re-run common commands using history and completion. Check a recalled command before executing it; never store secrets in shell history. Exact original Video 9 notes were not recovered, so these are a practical Bash reference, not a verified exhaustive episode command list.

## Video 10 — Breaking, diagnosing and recovering

| Command / check | Purpose |
| - | - |
| `df -h`, `du -sh DIR` | Disk usage/free space |
| `free -h`, `top` | RAM / resource pressure |
| `systemctl --failed` | Failed systemd units |
| `journalctl -xe` | Recent journal events with explanations |
| `dmesg` | Kernel messages (may need sudo) |
| `ls -l`, `chmod`, `chown` | Inspect/fix permissions or ownership cautiously |
| VM snapshot / restore | Recover isolated practice environment |

**Remember:** Troubleshoot by observing error → checking state/logs → changing one variable → verifying → documenting. Do not run destructive commands on a real system. **Completed:** Resolved VM setup/boot issues and Linux package/service errors during earlier labs. Exact original Video 10 notes were unavailable; recovery commands are supplemental practice, not a transcript or proof of completing a destructive exercise.

## Rapid reference — permissions, network and logs

| Task | Command / rule |
| - | - |
| Inspect permissions | `ls -l` — owner/group/others, `r=4`, `w=2`, `x=1` |
| Set example file permissions | `chmod 640 FILE` — owner rw, group r, others none |
| Change owner/group | `sudo chown USER:GROUP FILE` |
| List TCP and UDP listeners | `sudo ss -ltunp` |
| Interface and route | `ip addr`, `ip route` |
| Test connectivity | `ping -c 4 HOST` (ICMP may be blocked) |
| Observe own lab traffic | `sudo tcpdump -i INTERFACE -n`; Wireshark filters e.g. `tcp.port == 8085` |
| Review logs | `journalctl -u SERVICE`; `/var/log` |
| Find process using port | `sudo ss -ltnp`, `sudo lsof -i :8085` |

## Security+ preparation bridge

| Topic | Connect to your Linux / Google course work |
| - | - |
| General security concepts | CIA triad, least privilege, authentication vs authorization, hashing vs encryption |
| Threats and mitigations | Patching, package trust, misconfiguration, weak passwords, unnecessary listeners |
| Security architecture | VM isolation, LAN vs internet, segmentation, secure protocols, attack surface |
| Security operations | Log review, SIEM/IDS basics, packet capture, incident response, access control, Python/SQL automation |
| Program management | Risk, policies, governance, evidence, recovery planning |

**Next practical work (not completed):**

- [ ] Rebuild user/group/permission lab and demonstrate least privilege.

- [ ] Capture your own HTTP and DNS traffic; identify source/destination, ports and protocol.

- [ ] Configure a local logging lab; investigate failed logins and service events.

- [ ] Practise SQL queries and Python functions for parsing logs and failed-login counts.

- [ ] Make short incident reports and document lab results for a portfolio.

- [ ] Check current official [Security+ exam objectives](https://www.comptia.org/certifications/security) and exam version before booking in Australia; use practice tests and revise weak domains. Linux is a foundation, not the entire exam.

## Add future lessons here

Copy this compact template for each new lesson or lab. Keep the notes to a few concepts, a command table and proof of work.

### Lesson / lab — [title]

Status: Not started / Practised / Confident • Date: \_\_\_\_

**Core concepts:** \_\_\_\_

| Command / flag | Purpose |
| - | - |
| `command` | \_\_\_\_ |

**Completed practical:** \_\_\_\_

**Error → fix:** \_\_\_\_

**Security+ connection:** \_\_\_\_

**Recall test:** \_\_\_\_

## Sources and scope

- Your recent Cybersecurity Roadmap and Career Degree Strategy conversations (retrieved excerpts and progress history).

- [Pasted text(20261128-160630).txt](chatgpt-library-file://libfile_7125c63ed3cc819186e8e3a70bb21cf0?fileId=file_00000000af8482119c5add3de8b15619\&mimeType=text%2Fplain) — full Video 4 notes, condensed.

- [Course lesson order](https://sabaq.danixsoft.com/courses/linux-for-beginners-networkchuck) — checked to align episode numbers. Section titles are short topic labels rather than verbatim video titles.

- Original notes for every episode were not available in full; extra reference commands are included for revision and should not be interpreted as proof of completed exercises.
