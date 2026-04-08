# vexor
# Tito & Vexor System Analysis - MASTER Edition

This repository contains a structural breakdown and technical analysis of the **Tito & Vexor** system. This project is intended for educational purposes, specifically for security researchers, Red Teamers, and Blue Teamers to understand advanced evasion, persistence, and data exfiltration techniques.

---

## 🏗️ System Architecture & Components

The system is engineered across six sophisticated layers designed to achieve maximum stealth and resilience.

### 1. The Foundation: Installer.exe (The Stealth Dropper)
[cite_start]The entry point of the infection, responsible for environment preparation[cite: 1].
* [cite_start]**Encryption:** It carries the primary payloads (`main.ps1`, `gard.exe`, `Vexor.exe`) encrypted within its internal resources[cite: 2].
* [cite_start]**Disguise:** Often masquerades as a PDF or a legitimate software installer to deceive the user[cite: 3].
* [cite_start]**Execution Flow:** It validates Administrator privileges and decrypts the primary script (`main.ps1`) directly into RAM to avoid detection by disk scanners[cite: 4].
* [cite_start]**Silent Launch:** Executes the PowerShell script with hidden parameters (`-WindowStyle Hidden -NoProfile`)[cite: 5].

### 2. The Architect: main.ps1
[cite_start]The core script responsible for building the invisible infrastructure and distributing tasks[cite: 6].
* [cite_start]**Deep Path Creation:** It creates hidden directories in system-sensitive locations, such as System32 tasks, Edge user data caches, and AppData crypto folders[cite: 7].
* **Payload Deployment:** * Converts `gard.exe` into a fake service (`winsvc.exe`).
    * Renames `Vexor.exe` to an inconspicuous file (`data.bin`).
    * [cite_start]Saves itself as `keys.dat` for redundancy[cite: 7].
* [cite_start]**Permission Hardening (ICACLS):** It strips "Write" and "Delete" permissions from all users (including Admins) and restricts them to the `SYSTEM` account only[cite: 7].
* [cite_start]**Persistence:** Injects startup code into the Windows Registry `Run` keys to ensure the system launches on every boot[cite: 8].

### 3. The Sentinel: gard.exe (Watchdog)
[cite_start]A dedicated process that ensures the system remains active under any circumstances[cite: 9].
* [cite_start]**Randomized Monitoring:** Operates in an infinite loop with random sleep intervals (7-23 seconds) to bypass pattern recognition algorithms[cite: 10, 11].
* [cite_start]**Mutual Resurrection:** It constantly monitors the RAM for the `Vexor.exe` process and verifies the integrity of `data.bin` on the disk[cite: 12, 13]. [cite_start]If the virus is deleted, it immediately re-plants it with a new Hash (Polymorphism)[cite: 13].
* [cite_start]**Anti-Task Manager:** If `Taskmgr.exe` is detected, it freezes suspicious operations so they do not appear in resource consumption lists[cite: 14].

### 4. The Engine: Vexor.exe (Core Mal-Engine)
[cite_start]The primary functional component, divided into four tactical phases[cite: 15]:
* [cite_start]**Stealth (AMSI Patching):** Disables Windows Defender's ability to scan encrypted code by patching the AMSI scan function in memory[cite: 15].
* [cite_start]**Kernel Operations:** Utilizes **Direct Syscalls** to bypass standard Antivirus hooks and communicate directly with the OS kernel[cite: 16].
* **Crypto Hijacking:** Uses Regex logic to monitor the clipboard for Bitcoin, Ethereum, or Monero addresses. [cite_start]It replaces the victim's address with the attacker's address within 0.5 seconds[cite: 17].
* [cite_start]**Smart Mining:** Checks system power status; it stops mining if the device is on battery or if high GPU/CPU usage is detected from other apps (like games)[cite: 18, 19, 20].
* [cite_start]**Data Theft:** Steals login data and cookies from Chrome/Edge browsers, using `CryptUnprotectData` to decrypt passwords locally[cite: 21, 22].

### 5. Command & Control: Telegram C2 Bot
[cite_start]The system uses the Telegram API as a secure communication channel[cite: 23, 26].
* [cite_start]**Persistence Timer:** A 24-hour timer tracks active operation time, even across reboots[cite: 23, 24].
* [cite_start]**Daily Reports:** Sends a comprehensive bundle containing stolen sessions (`Session_Bundle.zip`), hijacking statistics, and email compromise data[cite: 25].

### 6. Anti-Forensics (Self-Destruction)
Every 24 hours, the system performs cleanup to mislead forensic investigators:
* [cite_start]Clears Windows Event Logs[cite: 27].
* [cite_start]Changes the process name of the Watchdog (`gard.exe`) to a new random identity (Polymorphic Renaming)[cite: 27].

---

## 🔄 Attack Scenario (End-to-End)

1.  [cite_start]**Infection:** The user executes what they believe is a harmless `Installer.exe`[cite: 1, 3].
2.  [cite_start]**Environment Takeover:** The installer silently deploys the Architect script which locks down the system folders and sets up registry persistence[cite: 4, 7, 8].
3.  [cite_start]**Active Surveillance:** The Watchdog (`gard.exe`) begins its loop, ensuring that even if an advanced user tries to delete the malicious files, they are instantly restored[cite: 9, 13].
4.  [cite_start]**Silent Extraction:** `Vexor.exe` begins hijacking crypto-transactions and harvesting browser credentials in the background without affecting system performance significantly[cite: 17, 21].
5.  [cite_start]**Exfiltration:** Every 24 hours, the collected data is zipped and sent to the attacker's Telegram bot, followed by an automated cleanup of system logs to erase the digital footprint[cite: 25, 27].

---

## ⚠️ SECURITY WARNING & DISCLAIMER

**THE CONTENT OF THIS REPOSITORY IS FOR EDUCATIONAL AND RESEARCH PURPOSES ONLY.**

The "Tito & Vexor" system demonstrates advanced malware techniques including **AMSI Patching**, **Direct Syscalls**, and **Clipboard Hijacking**. 
* **Unauthorized use** of these techniques against systems you do not own is illegal and unethical.
* [cite_start]**Defense Recommendation:** To detect such systems, defenders must utilize **Kernel Mode Drivers** to monitor memory patches, frequent `SetClipboardData` calls [cite: 28][cite_start], and unauthorized network traffic directed at the Telegram API from unknown processes[cite: 29].


