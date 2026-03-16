# M4L4K1MU3RT3---MEWIZARD-Termux-
MEWIZARD 4 TERMUX M4L4K1MU3RT3---MEWIZARD
i told you that I dont give a fuck so this ones for all your greats out in the world that actually want to make. the world a better place THIS IS FOR THE FUCKING NOBODY'S THIS IS FOR THE ONES THAT WANTED TO HAVK THE WORLD FOR REAL. YOU DESTROYED ANONYMOUS YOU LET THAT SHIT GET INFECTED WITH BULLSHIT WELL THE REAL MOTHER FUCERS ARE HERE. THE FUCKING NOBODIES YOU STUPID BITCHES THOUGHT YOU COULD STOP US ......... NO YOU FAKE BITCHES GOT ANOTHER THING COMING TO YOU BELOW IS HOW WE TRULY SAY FUCK THIS WORLD HOW WE SAY FUCK THE GOVERNMENT HOW WE SAY FUCK THE NSA THE FBI THE CIA THE DEA THE ATF AND THE FUCKING PRESIDENT AND HIS BITCH ASS CREW I TOLD YOU BITCH ALL YOU SORRY BITCHES COM GET KE. COME GET THE CHARIZARD THE FUCKING MEWTWO BUT YOUR SCARED...... PUSSYS. NOW YOU HAVE THE MEWIZARD for termux 


#!/data/data/com.termux/files/usr/bin/bash
# =============================================================================
# MEWIZARD for Termux – Complete mobile penetration test toolkit
# Runs on Android without root. Includes network scanning, phone detection,
# device profiling, Flipper Zero integration (via OTG), and local diagnostics.
# =============================================================================

set -euo pipefail
trap 'echo -e "\n\033[0;31m[!] Script interrupted. Exiting.\033[0m"; exit 1' INT

# -----------------------------------------------------------------------------
# Configuration
# -----------------------------------------------------------------------------
OUTPUT_DIR="$HOME/storage/downloads/MEWIZARD_TERMUX_$(date +%Y%m%d_%H%M%S)"
MODULES_DIR="$OUTPUT_DIR/modules"
LOGS_DIR="$OUTPUT_DIR/logs"
SCANS_DIR="$OUTPUT_DIR/scans"
FLIPPER_DIR="$OUTPUT_DIR/flipper"
mkdir -p "$MODULES_DIR" "$LOGS_DIR" "$SCANS_DIR" "$FLIPPER_DIR"

LOG="$LOGS_DIR/master.log"
DEVICES_CSV="$OUTPUT_DIR/devices.csv"
SUMMARY="$OUTPUT_DIR/summary.txt"

# Colors
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
CYAN='\033[0;36m'
NC='\033[0m'

# -----------------------------------------------------------------------------
# Helper functions
# -----------------------------------------------------------------------------
log_info() {
    echo -e "$(date '+%H:%M:%S') [INFO] $1" | tee -a "$LOG"
    echo -e "${GREEN}[INFO]${NC} $1"
}
log_warn() {
    echo -e "$(date '+%H:%M:%S') [WARN] $1" | tee -a "$LOG"
    echo -e "${YELLOW}[WARN]${NC} $1" >&2
}
log_error() {
    echo -e "$(date '+%H:%M:%S') [ERROR] $1" | tee -a "$LOG"
    echo -e "${RED}[ERROR]${NC} $1" >&2
}

check_cmd() {
    if ! command -v "$1" &>/dev/null; then
        log_error "$1 not found. Please install it."
        return 1
    fi
    return 0
}

# -----------------------------------------------------------------------------
# Initial setup – ensure storage access and required packages
# -----------------------------------------------------------------------------
setup_termux() {
    log_info "Setting up Termux environment..."
    
    # Request storage permission
    termux-setup-storage 2>/dev/null || true
    sleep 2
    
    # Update packages
    pkg update -y &>/dev/null || true
    
    # Install required packages (no root versions) [citation:9]
    local packages=(
        "nmap"        # Network scanning [citation:7][citation:10]
        "netcat-openbsd" # Netcat for listeners [citation:2][citation:9]
        "tcpdump"     # Packet capture (limited mode) [citation:9]
        "python"      # For auxiliary scripts
        "git"         # For cloning tools
        "arp-scan"    # MAC address discovery [citation:1]
        "termux-api"  # For device info and notifications
    )
    
    for pkg in "${packages[@]}"; do
        if ! command -v "$pkg" &>/dev/null && ! pkg list-installed | grep -q "^$pkg"; then
            log_info "Installing $pkg..."
            pkg install -y "$pkg" &>/dev/null || log_warn "Failed to install $pkg"
        fi
    done
    
    # Python packages
    pip install colorama requests &>/dev/null || true
    
    log_info "Termux setup complete."
}

# -----------------------------------------------------------------------------
# Write auxiliary modules (Python and shell scripts)
# -----------------------------------------------------------------------------
write_modules() {
    log_info "Writing auxiliary modules..."

    # 1. file_watchdog.py (monitors directory for new files)
    cat > "$MODULES_DIR/file_watchdog.py" << 'EOF'
#!/usr/bin/env python3
import os, time, hashlib, sys

def sha256_file(path):
    h = hashlib.sha256()
    with open(path, 'rb') as f:
        for chunk in iter(lambda: f.read(4096), b''):
            h.update(chunk)
    return h.hexdigest()

def monitor_directory(path):
    seen = set(os.listdir(path))
    print(f"Monitoring {path} for new files... (Ctrl+C to stop)")
    try:
        while True:
            current = set(os.listdir(path))
            new_files = current - seen
            for f in new_files:
                full = os.path.join(path, f)
                if os.path.isfile(full):
                    h = sha256_file(full)
                    print(f"[+] New file: {f}  SHA256: {h}")
            seen = current
            time.sleep(5)
    except KeyboardInterrupt:
        print("\nStopped.")

if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: file_watchdog.py <directory>")
        sys.exit(1)
    monitor_directory(sys.argv[1])
EOF
    chmod +x "$MODULES_DIR/file_watchdog.py"

    # 2. netstat_monitor.sh (Termux version)
    cat > "$MODULES_DIR/netstat_monitor.sh" << 'EOF'
#!/data/data/com.termux/files/usr/bin/bash
echo "Active network connections (netstat):"
netstat -an | grep -E "ESTABLISHED|LISTEN"
EOF
    chmod +x "$MODULES_DIR/netstat_monitor.sh"

    # 3. prompt_hash_generator.py (same as before)
    cat > "$MODULES_DIR/prompt_hash_generator.py" << 'EOF'
#!/usr/bin/env python3
import hashlib, sys
def sha256_file(path):
    h = hashlib.sha256()
    with open(path, 'rb') as f:
        h.update(f.read())
    return h.hexdigest()
if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: prompt_hash_generator.py <file>")
        sys.exit(1)
    print(sha256_file(sys.argv[1]))
EOF
    chmod +x "$MODULES_DIR/prompt_hash_generator.py"

    # 4. identity_checker.py (verify prompt files)
    cat > "$MODULES_DIR/identity_checker.py" << 'EOF'
#!/usr/bin/env python3
import hashlib, sys, os
def sha256_file(path):
    h = hashlib.sha256()
    with open(path, 'rb') as f:
        h.update(f.read())
    return h.hexdigest()
KNOWN_HASHES = {
    "kaia_prompt.txt": "your_kaia_hash_here",
    "shadow_prompt.txt": "your_shadow_hash_here",
    "core_prompt.txt": "your_core_hash_here"
}
if __name__ == "__main__":
    errors = 0
    for fname, expected in KNOWN_HASHES.items():
        if not os.path.exists(fname):
            print(f"Missing: {fname}")
            errors += 1
            continue
        actual = sha256_file(fname)
        if actual == expected:
            print(f"{fname}: OK")
        else:
            print(f"{fname}: MISMATCH (expected {expected})")
            errors += 1
    sys.exit(errors)
EOF
    chmod +x "$MODULES_DIR/identity_checker.py"

    # 5. behavior_logger.py (log events)
    cat > "$MODULES_DIR/behavior_logger.py" << 'EOF'
#!/usr/bin/env python3
import time, sys
log_file = "behavior.log"
def log_event(event):
    with open(log_file, "a") as f:
        f.write(f"{time.ctime()} - {event}\n")
    print(f"Logged: {event}")
if __name__ == "__main__":
    if len(sys.argv) > 1:
        log_event(" ".join(sys.argv[1:]))
    else:
        print("Usage: behavior_logger.py <message>")
EOF
    chmod +x "$MODULES_DIR/behavior_logger.py"

    # 6. fixed_shadowguard.sh (file integrity monitor – Termux version)
    cat > "$MODULES_DIR/fixed_shadowguard.sh" << 'EOF'
#!/data/data/com.termux/files/usr/bin/bash
VAULT="$HOME/.shadowguard_real"
mkdir -p "$VAULT"

SHADOW_MARK="🛡️🛡️👽🔮💬"
FINGERPRINT_HASH=$(echo -n "$SHADOW_MARK" | sha256sum | cut -d ' ' -f1)
echo "$FINGERPRINT_HASH" > "$VAULT/.identity.lock"

WATCH_FILES=(
    "$HOME/.bashrc"
    "$HOME/.zshrc"
    "$HOME/.ssh/authorized_keys"
    "$PREFIX/etc/apt/sources.list"
)

echo "[*] Monitoring critical files. First run creates baseline."

BASELINE="$VAULT/baseline.txt"
CURRENT="$VAULT/current.txt"
DIFF="$VAULT/diff.txt"

if [[ ! -f "$BASELINE" ]]; then
    echo "[*] Creating baseline..."
    for f in "${WATCH_FILES[@]}"; do
        if [[ -e "$f" ]]; then
            sha256sum "$f" >> "$BASELINE"
        fi
    done
    echo "[✓] Baseline saved."
    exit 0
fi

> "$CURRENT"
for f in "${WATCH_FILES[@]}"; do
    if [[ -e "$f" ]]; then
        sha256sum "$f" >> "$CURRENT"
    fi
done

diff "$BASELINE" "$CURRENT" > "$DIFF"
if [[ -s "$DIFF" ]]; then
    echo "!! CHANGE DETECTED at $(date) !!"
    cat "$DIFF"
else
    echo "[✓] No changes."
fi
EOF
    chmod +x "$MODULES_DIR/fixed_shadowguard.sh"

    # 7. mimic_detector.sh (detect unusual processes)
    cat > "$MODULES_DIR/mimic_detector.sh" << 'EOF'
#!/data/data/com.termux/files/usr/bin/bash
echo "[*] Running mimic detector..."

echo "[*] Checking for unusual processes..."
ps aux | grep -E "(nc|ncat|socat|python.* -c|bash -i|perl -e)" | grep -v grep

echo "[*] Checking outbound connections..."
ss -tpn 2>/dev/null | grep ESTAB | grep -v 127.0.0.1 || netstat -an | grep ESTAB

BIN_CHECK="/tmp/bin_hashes.txt"
if [[ ! -f "$BIN_CHECK" ]]; then
    sha256sum $PREFIX/bin/* 2>/dev/null > "$BIN_CHECK"
    echo "[*] Baseline for binaries created."
else
    sha256sum $PREFIX/bin/* 2>/dev/null | diff - "$BIN_CHECK" || echo "[!] Binary changes detected"
fi
echo "[*] Mimic detector finished."
EOF
    chmod +x "$MODULES_DIR/mimic_detector.sh"

    # 8. quarantine.sh (move suspicious files)
    cat > "$MODULES_DIR/quarantine.sh" << 'EOF'
#!/data/data/com.termux/files/usr/bin/bash
QUARANTINE_DIR="$HOME/quarantine"
mkdir -p "$QUARANTINE_DIR"
LOG="$QUARANTINE_DIR/quarantine.log"

for file in "$@"; do
    if [[ -f "$file" ]]; then
        dest="$QUARANTINE_DIR/$(basename "$file").$(date +%s)"
        mv "$file" "$dest"
        echo "$(date): Moved $file to $dest" >> "$LOG"
        echo "[✓] Quarantined $file"
    else
        echo "[!] Not a file: $file"
    fi
done
EOF
    chmod +x "$MODULES_DIR/quarantine.sh"

    # 9. phone_detection.sh (MAC OUI based detection) [citation:1]
    cat > "$MODULES_DIR/phone_detection.sh" << 'EOF'
#!/data/data/com.termux/files/usr/bin/bash
echo "Scanning for phones by MAC OUI..."

# Get ARP table
if command -v ip &>/dev/null; then
    ip neigh show | grep -E '([0-9a-f]{2}:){5}[0-9a-f]{2}' | while read line; do
        ip=$(echo "$line" | awk '{print $1}')
        mac=$(echo "$line" | awk '{print $5}')
        oui=$(echo "$mac" | cut -c1-8 | tr '[:lower:]' '[:upper:]')
        case $oui in
            00:1A:11|00:23:76|00:26:5E|38:87:D5|9C:F3:87|F0:9F:C2|A4:C0:E1|B0:E5:ED)
                echo "[PHONE] $ip – $mac"
                ;;
        esac
    done
else
    arp -n | grep -E '([0-9a-f]{2}:){5}[0-9a-f]{2}' | while read line; do
        ip=$(echo "$line" | awk '{print $1}')
        mac=$(echo "$line" | awk '{print $3}')
        oui=$(echo "$mac" | cut -c1-8 | tr '[:lower:]' '[:upper:]')
        case $oui in
            00:1A:11|00:23:76|00:26:5E|38:87:D5|9C:F3:87|F0:9F:C2|A4:C0:E1|B0:E5:ED)
                echo "[PHONE] $ip – $mac"
                ;;
        esac
    done
fi
EOF
    chmod +x "$MODULES_DIR/phone_detection.sh"

    # 10. prompt files
    echo "You are Kaia, a supportive and analytical assistant." > "$MODULES_DIR/kaia_prompt.txt"
    echo "You are Shadow, a tactical, security-focused assistant." > "$MODULES_DIR/shadow_prompt.txt"
    echo "You are Core, a neutral, factual assistant." > "$MODULES_DIR/core_prompt.txt"

    log_info "Modules written to $MODULES_DIR"
}

# -----------------------------------------------------------------------------
# Flipper Zero integration (via OTG serial) [citation:4][citation:6][citation:8]
# -----------------------------------------------------------------------------
setup_flipper() {
    # Check if Flipper is connected (common serial devices)
    for dev in /dev/bus/usb/*/* /dev/ttyACM0 /dev/ttyUSB0; do
        if [[ -e "$dev" ]]; then
            # Try to detect Flipper by sending a newline
            if (stty -F "$dev" 115200 cs8 -cstopb -parenb 2>/dev/null && echo -e "\r\n" > "$dev" 2>/dev/null); then
                log_info "Flipper Zero detected on $dev"
                FLIPPER_DEV="$dev"
                return 0
            fi
        fi
    done
    
    # If not found, try with termux-usb (requires Termux:API)
    if command -v termux-usb &>/dev/null; then
        log_info "Scanning USB devices with termux-usb..."
        usb_list=$(termux-usb -l 2>/dev/null || true)
        if [[ -n "$usb_list" ]]; then
            log_info "USB devices found: $usb_list"
            # Assume first device might be Flipper
            FLIPPER_DEV="$usb_list"
            return 0
        fi
    fi
    
    log_warn "Flipper Zero not found. Skipping hardware attacks."
    return 1
}

run_flipper_command() {
    local cmd="$1"
    local outfile="$2"
    local timeout="${3:-30}"
    
    if [[ -z "${FLIPPER_DEV:-}" ]]; then
        return
    fi
    
    log_info "Running Flipper command: $cmd"
    
    # For termux-usb, we need to request permission and get a FD
    if [[ "$FLIPPER_DEV" != /dev/* ]]; then
        # It's a termux-usb device ID
        termux-usb -r "$FLIPPER_DEV" | while read line; do
            if [[ "$line" =~ fd=([0-9]+) ]]; then
                fd="${BASH_REMATCH[1]}"
                # Write command to the FD
                echo "$cmd" >&$fd
                sleep 2
                # Read for timeout seconds
                timeout "$timeout" cat <&$fd > "$outfile"
                break
            fi
        done
    else
        # Direct serial device
        {
            echo "$cmd"
            sleep 2
            timeout "$timeout" cat < "$FLIPPER_DEV"
        } > "$outfile" 2>/dev/null
    fi
    
    log_info "Output saved to $outfile"
}

flipper_scans() {
    if [[ -z "${FLIPPER_DEV:-}" ]]; then
        return
    fi
    
    log_info "Starting Flipper Zero scans..."
    run_flipper_command "subghz scan 300-928" "$FLIPPER_DIR/subghz.txt" 30
    run_flipper_command "rfid read" "$FLIPPER_DIR/rfid.txt" 20
    run_flipper_command "nfc detect" "$FLIPPER_DIR/nfc.txt" 20
    run_flipper_command "ibutton read" "$FLIPPER_DIR/ibutton.txt" 10
    run_flipper_command "ir detect" "$FLIPPER_DIR/ir.txt" 15
}

# -----------------------------------------------------------------------------
# Network discovery (no root required) [citation:1][citation:3][citation:7]
# -----------------------------------------------------------------------------
network_discovery() {
    log_info "Discovering local network..."

    # Get local IP (works without root)
    local_ip=$(ip -4 addr show | grep -oE 'inet [0-9.]+' | grep -v 127.0.0.1 | head -1 | cut -d' ' -f2)
    if [[ -z "$local_ip" ]]; then
        # Fallback method
        local_ip=$(ifconfig | grep -oE 'inet addr:[0-9.]+' | head -1 | cut -d: -f2)
    fi
    
    if [[ -z "$local_ip" ]]; then
        log_error "Cannot determine local IP. Make sure Wi‑Fi is enabled."
        exit 1
    fi
    
    network=$(echo "$local_ip" | cut -d. -f1-3)
    subnet="$network.0/24"
    log_info "Local IP: $local_ip, scanning subnet: $subnet"

    # Ping sweep (parallel, no root) [citation:7][citation:10]
    log_info "Pinging all hosts (this may take a minute)..."
    live_ips=()
    
    # Use fping if available (faster), otherwise use ping
    if command -v fping &>/dev/null; then
        live_ips=( $(fping -a -g "$subnet" 2>/dev/null) )
    else
        # Parallel ping using background jobs
        temp_file=$(mktemp)
        for i in {1..254}; do
            (
                if ping -c 1 -W 1 "$network.$i" &>/dev/null; then
                    echo "$network.$i" >> "$temp_file"
                fi
            ) &
            # Limit concurrency to avoid overwhelming the device
            if (( i % 20 == 0 )); then
                wait
            fi
        done
        wait
        live_ips=( $(cat "$temp_file" 2>/dev/null) )
        rm -f "$temp_file"
    fi

    log_info "Found ${#live_ips[@]} live hosts."

    # Get MAC addresses and device info [citation:1][citation:3]
    log_info "Resolving MAC addresses and device types..."
    device_list=()
    
    # Use arp-scan if available (no root) [citation:1]
    if command -v arp-scan &>/dev/null; then
        arp-scan --local 2>/dev/null | grep -E '([0-9a-f]{2}:){5}[0-9a-f]{2}' | while read line; do
            ip=$(echo "$line" | awk '{print $1}')
            mac=$(echo "$line" | awk '{print $2}')
            vendor=$(echo "$line" | cut -d$'\t' -f3-)
            device_list+=("$ip,$mac,$vendor")
        done
    else
        # Fallback to ARP cache
        for ip in "${live_ips[@]}"; do
            mac=$(arp -n "$ip" 2>/dev/null | grep -oE '([0-9a-f]{2}:){5}[0-9a-f]{2}' || echo "Unknown")
            vendor="Unknown"
            device_list+=("$ip,$mac,$vendor")
        done
    fi

    # Save CSV
    echo "IP,MAC,Vendor" > "$DEVICES_CSV"
    printf '%s\n' "${device_list[@]}" >> "$DEVICES_CSV"

    # Display table
    echo -e "\n${CYAN}Discovered devices:${NC}"
    printf "%-15s %-17s %-20s\n" "IP" "MAC" "Vendor"
    for entry in "${device_list[@]}"; do
        IFS=',' read -r ip mac vendor <<< "$entry"
        printf "%-15s %-17s %-20s\n" "$ip" "$mac" "$vendor"
    done

    # Phone detection using MAC OUI [citation:1]
    log_info "Checking for phones via MAC OUI..."
    "$MODULES_DIR/phone_detection.sh" | tee -a "$LOGS_DIR/phone_detection.txt"

    # Return list of IPs for scanning
    echo "${live_ips[@]}"
}

# -----------------------------------------------------------------------------
# Scan a single host (parallel job)
# -----------------------------------------------------------------------------
scan_host() {
    local host_ip="$1"
    local safe_ip="${host_ip//./_}"
    local out_prefix="$SCANS_DIR/$safe_ip"

    # Fast nmap (top 100 ports, version detection) – no root needed [citation:7][citation:10]
    log_info "Scanning $host_ip (nmap -T4 -F -sV)"
    nmap -T4 -F -sV "$host_ip" -oN "$out_prefix-nmap.txt" &>/dev/null

    # Check for web ports
    if grep -qE ' (80|443|8080|8443)/open' "$out_prefix-nmap.txt"; then
        proto="http"
        if grep -qE ' (443|8443)/open' "$out_prefix-nmap.txt"; then
            proto="https"
        fi
        url="$proto://$host_ip"
        log_info "Web server detected at $url"

        # Basic Nikto scan (if installed)
        if command -v nikto &>/dev/null; then
            nikto -h "$url" -Tuning 123 -no404 -ssl -Format txt -o "$out_prefix-nikto.txt" &>/dev/null &
        fi
        
        # SQLMap basic test (if installed)
        if command -v sqlmap &>/dev/null; then
            sqlmap -u "$url" --batch --random-agent --level=1 --risk=1 --output-dir="$out_prefix-sqlmap" &>/dev/null &
        fi
        wait
    fi

    # Quick service detection using netcat [citation:9]
    echo "Open ports quick check:" > "$out_prefix-nc.txt"
    for port in 21 22 23 80 443 445 8080 8443; do
        if nc -zv -w 1 "$host_ip" "$port" 2>&1 | grep -q succeeded; then
            echo "Port $port: open" >> "$out_prefix-nc.txt"
        fi
    done
}

# -----------------------------------------------------------------------------
# Main menu (for interactive use)
# -----------------------------------------------------------------------------
show_menu() {
    clear
    echo -e "${CYAN}"
    cat << "EOF"
╔═══════════════════════════════════════════════════════════════════╗
║              M E W I Z A R D   for   T E R M U X                  ║
║         Mobile Network Penetration Testing Toolkit                 ║
╚═══════════════════════════════════════════════════════════════════╝
EOF
    echo -e "${NC}"
    echo ""
    echo -e "${YELLOW}Select an option:${NC}"
    echo "  [1]  Full network scan (discovery + nmap + phone detection)"
    echo "  [2]  Fast network scan (ping sweep only)"
    echo "  [3]  Run local diagnostics (file integrity, processes, netstat)"
    echo "  [4]  Flipper Zero scans (if connected via OTG)"
    echo "  [5]  File watchdog (monitor directory for new files)"
    echo "  [6]  Generate file hash"
    echo "  [7]  Quarantine suspicious files"
    echo "  [8]  View logs and results"
    echo "  [9]  Exit"
    echo ""
    read -p "Choice: " choice

    case $choice in
        1)
            log_info "Running full network scan..."
            hosts=( $(network_discovery) )
            log_info "Starting parallel scans on ${#hosts[@]} hosts..."
            for ip in "${hosts[@]}"; do
                scan_host "$ip" & done
    wait
    
    # Try Flipper if available
    if setup_flipper; then
        flipper_scans
    fi
    
    # Generate summary
    cat > "$SUMMARY" << EOF
╔═══════════════════════════════════════════════════════════════════╗
║                 MEWIZARD for Termux – Report                      ║
╚═══════════════════════════════════════════════════════════════════╝

Scan time: $(date)
Local IP: $local_ip
Subnet: $subnet
Hosts discovered: ${#hosts[@]}

Device list saved in: $DEVICES_CSV
Results are located in: $OUTPUT_DIR

Review individual files for detailed findings.
EOF
    log_info "Auto scan complete. Results in $OUTPUT_DIR"
else
    # Interactive menu
    show_menu
fi
```
Step 1: Install Termux

· Get Termux from F-Droid (recommended) or the GitHub releases page.
· Do not install from Google Play – it's outdated.

Step 2: Initial Setup

Open Termux and run:

```bash
termux-setup-storage
pkg update && pkg upgrade -y
pkg install git nano -y
```

Step 3: Save the Script

```bash
nano mewizard_termux.sh
```

· Copy the entire script above and paste it into nano (long‑press to paste).
· Press Ctrl+O, then Enter to save, then Ctrl+X to exit.

Step 4: Make It Executable and Run

```bash
chmod +x mewizard_termux.sh
./mewizard_termux.sh
```

For an automatic full scan without the menu:

```bash
./mewizard_termux.sh --auto
```

---

🎯 What the Script Does

Feature Description
Network discovery Finds all live hosts on your subnet using parallel ping sweeps 
MAC address resolution Gets MAC addresses and vendors via ARP cache or arp-scan 
Phone detection Identifies phones by MAC OUI (Apple, Samsung, Google, etc.) 
Port scanning Runs nmap -T4 -F -sV on each host (top 100 ports, version detection) 
Web service detection If web ports open, attempts Nikto and SQLMap scans
Netcat quick check Tests common ports with nc 
Flipper Zero integration Controls Flipper via OTG serial – runs Sub‑GHz, RFID, NFC, iButton, IR scans 
Local diagnostics File integrity monitoring, process checks, netstat 
File watchdog Monitors a directory for new files and hashes them
Quarantine Moves suspicious files to a quarantine folder
All results saved CSV, logs, and scan outputs in ~/storage/downloads/MEWIZARD_TERMUX_*

---

⚙️ No‑Root Design

All tools work without root:

· ping and nmap work in unprivileged mode 
· arp-scan uses local ARP cache 
· tcpdump works in limited mode 
· netcat for connectivity testing 
· termux-api for device information

---

🔌 Flipper Zero Setup

To use Flipper Zero with Termux:

1. Connect Flipper via OTG cable.
2. Install required packages:
   ```bash
   pkg install termux-api usb-modeswitch
   ```
3. The script will auto‑detect Flipper on /dev/ttyACM0 or via termux-usb.
4. If detection fails, manually specify the device in the script.

The script runs these Flipper commands :

· subghz scan 300-928 – frequency sweep
· rfid read – detect RFID tags
· nfc detect – find NFC cards
· ibutton read – read iButtons
· ir detect – capture IR signals

---

📂 Output Location

All results are saved to your phone's Downloads folder for easy access:

```
/storage/emulated/0/Download/MEWIZARD_TERMUX_YYYYMMDD_HHMMSS/
```

You can view them with any file manager.

---

⚠️ Legal Reminder

This script is for educational purposes and authorized testing only.
Only scan networks and devices you own or have written permission to test.
Unauthorized scanning may be illegal in your jurisdiction.

---

🚀 Quick Start

```bash
# One‑liner to download and run (if you have curl)
curl -s -o mewizard_termux.sh https://pastebin.com/raw/XXXXXXXX  # Replace with actual URL
chmod +x mewizard_termux.sh
./mewizard_termux.sh --auto
```
