README.md
# periodic-windows-log-cleanup

PowerShell script to back up and clean common Windows logs on a periodic basis.

## Features

- **Auto-detects PowerShell 7** and relaunches under `pwsh.exe` if available for cross-version compatibility.
- **Back up and compress** file-based logs and Event Logs to a single `BackupRoot` (organized in subfolders: `FileLogs`, `EventLogs`, `ScriptLogs`).
- **Prune backups** older than a configurable retention period (default: 90 days).
- **ReportOnly mode** for size analysis without making any changes.
- **DryRun mode** to log all actions without actually making changes.
- **DebugMode** for detailed debugging including line numbers, call stacks, and exception information.
- **Ghost/broken event log tracking** to identify and optionally clean up orphaned registry keys.
- **Optional SanityFix** to remove orphaned Event Log registry keys (requires elevation).
- **Exclude specific paths or Event Logs** via `ExcludePaths` / `ExcludeEventLogs` parameters.
- **Startup logging** tracks PowerShell version, user, and working directory.
- **Suitable for Scheduled Task use** (non-interactive, no prompts).

## Files in this repo

- `Clean-Logs.ps1` — main script.
- `CleanLogsTask.xml` — example Task Scheduler XML to import a scheduled task.

## Quick usage

**Manual (interactive / elevated PowerShell):**
  powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\path\to\Clean-Logs.ps1" -BackupRoot "D:\LogBackups"


**With options:**
  powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\path\to\Clean-Logs.ps1" -BackupRoot "D:\LogBackups" -RetentionDays 60 -DryRun


## Parameters

- `-BackupRoot` (string, required): Root folder where all backups and script logs are stored. The script creates subfolders: `FileLogs` (file-based log backups), `EventLogs` (exported event logs), and `ScriptLogs` (execution logs).
- `-RetentionDays` (int, default: `90`): Number of days to keep backup ZIPs.
- `-DryRun` (switch): Log all actions but make no actual changes.
- `-ReportOnly` (switch): Scan and report total reclaimable size; no changes made. Displays a summary of recoverable space by category (Temp, CBS, WER, Setup, Update Cache, Event Logs).
- `-DebugMode` (switch): Enable detailed debug logging with invocation line numbers, call stacks, and full exception information.
- `-SanityFix` (switch): Attempt to remove orphaned Event Log registry keys (requires elevation).
- `-ExcludePaths` (string[]): Array of file paths to skip when scanning file-based logs.
- `-ExcludeEventLogs` (string[]): Array of Event Log names to skip when exporting/clearing.

## Cleaned log locations

The script processes the following log locations:

- `C:\Windows\Temp`
- `%TEMP%` (user temp directory)
- `C:\Windows\Logs\CBS` (Component-Based Servicing logs)
- `C:\Windows\SoftwareDistribution\Download` (Windows Update cache)
- `C:\ProgramData\Microsoft\Windows\WER` (Windows Error Reporting)
- `C:\Windows\Panther` (setup logs)
- `C:\$WINDOWS.~BT` (Windows setup backup)

## Notes and recommendations

- The script requires **administrative privileges** to export/clear Event Logs and to remove registry keys with `SanityFix`. Run elevated when using Event Logs or `SanityFix`.
- **DryRun and ReportOnly are safe ways** to validate behavior before making changes.
- Backups are created as **ZIP files** named by source and timestamp (e.g., `CBS_20260626_120530.zip`).
- Script activity is logged to `BackupRoot\ScriptLogs\LogCleanup_<timestamp>.log`.
- Safe log file extensions: `.log`, `.txt`, `.dmp`, `.etl`. Other files are skipped.
- `CBS.log` is skipped by default (handled separately in code).
- **Ghost/broken Event Logs** are detected and tracked. Use `-SanityFix` to remove their orphaned registry keys (registry-only cleanup, safe).

## Using the provided Task Scheduler XML

**Import with Task Scheduler GUI:**
1. Open Task Scheduler.
2. Action → Import Task…
3. Select `CleanLogsTask.xml` and adjust paths/credentials as needed.

**Import with PowerShell:**
  Register-ScheduledTask -TaskName 'Clean-Logs' -Xml (Get-Content .\CleanLogsTask.xml -Raw)

The example `CleanLogsTask.xml` in this repo runs **monthly (every 4 weeks on Sunday at 03:00)** and uses:
  `powershell.exe -NoProfile -ExecutionPolicy Bypass -File "%UserProfile%\Scripts\Clean-Logs.ps1" -BackupRoot "D:\LogBackups"`

## Troubleshooting

- Use `-DryRun` first to confirm what will be changed.
- Use `-ReportOnly` to see how much space can be recovered without making changes.
- Enable `-DebugMode` to get line numbers and stack traces in the script log when errors occur.
- Check the script log in `BackupRoot\ScriptLogs` for detailed execution history.
- Locked files (in use by another process) are skipped with a warning—re-run after closing the process.

## License

This project is licensed under the terms of **GPL-3.0**, the GNU General Public License v3.0.