# SeeDesktop

SeeDesktop is remote desktop and remote support software from Top PC (https://seedesktop.com). This plugin connects Claude to the SeeDesktop remote MCP server, so Claude can diagnose and repair the Windows computers enrolled in your SeeDesktop account, and the computers of customer accounts linked to it, in the background.

MCP server: `https://seedesktop.com/wp-json/sd/v1/mcp` (remote, HTTPS, OAuth 2.1 with PKCE and Dynamic Client Registration).

## Requirements

- A SeeDesktop account: https://seedesktop.com
- The SeeDesktop app installed and signed in on each Windows computer you want to manage: https://apps.microsoft.com/detail/9NPH4S5QCNQ1
- AI access turned on for each computer you want Claude to work on (per-computer AI toggle in the SeeDesktop account).

## Setup

1. Install the plugin in Claude.
2. Open the plugin page, find SeeDesktop under Connectors, and choose Connect.
3. Sign in to your SeeDesktop account and approve the connection.
4. In your SeeDesktop account, open the MCP settings and turn on the permissions you want: background diagnostic and maintenance tools, and, separately, raw shell access (off by default).

No API key or token is pasted anywhere. You can review or disconnect connected apps at any time:

```
https://seedesktop.com/my-account/sd-security/
```

## Who can be reached

Every tool works only on computers enrolled in the connected account or in a linked customer account. A computer can also be reached while a technician has an active live remote session with it. Before any tool runs on a computer, the server checks that the account owner turned on AI access for that specific computer and did not block it. Requests to any other computer are refused. Every call, including refused calls, is written to the account's MCP audit log.

## Tools

### Read-only tools

| Tool | What it does |
| --- | --- |
| `get_account_overview` | Account email, computer and user counts, security settings summary, and MCP permission settings. |
| `list_devices` | Lists enrolled computers (own and linked customer accounts) with online status and whether AI access is allowed. |
| `get_job_result` | Reads the status and output of a background job started earlier. |
| `diagnose_system_health` | CPU, RAM, top processes, uptime, Windows build, pending reboot, hardware details. |
| `check_disk_space` | Drive sizes and free space, temp, update cache and Recycle Bin sizes. |
| `check_printers` | Print Spooler status, printers, stuck print jobs, printing errors. |
| `check_office_status` | Office / Microsoft 365 version, services, Outlook data file sizes, Office errors. |
| `check_security_antivirus` | Windows Defender status, signature age, scans, recent detections. |
| `get_event_logs` | Recent System or Application event log entries. |
| `scan_threats_and_remote_access` | Other remote-access tools, RDP, ports, firewall, suspicious startup items, local admins, failed logons, risk summary. |
| `check_disk_storage_health` | SMART health, disk type, wear, temperature, disk errors. |
| `check_network_diagnostics` | Adapters, IP, DNS, Wi-Fi, ping, VPN, firewall, proxy; wired or Wi-Fi only. |
| `check_windows_updates_startup` | Updates, pending reboot, BitLocker status, startup programs. |
| `check_performance_services` | Resource pressure, stopped services, crashes and blue screens. |
| `get_safe_mode_job_status` | Status and report of an offline Safe Mode job. |

### Action tools

| Tool | What it does | Destructive |
| --- | --- | --- |
| `fix_print_spooler` | Restarts the Print Spooler. With `clear_queue=true` it deletes stuck print jobs permanently. | Yes, when clearing the queue |
| `run_disk_cleanup` | Deletes files only from an allowlist: user temp, Windows temp, Windows Update cache, Recycle Bin, AI temp folders. Optional browser cache. Optional `browser_cookies=true` deletes browser cookies and signs users out of websites. Deleted files cannot be restored. | Yes |
| `reboot_to_safe_mode` | Restarts the computer into Safe Mode with Networking. Interrupts the user. Requires `confirm=true`. Refused on Wi-Fi only unless `allow_wifi=true`. | Yes |
| `exit_safe_mode_reboot` | Clears Safe Mode and restarts into normal Windows. Requires `confirm=true`. | Yes |
| `restart_device` | Restarts Windows normally. Interrupts the user and closes unsaved work. Requires `confirm=true`. | Yes |
| `run_in_safe_mode` | Restarts into Safe Mode, runs one job (uninstall a program, remove a Store app, or one repair command), and restarts back to normal Windows. Requires `confirm=true`; `dry_run=true` only checks. The repair command option has the same limits as `run_shell_command`. | Yes |
| `run_shell_command` | Runs one PowerShell or CMD repair command on one enrolled computer. See the scope below. | Yes |
| `request_permanent_password_change` | Step 1 of changing a computer's permanent remote-access password: emails a 6-digit code to the account on that computer. Does not change the password. | No (sends an email) |
| `confirm_permanent_password_change` | Step 2: with the correct code, replaces the computer's permanent remote-access password. The old password stops working. Cancelled after 5 wrong codes. | Yes (changes access) |

No tool sends messages to other people, publishes content, or makes payments.

## Scope of run_shell_command

`run_shell_command` is a repair tool for the user's own SeeDesktop computers, not a general-purpose shell.

It can:
- run one PowerShell or CMD command on one Windows computer enrolled in the connected account or a linked customer account;
- change system settings, services, drivers, registry keys, installed software and non-personal files on that computer, as a repair technician would;
- use that computer's internet connection, for example to download an official installer into the SeeDesktop AI temp folder.

It cannot:
- run on any computer that is not enrolled in the account or a linked customer account;
- run on a computer whose owner did not turn on AI access for that computer;
- run at all unless the account owner enabled the separate raw shell permission in the MCP settings (off by default);
- read, copy, move or delete personal user files (Desktop, Documents, Pictures, Videos, Music, Downloads, OneDrive and similar folders), read browser saved passwords, or delete a whole user profile folder. These are blocked even with confirmation;
- format, wipe or repartition a disk unless the user explicitly approved it (`confirm=true`);
- act on the SeeDesktop servers or on the user's Claude app.

Every call, including blocked ones, is recorded in the MCP audit log.

## Safety controls

- Per-computer AI toggle: the account owner decides which computers AI may touch.
- Account MCP permissions: background tools and raw shell access are separate switches; raw shell is off by default.
- Confirmation: restarts, Safe Mode jobs and disk format/wipe commands require explicit confirmation.
- Personal files protection on shell commands.
- Audit log of every MCP call in the account.
- Disconnecting the app in the account revokes its access.

## Data handling

The server receives the tool name and arguments Claude sends (for example a computer ID) and returns diagnostic results or action results from that computer. Results can include computer names, signed-in user names, installed software, services and event log messages. Command text and results are stored with the job and audit records of the account. SeeDesktop does not receive Claude conversation history. Data is handled under the SeeDesktop privacy policy.

## Links

- Homepage: https://seedesktop.com
- Privacy policy: https://seedesktop.com/privacy-policy-2/
- Terms of service: https://seedesktop.com/terms-of-service/
- Help: https://seedesktop.com/help/
- Contact: https://seedesktop.com/contact/

## License

MIT
