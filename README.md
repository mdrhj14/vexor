# vexor
Phase 1 - Initial Dropping:
The victim receives Installer.exe disguised as a PDF file or simple setup program. Upon double-clicking, it checks for Administrator privileges. If the user isn't an admin, the program requests elevation.

Phase 2 - Architect Activation:
After gaining admin privileges, Installer.exe decrypts main.ps1 directly into RAM and executes it silently using hidden PowerShell. The user sees nothing - no windows, no commands.

Phase 3 - Building Hidden Fortresses:
main.ps1 creates three deep paths within the system:

Path 1: The deep PLA system folder to host the watchdog

Path 2: The fake Edge browser cache for the core virus

Path 3: The RSA encryption folder for the main script

It then removes all delete/write permissions from the user entirely, leaving only Windows itself able to modify the files.

Phase 4 - Planting & Persistence:

main.ps1 installs the watchdog (winsvc.exe) and registry persistence to run the virus at Windows startup

The watchdog immediately begins blindly monitoring the core virus every 7-23 seconds

If the virus is deleted, the watchdog instantly re-plants it with a changed digital fingerprint

Phase 5 - Silent Theft:
Vexor.exe runs in the background and performs:

Disabling Windows Defender protection by injecting disabling code into AMSI memory

Scanning the clipboard every half second for cryptocurrency addresses

When an address is detected, it's instantly replaced with the attacker's address before the victim pastes

Stealing passwords and cookies from Chrome and Edge browsers

Phase 6 - Smart Mining:
Mining only starts when:

The device is plugged into a charger (not on battery)

No games or heavy applications are consuming the CPU/GPU

Phase 7 - Daily Reporting:
Every 24 hours, the virus sends a comprehensive report to Telegram including:

All stolen sessions and passwords

The number of wallets replaced

Email hijacking statistics

Phase 8 - Covering Tracks:
After sending the report, the virus performs:

Complete clearing of Windows Event Logs

Changing the watchdog process name to avoid recognition

Resetting the timer for the next day

