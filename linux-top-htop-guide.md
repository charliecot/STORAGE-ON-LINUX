# Linux Process Monitoring: `top` and `htop`

Beginner-to-advanced system administration reference for Ubuntu, Debian, RHEL, Fedora, Rocky Linux and AlmaLinux.

## 1. Fundamental concepts

A program is executable code; a process is a running instance of a program. A thread is a unit of execution within a process. Linux assigns processes identifiers (PIDs); PPID identifies the parent process. The kernel schedules runnable threads on logical CPUs.

`top` and `htop` repeatedly sample system and process statistics. Unlike `ps`, which normally produces a snapshot, these tools provide a changing view. Neither is a historical monitoring database.

| Feature | top | htop |
|---|---|---|
| Availability | Usually preinstalled | Often installed separately |
| Interface | Text-based, configurable | Interactive meters and selectable rows |
| Process tree | Yes | Yes |
| Batch reports | Yes | Normally no |
| Mouse support | Version-dependent | Commonly supported |
| Best use | Servers, scripts and quick diagnosis | Interactive investigation |

## 2. Installation and help

Ubuntu/Debian:
```bash
sudo apt update
sudo apt install procps htop
```
Fedora:
```bash
sudo dnf install procps-ng htop
```
RHEL/AlmaLinux/Rocky Linux:
```bash
sudo dnf install procps-ng
sudo dnf install htop
```
If htop is unavailable, check approved repositories. EPEL may be required on Enterprise Linux; on AlmaLinux/Rocky, `sudo dnf install epel-release` is commonly used where available. RHEL repository setup differs by release and subscription.

```bash
command -v top htop
top -V
htop --version
top -h
htop --help
man top
man htop
```
In a manual page, press `/` to search, `n` for next match and `q` to exit. These keys belong to the pager, not necessarily the monitoring application.

## 3. Understanding top output

```bash
top
```
Illustrative output (not actual measurements):
```text
top - 10:30:00 up 2 days,  3:12,  2 users, load average: 0.42, 0.61, 0.55
Tasks: 180 total, 1 running, 178 sleeping, 0 stopped, 1 zombie
%Cpu(s): 5.0 us, 2.0 sy, 0.0 ni, 92.0 id, 1.0 wa, 0.0 hi, 0.0 si, 0.0 st
MiB Mem :  8192 total, 1024 free, 4096 used, 3072 buff/cache
MiB Swap:  2048 total, 2048 free, 0 used. 3500 avail Mem
  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
 2345 alice     20   0  950000 120000  22000 S  12.0  1.4   0:42.00 python
```

### Load average

The three numbers describe approximately the last 1, 5 and 15 minutes. Linux load includes runnable tasks and tasks in uninterruptible sleep, often waiting for I/O. It is not a CPU percentage. On a two-logical-CPU system a sustained load of 2 can indicate full CPU utilization if the work is CPU-bound; a high load with idle CPUs may instead indicate blocked I/O.

```bash
nproc
uptime
cat /proc/loadavg
```

### CPU fields

| Field | Meaning |
|---|---|
| us | Normal user-space computation |
| sy | Kernel computation |
| ni | User-space work with adjusted nice values |
| id | Idle CPU time |
| wa | I/O wait accounting; investigate storage if persistently high |
| hi | Hardware interrupt handling |
| si | Software interrupt handling |
| st | CPU time taken by the hypervisor from a virtual machine |

A process may exceed 100% CPU in the usual per-core accounting mode when it uses multiple cores. System CPU percentages and individual process percentages are not necessarily normalized the same way.

### Memory fields

| Field | Meaning |
|---|---|
| total | RAM visible to Linux |
| free | Currently unused RAM |
| used | Used memory as calculated by the installed version |
| buff/cache | Kernel buffers and caches, some reclaimable |
| avail Mem | Estimated RAM available for new work without swapping |
| swap | Disk-backed or other configured swap capacity |

Low free RAM alone is not a problem. Examine available memory and sustained swapping. Memory accounting formulas vary between procps versions.

### Process columns

| Column | Interpretation |
|---|---|
| PID / PPID | Process / parent identifier |
| USER | Effective owner |
| PR | Scheduling priority representation |
| NI | Nice value, normally -20 through 19 |
| VIRT | Virtual address-space size, not actual RAM use |
| RES | Resident physical memory |
| SHR | Resident memory potentially shared with other processes |
| S | Task state |
| %CPU | Recent CPU consumption |
| %MEM | Resident memory relative to system RAM |
| TIME+ | Accumulated CPU time |
| COMMAND | Program name or command line |

RES can include shared pages; adding RES across processes can double-count memory. PSS provides proportional accounting where supported.

| State | Meaning |
|---|---|
| R | Running or runnable |
| S | Interruptible sleep |
| D | Uninterruptible sleep, often I/O |
| T / t | Stopped / tracing stop |
| Z | Zombie: exited, parent has not collected status |
| I | Idle kernel thread where reported |

A zombie is already dead; SIGKILL cannot remove it. Investigate its parent.

## 4. top command-line options

Options differ across releases. Check `top -h` on your machine. These are common Linux procps-ng options, including some newer ones.

| Option | Purpose | Example |
|---|---|---|
| -b | Noninteractive batch output | `top -b` |
| -n N | Limit refresh iterations | `top -b -n 3` |
| -d N | Refresh interval in seconds | `top -d 2` |
| -p PID[,PID] | Monitor selected PIDs | `top -p 1234,5678` |
| -u USER | Select effective user | `top -u alice` |
| -U USER | Match any relevant user ID | `top -U alice` |
| -H | Show threads | `top -H` |
| -c | Toggle startup command-name/full-command display | `top -c` |
| -i | Toggle idle task visibility | `top -i` |
| -S | Toggle cumulative CPU time | `top -S` |
| -s | Secure mode, restrict selected interactive operations | `top -s` |
| -o FIELD | Choose sorting field | `top -o %MEM` |
| -O | Print available sort fields | `top -O` |
| -w N | Set output width | `top -b -w 160 -n 1` |
| -E UNIT | Summary memory units | `top -E g` |
| -e UNIT | Task memory units | `top -e m` |
| -1 | Toggle individual CPU display at startup | `top -1` |
| -A | Start without normal saved user configuration (where supported) | `top -A` |
| -V | Version | `top -V` |
| -h | Help | `top -h` |

Units commonly include k, m, g, t and p; summary units may also allow e. Toggle options can depend on previously saved settings. Sort prefixes `+` and `-` explicitly select high-to-low and low-to-high respectively on procps-ng.

```bash
top -o +%CPU
top -o +%MEM
top -H -p 1234
top -b -n 1 > process-report.txt
top -b -d 5 -n 12 > monitoring.log
```
The last example collects 12 samples, about 55 seconds between first and last samples. The first sample may reflect a different measurement interval than subsequent samples. Batch output is intended for people; for robust automation use structured tools or `/proc` rather than assuming fixed columns.

## 5. top interactive shortcuts

Press these keys while top is running, without typing a shell command. Uppercase letters require Shift and differ from lowercase letters.

| Key | Action |
|---|---|
| h or ? | Open interactive help |
| q | Exit |
| Enter or Space | Refresh immediately |
| P | Sort on CPU usage |
| M | Sort on memory usage |
| T | Sort on accumulated CPU time |
| N | Sort on PID |
| R | Reverse sort direction |
| 1 | Toggle separate CPU statistics |
| l | Toggle load/uptime heading |
| t | Cycle task and CPU summary presentation |
| m | Cycle memory summary presentation |
| E / e | Cycle summary / task memory units |
| c | Switch command name and arguments |
| H | Toggle thread display |
| i | Hide/show idle tasks |
| V | Forest/tree presentation |
| f | Select and arrange fields |
| u / U | Filter by user |
| o / O | Add filters, case-insensitive / case-sensitive |
| Ctrl+O | Inspect active filters |
| = | Clear applicable display restrictions |
| L | Locate text |
| & | Find next occurrence |
| d or s | Adjust refresh delay |
| n or # | Limit displayed tasks |
| k | Send a signal to a PID |
| r | Change nice value |
| z | Toggle colors |
| Z | Color configuration |
| x / y | Highlight sort column / running tasks |
| b | Change highlighting style |
| W | Save configuration |
| A | Toggle multiple display groups |
| a / w | Move among groups in alternate-display mode |
| g | Choose display group |
| Up/Down, PgUp/PgDn | Navigate displayed rows |
| Left/Right | Navigate fields horizontally |
| Home/End | Navigate to boundaries |
| Ctrl+L | Redraw screen |

Some controls require recent procps versions or a particular display mode. Use `h` to see what your installation supports.

Example filter: press `o`, enter `COMMAND=python`, then Enter. Use `=` to remove restrictions. Filter syntax also supports comparison operators; see interactive help for field names and numeric semantics.

## 6. htop command-line options

```bash
htop
```
The upper meters summarize CPU, RAM, swap, load and tasks. The lower table lets you select individual processes using arrow keys or the mouse. Meter colors depend on your chosen theme; consult F1 and F2 rather than assuming universal color meanings.

| Option | Purpose | Example |
|---|---|---|
| -d, --delay=N | Delay in tenths of a second | `htop -d 20` (2 seconds) |
| -p, --pid=LIST | Show selected PIDs | `htop -p 1234,5678` |
| -u, --user=USER | Restrict to user | `htop -u alice` |
| -s, --sort-key=FIELD | Select sorting column | `htop -s PERCENT_CPU` |
| -s help | List sorting keys | `htop -s help` |
| -t, --tree | Start in tree view | `htop -t` |
| -F, --filter=TEXT | Initial command filter | `htop -F python` |
| -C, --no-color | Monochrome mode | `htop -C` |
| -M, --no-mouse | Disable mouse input | `htop -M` |
| -H, --highlight-changes[=N] | Highlight new/old processes | `htop -H` |
| -U, --no-unicode | Avoid Unicode drawing | `htop -U` |
| --readonly | Disable process-changing actions | `htop --readonly` |
| -h, --help | Help | `htop -h` |
| -V, --version | Version | `htop -V` |

Advanced or build-specific switches may be absent; verify with `htop --help`. Notice that `top -H` shows threads, while `htop -H` has a different meaning.

## 7. htop keyboard shortcuts

| Key | Action |
|---|---|
| F1 / h / ? | Help |
| F2 / S | Setup (meters, display, fields, colors) |
| F3 / / | Find a process by text |
| F4 / backslash | Filter process list |
| F5 / t | Process tree |
| F6 | Sorting menu in list mode; tree-mode behavior differs |
| F7 | Decrease nice value (raise scheduling preference, permission required) |
| F8 | Increase nice value (lower scheduling preference) |
| F9 / k | Signal selected/tagged processes |
| F10 / q | Quit |
| P | CPU sorting |
| M | Memory sorting |
| T | CPU-time sorting |
| I | Invert sort order |
| H | Hide/show user threads |
| K | Hide/show kernel threads |
| u | User selection |
| Space | Tag or untag a process |
| U | Clear all tags |
| c | Tag selected process and descendants |
| a | CPU affinity menu where supported |
| l | Open-file view (requires lsof) |
| s | System-call tracing (requires strace and permissions) |
| e | View process environment (permissions apply) |
| w | View full command line |
| + / - | Expand/collapse selected tree branch |
| Up/Down | Select rows |
| PgUp/PgDn | Move through pages |
| Home/End | First/last process |
| Ctrl+A / Ctrl+E | Beginning/end of horizontally scrollable line |
| Ctrl+L | Refresh/redraw |
| Esc | Cancel a menu, search or filter as appropriate |

Be careful with tagged processes: signaling or renicing can affect multiple tasks. Environment variables and command arguments can contain secrets; avoid sharing them in screenshots or reports.

Install optional investigation tools:
```bash
sudo apt install lsof strace   # Debian/Ubuntu
sudo dnf install lsof strace   # Red Hat family
```

## 8. Ctrl shortcuts and terminal behavior

`Ctrl` means hold the Control key while pressing another key. The notation `^C` normally means Ctrl+C, not the literal characters caret and C.

| Combination | Typical behavior |
|---|---|
| Ctrl+C | Interrupt foreground application (SIGINT); normally exits monitor |
| Ctrl+Z | Suspend foreground job (SIGTSTP) if supported |
| Ctrl+L | Redraw monitor; clears/redraws shell prompt in Bash |
| Ctrl+S | Pause terminal output if XON/XOFF flow control is enabled |
| Ctrl+Q | Resume output after Ctrl+S if flow control is enabled |
| Ctrl+D | EOF at an empty shell prompt, often logs out; not a universal monitor shortcut |
| Ctrl+A / Ctrl+E | htop horizontal navigation; Bash command-line beginning/end |
| Ctrl+O | top filter inspection; Bash has a different binding |
| Ctrl+R | Search command history in Bash; not a universal monitor action |
| Ctrl+U / Ctrl+K | Bash editing: remove text before/after cursor |
| Ctrl+W | Bash editing: erase preceding word |
| Ctrl+Shift+C/V | Copy/paste in many graphical Linux terminals; terminal-dependent |

Prefer `q` for a clean exit. Ctrl+C usually interrupts the monitor itself, not the process you have highlighted. Ctrl+Z does not terminate the monitor.

```bash
# After suspending a monitor with Ctrl+Z:
jobs
fg
# Return to the monitor, then press q.

# Inspect terminal flow control:
stty -a
# Optional: turn off software output flow control in this terminal:
stty -ixon
# Restore it:
stty ixon
```
In Windows Terminal, WSL, VS Code and SSH sessions some key combinations may be intercepted by the host terminal. Use the letter alternatives to F-keys where provided. In WSL these monitors primarily show Linux-side processes, not all Windows processes.

## 9. Process management, signals and priorities

Before signaling anything, verify the PID, owner, command and service. PIDs can be reused.
```bash
ps -p 1234 -o pid,ppid,user,stat,ni,etime,args
kill -TERM 1234
# Only if necessary and after checking again:
kill -KILL 1234
```
| Signal | Number on typical Linux systems | Effect |
|---|---:|---|
| SIGTERM | 15 | Request orderly termination |
| SIGKILL | 9 | Force termination, no application cleanup |
| SIGINT | 2 | Interrupt |
| SIGHUP | 1 | Application-dependent; sometimes reload |
| SIGSTOP | 19 on common architectures | Suspend |
| SIGCONT | 18 on common architectures | Resume |

Prefer signal names, since some numbers vary by architecture. SIGKILL cannot immediately resolve every D-state task. For systemd services prefer `systemctl stop SERVICE` or `systemctl restart SERVICE` when appropriate, rather than killing random worker PIDs.

In top press `k`, enter PID and signal. In htop select the process, press F9, choose SIGTERM and confirm. Ordinary users can generally signal their own processes; root has broader authority. Avoid casually killing PID 1, SSH sessions or database workers.

### Nice values

A lower nice value means greater scheduling preference for normal time-sharing tasks. A higher nice value means less preference. It is not a hard CPU limit.
```bash
nice -n 10 python worker.py
renice -n 10 -p 1234
sudo renice -n -5 -p 1234
```
Use `r` in top or F7/F8 in htop. Raising scheduling preference usually requires additional privileges. For resource limits use cgroups/systemd settings rather than nice alone.

## 10. Practical troubleshooting

### High CPU
```bash
top -o +%CPU
ps -eo pid,ppid,user,%cpu,%mem,args --sort=-%cpu | head -n 15
```
Press `1` in top for individual CPUs, `H` for threads. Check whether the process is performing expected work. For a specific process: `top -H -p 1234`.

### High memory
```bash
top -o +%MEM
free -h
vmstat 1 5
ps -eo pid,user,rss,vsz,args --sort=-rss | head -n 15
```
Look for declining available RAM, growing RES and sustained swap-in/swap-out (`si`, `so` in vmstat). A single high memory snapshot does not establish a leak.

### High load but low CPU use
```bash
uptime
vmstat 1 5
ps -eo pid,stat,wchan:24,comm | awk 'NR==1 || $2 ~ /^D/'
iostat -xz 1 5
```
`iostat` is supplied by `sysstat` (`sudo apt install sysstat` or `sudo dnf install sysstat`). Inspect storage waits, blocked tasks and latency. High I/O wait is a clue, not proof of disk failure.

### Investigate Nginx, Django/Gunicorn, Node.js and databases
```bash
pgrep -a nginx
pgrep -af gunicorn
pgrep -a node
pgrep -a mariadbd
systemctl status nginx
journalctl -u nginx -n 50 --no-pager
```
Substitute a verified PID into `top -p PID` or `htop -p PID`. Only use the service commands where systemd and the named service are installed.

### Investigate open files and connections
```bash
sudo lsof -p 1234
sudo ss -tulpn
sudo strace -p 1234
```
Ctrl+C detaches a normally attached strace session. Tracing may slow the target and expose sensitive data; use only on authorized systems. Permissions, ptrace restrictions and containers can limit visibility.

### Find zombies
```bash
ps -eo pid,ppid,stat,comm | awk 'NR==1 || $3 ~ /^Z/'
```
Inspect the parent and its service logs; resolve the parent reaping issue rather than attempting to kill the zombie.

### Capture evidence during a performance incident
```bash
umask 077
report="top-$(date +%Y%m%d-%H%M%S).log"
top -b -w 160 -d 2 -n 10 > "$report"
sha256sum "$report"
```
Hashing can help detect later changes when the reference digest is protected. It does not prove the report was accurate or authentic at capture time. Protect reports because command lines may expose credentials.

## 11. Configuration and customization

In top press `f` to choose columns, `Z` for colors and `W` to save. Common modern path: `~/.config/procps/toprc` (or under `$XDG_CONFIG_HOME`); older versions may use `~/.toprc`. A renamed executable or distribution configuration may change the path.

In htop press F2, configure meters, display options, colors and columns, then quit cleanly with F10 or q. Usually settings are stored in `~/.config/htop/htoprc` or under `$XDG_CONFIG_HOME`. Prefer the application setup screen to manual editing.

```bash
ls -la "${XDG_CONFIG_HOME:-$HOME/.config}/procps/"
ls -la "${XDG_CONFIG_HOME:-$HOME/.config}/htop/"
```
Some files do not exist until settings are saved. Back up existing configuration before resetting or changing it.

## 12. Related monitoring tools

| Tool | What it answers |
|---|---|
| ps | Which processes exist right now? |
| pstree | How are processes related? |
| free -h | How much memory is available? |
| uptime | How busy has the system been? |
| vmstat | CPU, memory, swap and system activity? |
| iostat | Block-device activity and latency? |
| pidstat | Per-process resource activity over time? |
| ss | Which sockets and listening ports exist? |
| lsof | Which files/sockets does a process have open? |
| df -h | How full are mounted filesystems? |
| du -sh PATH | How much storage does a directory occupy? |
| systemd-cgtop | Resource consumption by control group? |
| docker stats | Container resource consumption? |
| kubectl top pods -A | Kubernetes pod metrics, if Metrics Server or equivalent is available? |

Inside a container or WSL instance, namespace visibility and memory/CPU accounting may differ from the physical host. Use container or Kubernetes metrics to confirm actual resource limits and usage.

## 13. Safe practice exercise

Open two terminals. In terminal 1 run:
```bash
sleep 300 &
lab_pid=$!
echo "$lab_pid"
```
In terminal 2 run `top -p PID` or `htop -p PID`, substituting the displayed number. Observe state S, inspect its command, and try sorting and changing the refresh interval. Then exit the monitor with q. In terminal 1:
```bash
kill -STOP "$lab_pid"
ps -p "$lab_pid" -o pid,stat,comm
kill -CONT "$lab_pid"
kill -TERM "$lab_pid"
wait "$lab_pid" 2>/dev/null
```
The lab uses your own disposable process rather than a production service.

## 14. Quick reference

| Task | top | htop |
|---|---|---|
| Help | h / ? | F1 |
| Quit | q | F10 / q |
| CPU sort | P | P |
| Memory sort | M | M |
| Tree | V | F5 |
| Find | L | F3 |
| Filter | o | F4 |
| Send signal | k | F9 |
| Nice | r | F7/F8 |
| Customize | f / Z | F2 |
| Save report | `top -b -n 1` | Use top or ps instead |
| Redraw | Ctrl+L | Ctrl+L |

Remember: `top` refresh delay is measured in seconds; `htop -d` uses tenths of a second. Both are monitoring tools, not replacements for logs or historical metrics.

## 15. References and version notes

- [procps-ng top manual](https://manpages.debian.org/trixie/procps/top.1.en.html)
- [htop manual](https://man7.org/linux/man-pages/man1/htop.1.html)
- [htop project](https://github.com/htop-dev/htop)
- Local manuals: `man top`, `man htop`, `man ps`, `man kill`, `man nice`, `man renice`, `man stty`.

This guide targets common Linux implementations, not BSD/macOS versions. It covers commonly useful options and shortcuts, plus selected advanced controls; it is not an exhaustive list for every release. The local manual and built-in help are authoritative for the installed build.
