# OverTheWire: Bandit Wargame - Credentials & Personal Linux Notes

## Level Passwords

| Level | Password / Key |
| :--- | :--- |
| **Level 1** | `6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR` |
| **Level 2** | `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB` |
| **Level 3** | `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME` |
| **Level 4** | `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq` |
| **Level 5** | `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG` |
| **Level 6** | `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW` |
| **Level 7** | `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3` |
| **Level 8** | `VR1ljMayciFxbnUokuQmJFw6QC9VKtub` |
| **Level 9** | `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl` |
| **Level 10** | `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG` |
| **Level 11** | `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro` |
| **Level 12** | `GROozWPO8QyN0mGrjUkID0WCYkZiQxrN` |
| **Level 13** | `qQYQiHOBPR8zR61qxYqX45quvihF2uzk` |
| **Level 14** | `aaWecNkG4FhxJQxz07uiwzVP6bJiYS65` |
| **Level 15** | `pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7` |
| **Level 16** | `kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V` |
| **Level 17** | `pWXMAZoxGC8JmDMfmT5MGEsobMM3vnj2` |
| **Level 18** | `OQxXZjELndr90zuhOTDYBEomI0SZITXI` |
| **Level 19** | `KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI` |
| **Level 20** | `4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA` |

---

## Linux Commands & Technical Concepts

### File Management & Utilities
* **File Measurement:** File sizes are measured in bytes (or using `c` for bytes/characters in commands like `find`).
* **`file` Command:** Use `file -b <filename>` to inspect and determine an unknown file's type.
* **`uniq` Command:** Compares adjacent lines only. To remove duplicates effectively,  you have to sort the file first (`sort file.txt | uniq`)
* **File Types:** In long listings (`ls -l`), the first character indicates:
  * `-` : Regular file
  * `d` : Directory
  * `l` : Symbolic link

---

### Redirection & Pipelines
* **Standard File Descriptors:**
  * `0`: Standard Input (`stdin`)
  * `1`: Standard Output (`stdout`)
  * `2`: Standard Error (`stderr`)
* **Pipes:**
  * `|` : Redirects `stdout` of the preceding command to `stdin` of the next.
  * `|&` : Redirects **both** `stdout` and `stderr` to `stdin` of the next command (equivalent to `2>&1 |`).
* **Redirection Operators:**
  * `>` : Overwrites destination file with `stdout`.
  * `>>` : Appends `stdout` to destination file.
  * `2>&1` : Redirects `stderr` (2) to the current location of `stdout` (1).
* **Dash (`-`) Filename Convention:** Indicates reading from `stdin` or writing to `stdout` for commands expecting a file path argument.

---

### Networking & SSH
* **SSH Key Authentication:** Requires a Key Pair:
  * **Public Key:** Placed on the remote server (`~/.ssh/authorized_keys`).
  * **Private Key:** Maintained securely on the local machine.
  * *Note:* SSH private keys require strict permission settings (e.g., `chmod 600 id_rsa`).
* **Non-Interactive SSH Execution:** Execute remote commands directly without launching an interactive shell (`ssh user@host "command_to_run"`)
* **Localhost & Loopback:** Addresses in the `127.x.x.x` subnet (e.g., `127.0.0.1`) route to the local host machine.
* **Protocols:**
  * **TCP:** Connection-oriented, reliable transmission protocol.
  * **UDP:** Connectionless, unreliable protocol.
* **File Transfer:** Use `scp` to copy files securely between network hosts.
* **Diagnostic Streams:** Tools like `netcat` (`nc`) write status/diagnostic messages to `stderr`.

---

### Permissions & Execution
* **Permission Notation (`chmod xxx`):** Triplet format representing User (owner), Group, and Others.
* **Setuid Bit (`s`):** When set on an executable, users run the program with the file owner's privileges. Requires execution (`x`) permissions to be effective.
* **Program Execution:** Execute binaries via their relative path (e.g. `./program`) or absolute path.

---

### Job Control & Process Management
* **Daemon:** A background process operating independently without an active user interface.
* **Terminal Multiplexer:** Use `tmux` for managing multiple persistent terminal sessions (`Ctrl+b` prefix).
* **Background Execution (`&`):** Append `&` to run commands in the background without blocking `stdin`.
* **Job Control Commands:**
  * `jobs` : Lists active foreground and background tasks.
  * `Ctrl + Z` : Suspends the current foreground process.
  * `bg` : Resumes a suspended process in the background.
  * `fg` : Brings a background job to the foreground.
