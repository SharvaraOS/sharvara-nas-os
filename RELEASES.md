# Release notes

## 2.3.57 RC

*29 December 2026*

New: Controllers Plugin (Read-Only): Displays your RAID and HBA controllers along with their attached drives, without modifying controller configurations.

New: Controller Temperature Monitoring & Alerts: Optional monitoring via the Controllers plugin adds temperature graphs under Reporting, a status panel on the Overview, and notifications for overheating or controller warnings. (Validated on HPE Smart HBA; LSI/Broadcom cards are not yet tested.)

New: Extended Plugin UI Capabilities: Plugins can now render data tables and accept file uploads.

New: Elevated Plugin System Permissions: Plugins can request full system privileges, requiring explicit confirmation by typing the plugin's name. Such plugins remain isolated from Sharvara and other plugin data—this safeguard protects against accidental mistakes rather than malicious plugins.

Change: Overview Layout Refinements: Repositioned Disk I/O between storage health and disk health, allocated more horizontal space to disk usage next to network interfaces, and enabled scrolling for long lists.

Fix: Automatic Spindown Wake-Loop Protection: Drives that repeatedly wake on their own are now kept running. The disk window now displays a counter of unexpected wake-ups without read/write activity.

Fix: SAS Health Metric Retention: Prevented the last recorded health reading of a SAS drive from being lost while the disk is spinning up or spinning down.

Fix: Sleeping Disk Status Display: Disk settings now accurately reports sleeping drives as asleep, including drives not directly spun down by Sharvara.

## 2.3.56 STABLE

*28 December 2026*

New: Unified Disk Details Window: Click any drive to view its details, health metrics, self-tests, and spindown status in a single window.

New: Consolidated Disk Settings: The Storage page now lists all drives in one unified view with direct access to per-disk settings.

New: SAS Link Diagnostics: For SAS drives, the disk window now displays link speed and error counters to help identify faulty cables or drive bays.

Improvement: Spun-Down Disk State Persistence: Sleeping drives are now clearly labeled as asleep, and their last recorded metrics are preserved across service restarts.

Fix: Web Terminal Stability: Resolved an issue where the web terminal could close immediately after opening.

Change: Dashboard Component Updates: Updated underlying components of the web dashboard.

## 2.3.55 STABLE

*28 December 2026*

New: Disk Spindown: Spinning SATA disks can now be stopped after a chosen time without use, per disk, on the Storage page. SAS disks, SSDs and the system disk are not included.

New: API Keys: Scripts and monitoring tools can now read the state of your NAS with a read-only key, made under Settings.

Change: License 1.2: The source code of the web dashboard is now published as open source (AGPL-3.0).

## 2.3.54 STABLE

*26 December 2026*

New: Maintenance Tasks in Job Center: Nightly maintenance and extra sync runs now appear in the top job list while active. The extra sync is only listed when there are pending changes to synchronize. The job list retains up to 20 completed tasks for a maximum of two days.

Improvement: Extra Sync Status & Timezone Formatting: The Maintenance page now indicates when an extra sync is running and displays the time of the last run in your local timezone.

Fix: Overlapping Scheduled Maintenance Handling: When a scheduled sync or maintenance task triggers while another SnapRAID operation is already running, it is now cleanly skipped rather than logged as a failure.

Improvement: Clearer App Update Action Label: Renamed the per-app Check for updates button to Download updates to accurately reflect that it also downloads the newer image version.

Improvement: Update Progress Messaging: Refined the status message displayed while system services restart during an OS update.

## 2.3.53 STABLE

*24 December 2026*

Fix: Snapshots Made Before App Updates: With automatic snapshots switched off, new snapshots made before an app update are now cleaned up too: after your maximum age, or after 30 days if none is set. You can delete older ones on the Snapshots page.

Improvement: Recognisable Snapshots: New snapshots made before an app update are marked "app update" in the list.

Fix: Update Notice After Updating Several Apps: "Update available" no longer stays behind when you update several apps at the same time.

## 2.3.52 STABLE

*21 December 2026*

This is the first stable release of Sharvara NAS OS.

Security: Re-Authentication for Exposure Changes: Disabling the firewall, exposing a service publicly, allowing external (non-LAN) addresses, or assigning a public address or token to an app now requires password re-authentication if your session is not recent.

Security: Purge of Superseded App Secrets: Previous secret values are now permanently discarded rather than retained when updating an application's configuration.

Fix: Premature Change Confirmation Safeguard: When modifying network, firewall, access, or domain settings, the Confirm button now remains disabled until the new configuration is actively applied, preventing automatic rollback safeguards from being bypassed by confirming too early.

Improvement: Stable Update Channel: This update moves systems on Early Adopter to General once. To keep receiving release candidates, select Early Adopter again.

## 2.3.51 RC

*20 December 2026*

Security: Recycle Bin Folder Protection: Each user's recycle bin directory is now pre-provisioned in advance, preventing one user from claiming another user's folder. Pre-existing claimed folders are automatically quarantined rather than reused.

Security: Recycle Bin Removal Confirmation: Permanently deleting files or emptying a recycle bin now displays a summary of affected items first and requires password re-authentication if your session is not recent.

Security: Recycle Bin Clock-Jump Safeguard: Forward system clock jumps no longer trigger immediate bulk deletion of recycle bin contents. Retention cleanup now tracks actual elapsed time and emits a notification if abnormal clock drift is detected.

Security: Firewall Fallback Protection: Corrupted firewall configurations no longer leave the NAS unprotected after a reboot. The system now falls back to the default firewall ruleset and logs the underlying cause.

Security: App Settings & Update Check Isolation: The web interface can no longer read raw application settings or authentication tokens. Additionally, the app update checker now executes with restricted privileges and no longer downloads container images.

Fix: Firewall Rule Enforcement on Active Connections: Newly applied firewall rules now terminate matching established connections and apply directly to container-published ports. Outbound traffic initiated by the NAS itself remains unaffected.

Fix: IPv4-Mapped IPv6 CIDR Parsing: Ranges specified in IPv4-mapped IPv6 notation (e.g., ::ffff:10.0.0.0/104) are now properly evaluated as their corresponding IPv4 subnets.

Fix: App Update Check Reliability: Prevented the update check from running post-update when disabled, isolated unresponsive registries so they no longer stall checks for other apps, and resolved notification failures caused by oversized message payloads.

Fix: Post-Update Health Check Log Noise: Resolved an issue where the post-update health check triggered false unauthorized access warnings in the system log.

Improvement: Firewall Listening Tab Visibility: Container-published ports now explicitly display which networks or hosts are permitted to reach them.

Improvement: Firewall Warnings & Audit Logging: Added a warning when a rule exposes a port publicly, updated the audit log to specify exact changes made, and clarified in the help text that custom rules do not apply to traffic from local containers or virtual machines.

Improvement: Recycle Bin Restore Preview: Restoring an entire user folder now previews the destination paths beforehand and lists any missing parent directories that were recreated afterward.

Improvement: Recycle Bin Cleanup Efficiency: Purging large recycle bins now operates with a bounded, fixed memory footprint and automatically removes orphaned empty folders not linked to any account.

## 2.3.50 RC

*20 December 2026*

New: Per-Share SMB Recycle Bin: Deleted files can now be retained per SMB share and restored directly from Shares → Recycle bin. Disabled by default; retained files are organized in per-user directories for 30 days (configurable), with total recycle bin usage per pool automatically capped below 50% of pool capacity.

Change: Atomic Cross-Disk Moves on Cacheless Pools: On storage pools without a write cache, moving a file into a directory that exists only on another disk now performs an atomic rename rather than a copy-and-delete operation. Required for recycle bin support; applies to both new and existing pools.

Improvement: Backup Task Exclusions: rsync and cloud backup tasks now automatically exclude SMB recycle bin directories.

Improvement: Expanded VM Virtual Disk Limit: Increased the maximum number of virtual disks per virtual machine from 4 to 16.

Security: Docker Engine 29.10.2 & containerd 2.4.3: Updates Docker Engine with BuildKit 0.35.2 security fixes (CVE-2026-147362 through CVE-2026-147369 and CVE-2026-148832) and patched Go networking libraries (CVE-2026-97044, CVE-2026-97047). containerd 2.4.3 updates runc to 1.5.3 and resolves image pull reliability issues.

Improvement: Let's Encrypt DNS Client (lego 5.10.3): Updated lego to 5.10.3, resolving ZeroSSL authentication and account removal issues.

## 2.3.49 RC

*18 December 2026*

- Fix: Protection Card Initial State: Resolved an issue where the Protection dashboard card remained stuck on Being calculated indefinitely when no storage pool was configured.
- Fix: Stale Protection Sync Metrics: The Protection card now displays an explicit status error when changes since the last sync cannot be verified, rather than displaying outdated figures.
- Fix: Unmounted Disk Warnings on Protection Card: Added an explicit warning when a data or parity disk is unmounted, preventing the Protection card from falsely reporting All covered or flagging missing files as deleted.

## 2.3.48 RC

*17 December 2026*

- New: Disk Self-Tests in Storage UI: The Storage page now displays the latest test result, most recent extended self-test, and real-time progress for active tests per drive. Short and extended self-tests can be initiated or aborted manually. (Requires drive-level self-test support.)
- New: Self-Test Health Monitoring & Recovery: Generates a notification if any drive goes more than seven days without a completed, passing self-test. Stale or interrupted test locks (e.g., following an unexpected power loss) are automatically cleared so scheduled runs resume reliably.
- Improvement: Staggered Monthly Extended Self-Tests: Extended disk self-tests now run monthly on staggered days per drive rather than concurrently across all drives every week, reducing sustained array load. Custom user-defined schedules are preserved.
- Fix: Unintended Maintenance on System Boot: Resolved an issue where storage maintenance tasks (sync and scrub) triggered automatically on every reboot. Maintenance now runs strictly on its configured schedule or when initiated manually.

## 2.3.47 RC

*16 December 2026*

- New: Per-App Settings & Secret Redaction: Cards of supported apps (currently ngrok) have a Settings action for post-deployment configuration adjustments; the token is not shown again after saving. (Applies to applications installed from this release onward.)
- New: Hardened ngrok Tunnel Management: Added support for configuring public ngrok endpoints with an explicit confirmation prompt. A public address can only be saved with an authentication token filled in, and exposure of the management dashboard and reserved system ports is blocked automatically.
- Improvement: Kernel Upgrades via "Update All": The Update All action now includes available Linux kernel updates while strictly preventing package removals to preserve system stability.
- Fix: Stale Update List Entries: Resolved an issue where previously installed updates remained listed as pending in the update overview.

## 2.3.46 RC

*15 December 2026*

- Improvement: Decouples web UI startup from container initialization to accelerate boot and shutdown times, consolidates multi-container applications into unified dashboard cards, and introduces Docker build cache pruning.
- Improvement: Early Web UI Availability on Boot: Decoupled web interface initialization from the Docker daemon startup sequence. The dashboard is now reachable immediately after core OS boot, while the Docker view displays an active initialization state until the daemon is ready.
- Improvement: Accelerated Shutdown & Console Service Telemetry: Resolved a 30-second shutdown stall caused by virtual machine lock contention. Replaced the shutdown splash screen with live service termination output on the local console for real-time diagnostics (the splash screen remains configurable via boot parameters).
- Improvement: Coordinated Container Shutdown Lifecycle: Integrated application stack shutdown directly into the Docker daemon stop sequence to ensure concurrent, orderly container termination on reboot or power-off, with automatic restoration on boot. Manually restarting the Docker service now triggers a brief restart of running containers.
- New: Unified Multi-Container Application Cards: Consolidated multi-service deployments (e.g., Immich server, machine learning, cache, and database containers) into a single application card displaying aggregate container status, web endpoints, update indicators, and lifecycle controls. Clicking a card exposes individual container states; cards now render in a dynamic column layout to eliminate vertical grid gaps.
- New: Docker Build Cache Pruning: Added a build cache cleanup utility under Docker → Manage that calculates reclaimable storage prior to purging unused build layers while preserving existing images, containers, and persistent volumes.
- Improvement: Reduced Omada Controller Stop Timeout: Lowered the default container stop timeout for new Omada Controller deployments from 60 seconds to 25 seconds to expedite system shutdowns; existing deployments retain their configured timeout.

## 2.3.45 RC

*15 December 2026*

- Improvement: This release introduces daily update checks for installed apps, streamlined per-app graphics card selection, optional removal of an app's own data together with the app, PhotoPrism in the App Store and a fix for the Immich startup problem.
- New: Daily App Update Checks: Sharvara now checks the registries where your apps are published once a day, in the background, for newer versions, without downloading anything in advance. Apps with an update show an Update available badge and trigger a notification. You can switch the daily check off or run it right away with Check now.
- New: Optional App Data Removal: When you remove an app you can now also delete its own configuration and database folders. The option is off by default. Before anything is removed, Sharvara shows exactly which folders will be deleted and how large they are, and you confirm by typing Delete. Your personal files, such as photos, videos and downloads, are never touched. This applies to apps installed from this release onward.
- New: PhotoPrism in the App Store: Install PhotoPrism with its own database and automatically generated passwords to organize and search your photo library.
- Improvement: Context-Aware Graphics Card Selection: The graphics card option is now only shown for apps that can use one, and only offers the makes that app supports. For Immich and Ollama, choosing a card automatically downloads the matching accelerated version of the app, and choosing none restores the standard version.
- Improvement: Clearer Protection Card: On the dashboard, everything that is protected only by the mirrored cache is now grouped under a single heading, so genuine gaps in protection stand out immediately.
- Fix: Immich Startup: Immich could not start because its database lacked a required extension. The App Store version now uses the database image that Immich requires and waits until it is ready before starting the app.

## 2.3.44 RC

*14 December 2026*

- Improvement: This release makes the GPU passthrough page clearer, introduces version 1.1 of the license agreement, adds more complete license information for the software included with Sharvara and corrects two app descriptions in the App Store.
- Improvement: Clearer GPU Passthrough Page: The texts on the GPU page are clearer and use consistent wording, and when a graphics card shares an IOMMU group with another device, the message now names that device and suggests another PCIe slot.
- Improvement: License Agreement 1.1: The agreement now names the copyright holder, explains how apps, containers, plugins and virtual machines made by others are treated, and describes how update checks and other outgoing connections work. The new version is announced on the download page and applies to this release and later ones.
- Improvement: Complete License Information: The overview of the licenses of the software included with Sharvara now also covers Caddy, Docker, the firmware packages and the app icons.
- Improvement: Clearer App Descriptions: The notes for Ollama with Open WebUI and for BentoPDF now only state what has been verified.

## 2.3.43 RC

*13 December 2026*

- Improvement: This release expands the app store with new apps, simplifies updating Sharvara from the Updates page and makes the Firewall page easier to navigate.
- New: Expanded App Store: Added Ollama with Open WebUI for running AI language models on your own NAS, Stirling PDF and BentoPDF for working with PDF files, Actual Budget for personal finance and Linkwarden for saving and organizing links.
- Improvement: One-Click Sharvara Updates: Updating Sharvara from the Updates page now takes a single action, from checking for the update through to the install confirmation.
- Improvement: Organized Firewall Page: The Firewall settings are divided into tabs for services, plugin interfaces, custom rules and listening ports, while the apply controls remain visible on every tab.

## 2.3.42 RC

*13 December 2026*

- Improvement: This release streamlines system update management, strengthens storage pool safeguards, and improves reliability across mirrored cache configurations and snapshot replication tasks.
- Improvement: Streamlined Update Workflow: Consolidated Sharvara and system updates into a single trigger on the Updates page, with update history relocated to a dedicated view.
- Improvement: Complete Mirrored Cache Visibility: Enhanced the cache overview interface to enumerate every individual disk within a mirrored cache pool.
- Improvement: Faster Snapshot Replication Initialization: Optimized pre-flight scanning to significantly reduce startup latency when replicating folders with high snapshot counts.
- Fixed: Safeguarded Active Pools: Added validation checks to block accidental removal of pools with associated shares.
- Fixed: Mirrored Cache Reboot Recovery: Fixed a state-restoration bug where mirrored cache member disks were not properly reassembled following a system restart.
- Fixed: Graceful Replication Termination: Ensured stopping or restarting a replication task cleanly terminates active processes so subsequent runs resume reliably.
- Fixed: Transactional User, Group & Share Updates: Implemented full rollback handling when modifications to users, groups, or shares fail, preventing inconsistent configuration states.
- Fixed: Reliable GPU Assignment for Apps: Fixed an error that prevented a GPU from being assigned to an app, such as Jellyfin.

## 2.3.41 RC

*12 December 2026*

- Improvement: this maintenance release addresses status-reporting inaccuracies and improves logging behavior during SnapRAID parity synchronization tasks.
- Improvement: cleaner system logging. Redundant error logging is suppressed while a sync operation is actively running, preventing log bloat and improving the readability of diagnostics.
- Fix: false lock errors on startup. Starting a sync immediately after loading the dashboard no longer results in a "SnapRAID is already in use" error.
- Fix: accurate job completion states. A sync process that fails to initialize is now properly marked as failed rather than completed.

## 2.3.40 RC · security

*12 December 2026*

- Security: system-wide hardening of disks and shares, the cache mover, replication between NAS systems, apps, plugins, updates and the web interface.
- Improvement: updated the DNS validation component for Let's Encrypt certificates.
- Fix: loading the protection overview while a sync or check starts no longer causes conflicts. SnapRAID now returns a clear message when it is busy.
- Fix: a Docker component is now checked before it is updated, like the rest of the system.
- Fix: the "Something wrong after the last update?" message no longer stays forever, and has an option to keep the installed update.

## 2.3.39 BETA

*11 December 2026*

- New: NVMe-oF. Give another computer a fast network disk from an extra pool, with a key per client. Under Shares.
- Fix: turning NFS off no longer leaves a background service using a lot of processor time.
- Fix: deleting an iSCSI volume while its pool is not mounted no longer leaves the file behind.

## 2.3.38 BETA

*10 December 2026*

- Fix: apps that use an NVIDIA graphics card could fail to start after a driver library update until the NAS was restarted. This is now handled automatically.
- Fix: the NVIDIA persistence service now starts correctly.

## 2.3.37 BETA

*10 December 2026*

- Improvement: the Legacy driver option now also supports older NVIDIA cards such as the GTX 1060, so AI tools like Ollama can use the GPU.

## 2.3.36 BETA

*9 December 2026*

- Fix: restarting or shutting down the NAS now cleanly releases iSCSI storage before the disks are unmounted.

## 2.3.35 BETA

*8 December 2026*

- Fix: opening the NAS by its name in Windows no longer fails on some networks.

## 2.3.34 BETA

*8 December 2026*

- New: choose copy-on-write for the disk of a new virtual machine (automatic, on or off), also when importing a disk image.

## 2.3.33 BETA

*8 December 2026*

- New: choose how many snapshots are made per day (1 to every hour).
- Improvement: the cloud sync log now shows when a large file is being checked.

## 2.3.32 BETA

*8 December 2026*

- Fix: the last line of the web terminal was cut off.
- Improvement: temperature warnings follow the limit the disk reports itself.
- Improvement: the disk details show each disk of a mirror separately.
- Improvement: old entries in a disk's error log no longer cause a warning.
- Improvement: clearer advice with SMART warnings.

## 2.3.31 BETA

*8 December 2026*

- Fix: Cloud sync, Rsync and Replication over SSH could fail to sign in on a new installation.

## 2.3.30 BETA

*8 December 2026*

- Fix: the NVIDIA driver status was shown incorrectly.
- Improvement: the daily update checks stay quiet when the NAS has no internet connection.

## 2.3.29 BETA

*7 December 2026*

- Improvement: the Access settings are easier to find your way in.
- Improvement: clearer snapshot retention settings.
- Fix: an old rollback notice no longer lingers on the page.

## 2.3.28 BETA

*6 December 2026*

- Feature: the dashboard port can now be changed.
- Feature: PostgreSQL 18, MariaDB, Nginx Proxy Manager and ngrok added to the app store.
- Improvement: Let's Encrypt client updated.

## 2.3.27 BETA · security

*6 December 2026*

- Security: hardened the separation between the web interface and the system services, so a compromised web interface can do less. Your accounts and settings are carried over by the update.
- Security: stricter checks on requests between the components of the system.
- Improvement: safer, more reliable updates.
- Improvement: storage actions that fail halfway are now rolled back cleanly, removing a disk that is not connected asks for confirmation, and long rebuilds are no longer cut off.
- Improvement: the ransomware check is more accurate, and an untrusted cache now raises a notification.

## 2.3.26 BETA

*5 December 2026*

- Fixed: on a NAS where you create the first storage pool (or switch file sharing back on), Windows network discovery (wsdd2) did not start until the next restart, so the NAS did not appear under Network in Windows Explorer. It now starts together with file sharing.

## 2.3.25 BETA

*5 December 2026*

- New: two more ways to get notifications. Telegram: create a bot with @BotFather, enter its token and your chat ID under Settings → Notifications, and press the test button. Webhook: Sharvara sends a message to an address of your choice, for Home Assistant, Gotify, n8n or your own scripts; it carries a title, message, priority, severity, event type, host and time. The bot token, the webhook address and an optional Authorization header are kept secret, like the other passwords. Webhook addresses must be an IP address, not a name ending in .local.
- New: the NAS now shows up under Network in Windows Explorer without any setup (WS-Discovery, the wsdd2 service). New installations have it; on an existing NAS it is installed during this update when the NAS can reach the internet. If that fails the update still completes, and you can install it later with "apt install wsdd2". The firewall service "Network discovery" now also covers the ports it needs.
- Improved: on the iSCSI page, when there is no extra pool yet, the page now says so and has a button that takes you to Extra pools.
- Improved: on the Tailscale plugin page the name is no longer shown twice in the heading, and the service statuses are readable ("starts at boot" instead of "enabled").

## 2.3.24 BETA

*4 December 2026*

- New: iSCSI. Under Shares → iSCSI you can offer a volume as a disk to other computers (Linux, Windows, VMware). "New iSCSI volume" makes the volume and the target in one go; the volumes live on an extra pool. A target is never open to everyone: you name the clients that may connect (by their initiator name), and CHAP with a password is on by default (the password is shown only once). The write cache is on by default for speed; the switch "Safe writes" makes every write go to disk first, which is slower. The firewall has its own iSCSI service (port 3260, by default only your home networks). A target with a connected client cannot be deleted, and a pool that holds iSCSI volumes cannot be wiped.
- New: a power button at the top right of the header, with Restart and Shut down. Each asks for confirmation and tells you what is running and will be interrupted: running tasks, virtual machines, connected iSCSI clients and a disk replacement. After a restart the page waits for the NAS and reloads itself when it is back.
- Extra pools: the monthly Btrfs check now also checks every mounted extra pool, not only the main pool (a pool that is busy with something else is skipped, without an error). On the Snapshots page every extra pool has its own tab, and you can tick several snapshots and delete them at once.
- Improved: taking a snapshot now shows up in the task list in the header, like a sync or a scrub, instead of a card that stayed on the page.
- Improved: the Virtual machines page is calmer, with a card for disk images, a compact "Add VM" wizard and two columns.

## 2.3.23 BETA

*4 December 2026*

- Virtual machines: you can now import a disk image. In the "Add VM" wizard, choose under Disk one of the .qcow2 files in the ISO folder (copy it there through the Isos share). Sharvara converts it to a new virtual disk in the background, with a progress bar and a Cancel button, and then creates the VM. The image file itself is not changed. A few things do not come along from the old machine: the UEFI boot entries (the VM may stop at the UEFI shell until you choose the same firmware as before), the MAC address, and VirtIO drivers for Windows (an imported Windows disk starts on SATA). Images with a backing file, a separate data file or encryption are refused.
- Improved: on the Updates page, when everything is up to date the overview shows only "Everything is up to date." The lines about Sharvara, Debian, Docker and Caddy appear when there is something to update or nothing has been checked yet.

## 2.3.22 BETA

*3 December 2026*

- Improved: the Updates page has one "Check for updates" button, at the top. It checks Sharvara and the Debian, Docker and Caddy updates in one go. Before, there were three buttons, each checking only part of the list, so the overview could say "up to date" while a block below said "not checked yet". The overview now says "not checked yet" for a part that has not been checked.

## 2.3.21 BETA

*3 December 2026*

- New: "Everything at a glance" at the top of the Updates page. It shows whether Sharvara and the Debian, Docker and Caddy updates are up to date, and has one button, "Update everything". Sharvara goes first, because a new release can change which Docker and Caddy versions are offered; when it has restarted, the other updates are next. Each step keeps its own confirmation.
- Fixed: the files that limit Docker and Caddy to the tested versions (added in 2.3.20) could only be read by the system itself. The system always installed the right versions, but "apt" typed by an ordinary user showed a different list. They are now readable by everyone.

## 2.3.20 BETA

*3 December 2026*

- New: Docker and Caddy are now only updated to versions that Sharvara has tested. Until now "Install updates" took whatever version the Docker or Caddy repository offered that day. Each Sharvara release now carries the tested versions, and the Updates page offers exactly those. A newer version appears after a later Sharvara update, once it has been tested. Debian's own updates (including the automatic security updates) work as before. If a NAS already has a newer version than the tested one, nothing is changed or downgraded.
- New: put Docker or Caddy back after an update. Before an update the versions are written down; if one of them changed, the Updates page shows what changed and a "Put back" button, with a confirmation. The offer disappears by itself when the versions match again. Putting Docker back restarts its containers.

## 2.3.19 BETA

*3 December 2026*

- Fixed: a share on the ISO folder of the virtual machines became read-only after an ISO was uploaded on the VM page. The folder now keeps the same rights on every disk (also on the cache), the group may write, and nothing that was set before is taken away. This is repaired by itself for existing installations when the system starts.
- Fixed: an ISO uploaded on the VM page could be read through a share, but not renamed, overwritten or deleted. It now belongs to the group "users", so SMB users can manage it.
- New: delete an ISO on the VM page. A VM that has the ISO attached keeps it: the message names the VM. The confirmation also says what the next sync will see, because a large ISO on a small pool can be more than the limit of the Safety Engine.
- New: tick several snapshots and remove them in one go, under Snapshots. "Select all automatic" leaves the manual ones alone.
- The message for a folder name that is not allowed now says which characters are allowed (letters, digits, _ - and .). Adding a guest share with write access warns that guests can only write when the folder allows it for everybody.
- Replication to a second NAS now has its own tab under Data protection, next to Snapshots, Rsync and Cloud sync. It used to sit at the bottom of the Snapshots page. Nothing about it changed: your settings and schedule stay as they were.

## 2.3.18 BETA

*1 December 2026*

- New: wipe the disk of an old RAID, LVM or swap. In the pool wizard, under Storage > Disks & array and under Storage > Extra pools, such a disk now gets a Wipe disk button, as long as nothing of it is in use. An LVM volume group that is switched on is switched off first, only when none of its volumes is mounted or open. Encrypted (LUKS) disks stay refused.
- Fixed: adding or removing a disk that took longer than 30 seconds (a large or slow disk) failed and could leave a mount outside the pool. It now gets up to 100 seconds, and a failure is always rolled back properly.
- Fixed: the optional step "a separate pool" at the end of the pool wizard did not offer the Wipe disk button when only disks with old data were left. The list of old disks no longer shows twice.
- The dashboard now fits a phone: the menu opens with the menu button at the top left, and pages no longer run off the screen sideways (checked at 390 and 820 pixels wide).
- Fixed: after a new installation on a virtual machine with a QXL graphics card, system messages appeared between the questions of the first start. This concerns new installations only.
- New: bonding and VLANs under Settings > Network. Combine network cards into a bond (failover, LACP, balance-alb, balance-xor), make a VLAN on a card or a bond, and put a bridge for virtual machines on a card, a bond or a VLAN. A change to a bond or VLAN has 180 seconds to be confirmed, otherwise it is rolled back. LACP is not tested yet (it needs a switch that supports it); failover and the other modes, VLANs and a bridge on a VLAN were.
- Fixed: the first card of a bond did not keep its name. The network files are now also written so that they survive a power cut right after a change; an unconfirmed change after a hard restart was sometimes not rolled back.

## 2.3.17 BETA

*1 December 2026*

- Fixed: in a virtual machine with a QXL graphics card (for example on TrueNAS, Proxmox or virt-manager) the screen could freeze and restarting the NAS then hung. Sharvara now turns the QXL driver off; a real computer is not affected.
- This takes effect after the next restart: restart the NAS once after the update. If the screen is already frozen, that restart can hang too; stop and start the virtual machine instead.
- On a TrueNAS virtual machine the screen kept working with the driver off and the NAS restarted normally again. The freeze itself could not be reproduced for testing.

## 2.3.16 BETA

*1 December 2026*

- New: import a disk that already holds files, for example from Unraid, without formatting it (XFS or Btrfs). Go to Storage > Disks & array > "Import a disk with files". Parity protects the files only after the next sync. A parity disk is always formatted. Imported XFS disks have no snapshots or Previous Versions. Tested in a virtual machine, not with disks from a real Unraid system: keep a copy of anything you cannot lose.
- Network cards keep their name when a card is added or removed: the NAS now recognises them by their MAC address. After the update the NAS rebuilds its boot image once.
- Fixed: saving SSH keys under System > Settings > Access failed.
- Fixed: after replacing a disk, adding or removing a disk failed until the NAS was restarted.
- Replacing a disk: the preview now refuses a new disk that still has partitions (with a button to wipe it), and a second replacement until a sync has run.
- Apps: the graphics card choice is now behind a button on the app card.
- Snapshots: browsing, restoring and deleting now open right under the chosen snapshot.
- GPU passthrough has now been tested with a GeForce GTX 1060.
- System > GPU: a link to the NVIDIA driver profile when no NVIDIA card is recognised.

## 2.3.15 BETA

*1 December 2026*

- New: GPU passthrough. Note: it has been tested with an emulated graphics card only, not yet with a real one.
- Virtual machines: give a graphics card to a VM. First set the card aside under System > GPU, restart the NAS, then choose it under GPU in the VM. VT-d (Intel) or AMD-Vi (AMD) must be on in the BIOS.
- Virtual machines: choose the number of virtual CPUs, cores and threads. CPU mode (Host Passthrough or Host Model) and CPU set are now in plain view. New VMs get one virtual CPU with several cores.
- Virtual machines: choose fixed memory or balloon memory with a minimum and a maximum.
- Fixed: a balloon VM stayed at its minimum memory instead of growing. For an existing balloon VM: with the VM off, open Edit and apply the offered change.
- Virtual machines: new options "Hide from MSR" and "Ensure Display Device".
- NVIDIA: an explanation of Secure Boot, and how to enroll the key of the driver, under the GPU pages.

## 2.3.14 BETA

*29 November 2026*

- Fixed: switching SMB off, and switching some services on or off, failed with "Read-only file system".
- Fixed: after switching SSH off, it could not be switched on again until the NAS was restarted.
- Apps: the card of a running app now has an "Open" button to its web page. This includes apps that run on the network of the NAS itself, such as Home Assistant, Plex, Jellyfin and Omada, which had no link before. Apps you already installed get it too.
- Apps: ports without a web page, such as SSH for Gitea, no longer get a link for apps from the app store.
- For your own stacks you can name the web page with a label in the compose file, for example sharvara.webui: "8123".

## 2.3.13 BETA

*29 November 2026*

- Storage: a new "Wipe disk" button makes a disk with old data usable in the pool wizard and for extra pools. It shows what is on the disk first and asks you to type the serial number. Disks that are in use, and old RAID, LVM or swap disks, are never offered.
- HTTPS with your own domain: the Let's Encrypt client lego is updated from 5.6.0 to 5.8.1.
- Texts: cloud sync names the storage it supports (S3-compatible, WebDAV, SFTP), and references to the old "Pool" menu now say "Storage".

## 2.3.12 BETA

*29 November 2026*

- Extra pools: while this tab was open, the page kept reloading the snapshot list and everything else without end, and filled the audit log. Fixed.
- Notifications: "security update(s) available" no longer counts as new on the bell once those packages are installed (after the next search for updates), and "Restart needed" once the NAS has been restarted.

## 2.3.11 BETA

*29 November 2026*

- Dashboard, data protection and cache page: files that stay on the cache (such as app data and VM disks) are no longer announced as waiting for the Mover or for SnapRAID.
- Protection card: "cache only" folders of your own are now listed with what protects them. On a cache with only one disk they are shown as at risk, so the protection status can turn red after this update.
- Notifications: the message about a new version no longer counts as new on the bell once that version is installed.

## 2.3.10 BETA

*28 November 2026*

- Mover: much faster with many small files (about 20 times faster in a test with 3000 files). It now shows how many files it has copied so far.
- Safety: after the nightly maintenance and the extra sync, the Mover did not see files that Samba, containers or virtual machines had open, and could remove the cache copy of such a file after the sync. It now sees them, and stops without removing anything if it cannot.
- Maintenance: on a new pool with empty data disks the check (scrub) no longer reports a failure.
- Storage: a mirrored cache or extra pool with disks of different sizes now shows the space that can really be used.

## 2.3.9 BETA

*28 November 2026*

- Updates: the Early adopter profile will also offer stable versions, so testers move on to the stable version by themselves.
- Updates: a list with an entry this system cannot use no longer blocks all other updates.
- Installation image: the update profile of a new installation follows the kind of version of the image.
- Includes the security fixes of 2.3.6. Coming from 2.3.5 or older: read those notes too.

## 2.3.8 BETA

*28 November 2026*

- License added: Sharvara NAS OS is free to use, closed source. The text is in /usr/share/sharvara/LICENSE, the licenses of the libraries used in THIRD-PARTY-NOTICES.md next to it.
- Includes the security fixes of 2.3.6. Coming from 2.3.5 or older: read those notes too. Dockge now only opens for an administrator who is signed in with two-step verification.

The web server restarts: the dashboard is gone for a few seconds.

## 2.3.7 BETA · security

*28 November 2026*

- Includes the security fixes of 2.3.6. Coming from 2.3.5 or older: read those notes too. Dockge now only opens for an administrator who is signed in with two-step verification.
- Updates: BETA versions are now also offered on the Early adopter profile.
- Preparation for longer validity of the update list and the plugin catalog.
- Installation image: the temporary installer password no longer exists after installation, and downloads that go into the image are checked.

The web server restarts: the dashboard is gone for a few seconds.
