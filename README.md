# Open Source Audit Project

## Overview
A comprehensive FOSS (Free and Open Source Software) auditing toolkit designed to analyze and report on system configurations, package details, permissions, and log files with a focus on Python and open-source tools.

**Author:** SOHAM (24BAC10010)  
**Course:** Open Source Software  
**Software Focus:** Python

---

## Project Structure

### Scripts Overview

#### **script1.sh** - Python System Identity Report
Generates a comprehensive system identity report including:
- Student/Author information
- Python version detection
- Operating system details (Distro, Kernel version)
- Current user and system uptime
- Current date/time
- Python Software Foundation License attribution

**Usage:**
```bash
./script1.sh
```

#### **script2.sh** - FOSS Package Inspector
Inspects installed FOSS packages and their details:
- Checks if a specified package is installed using `dpkg`
- Displays package version, status, and description
- Provides philosophical context for various open-source tools

**Usage:**
```bash
./script2.sh
```

**Customization:**
Edit the `PACKAGE` variable to inspect different packages (e.g., `python3`, `apache2`, `git`, `vlc`)

#### **script3.sh** - Disk and Permission Auditor
Performs security and resource audits on critical system directories:
- Audits: `/etc`, `/var/log`, `/home`, `/usr/bin`, `/tmp`
- Reports directory permissions, owner, group, and disk usage
- Includes specific audit of Python configuration directory (`/etc/python3`)

**Usage:**
```bash
./script3.sh
```

**Note:** May require elevated privileges for some directories.

#### **script4.sh** - Log File Analyzer
Analyzes log files for specific keywords and generates summaries:
- Counts keyword occurrences (case-insensitive)
- Displays last 5 matching lines from the log
- Interactive file selection if no valid file provided

**Usage:**
```bash
sudo ./script4.sh /var/log/syslog "error"
```

**Arguments:**
- `$1`: Path to log file (prompts interactively if empty)
- `$2`: Keyword to search for (defaults to "error")

#### **script5.sh**
(Script description to be added)

---

## Requirements

- **OS:** Linux/Kali Linux
- **Shell:** Bash
- **Utilities:** Standard GNU utilities (`ls`, `du`, `grep`, `awk`, `dpkg`)
- **Optional:** `lsb_release` for distribution detection
- **Privileges:** Some scripts may require `sudo` access for sensitive directories

## Installation

1. Clone or download the repository
2. Make scripts executable:
```bash
chmod +x *.sh
```

## Usage Examples

### Basic System Audit
```bash
./script1.sh                           # Identity report
./script2.sh                           # Package details
./script3.sh                           # Permissions & disk audit
```

### Log Analysis
```bash
sudo ./script4.sh /var/log/syslog "warning"
sudo ./script4.sh /var/log/auth.log "failed"
```

## Files

- `script1.sh` - System Identity Report
- `script2.sh` - Package Inspector
- `script3.sh` - Disk and Permission Auditor
- `script4.sh` - Log File Analyzer
- `script5.sh` - (Additional audit script)
- `manifesto_kali.txt` - Project manifesto
- `README.md` - This file

## License

This project focuses on auditing FOSS tools covered under various open-source licenses, particularly the Python Software Foundation License and compatible GPL licenses.

## Notes

- Some scripts require elevated privileges to access protected system directories
- Log analysis scripts generate case-insensitive keyword matching
- All scripts include extensive comments for educational purposes

---

**Last Updated:** March 2026
