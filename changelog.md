# Changelog

Fork of [meshcentral-community/MeshCentral-FileDistribution](https://github.com/meshcentral-community/MeshCentral-FileDistribution),
created for personal use.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [1.3.0]

### Added
- **An "Open File Distribution page" button on the device tab.** It opens the management page (the bulk page) in a new browser tab with the current device already ticked. It is shown only to users who hold `view` at the global level, which is what that page requires; a user who has `view` on the device or on its group alone does not see it. The server decides when the tab is drawn (and again when the page is requested), and the device access answer carries the same information, so the button appears or disappears within a few seconds of a grant or a revoke without reloading. The page is opened by the MeshCentral window itself, because the management page finds MeshCentral through its opener.
- Interface strings for the button (English and Russian).
- `tests/ui.test.js`: the device tab hidden without permission, following grants and revokes, and the new button. Needs `npm install jsdom`; skipped without it.

## [1.2.0]

Security review of the whole plugin. **Update the agent cores afterwards**: the agent module is now 0.14.1.

### Changed (behaviour that is stricter now)
- **Only users who are named in the plugin permissions dialog get in.** A stored Default of "allowed" or "inherited" (saved earlier from the dialog) no longer lets everybody in: for such a permission the user, or one of the user's groups, must be named as allowed on the device, the device group or globally. Full administrators are still let through by MeshCentral's own check. The startup warning stays, and now says what the plugin does about it. Set Default to Denied in the dialog as well.
- **`manage` needs `view`, on the server.** Before, only the interface required both; a crafted message with `manage` alone was accepted. Device access answers never report `manage` without `view`.
- **A user can distribute only files they may read in MeshCentral:** their own My Files folder, or a device group folder on which they hold the "server files" right. Before, any user with `manage` could name another user's private file by its path and have it delivered to a device. Distributions created earlier are not re-checked: review the list of current distributions once.
- **Client paths are checked more strictly.** Control characters (new lines, NUL) and the characters `" < > | * ?` are refused, as they cannot be part of a Windows path and could end a quoted argument (the `\\?\` long-path prefix is still accepted). The domain part of a server path is limited to letters, digits, `_` and `-`.
- Messages from a connection that has no signed-in user are accepted only from an authenticated agent, and only `fetchFile` and `removeResult`. Everything else is dropped. Action names are matched as own properties, so names such as `constructor` can no longer slip through.
- `pluginadmin.ashx?include=1` serves exactly `fdlang.js` from the includes folder; any other name gets 404.
- The unauthorized page falls back to a plain-text 401 when its view cannot be rendered, instead of an error page.

### Fixed (security)
- **Command injection on the device (agent module 0.14.1).** Expanding an archive through PowerShell doubled only the straight single quote, but PowerShell also treats the curly single quotes (U+2018, U+2019, U+201A, U+201B) as quotes, so a file name containing one could run commands as the agent. All four are doubled now. Paths with a double quote, a percent sign or a control character are no longer given to cmd.exe at all (delete, create-folder and expand fallbacks report "unsafe path"), and an archive name starting with `-` is not handed to 7-Zip.
- **Operators in ids.** The id of a distribution to delete came from the browser and went to the database unchecked, so an object such as `{ "$ne": "x" }` was read as a query. Ids must be plain id strings now.
- Text written by a device (`detail`, `clientpath`, module version) is typed, bounded and stripped of control characters before it is logged or stored; the user name in permission log lines is cleaned too. This stops forged log lines and oversized state texts.
- The server-side source path and the delivery state are no longer sent to devices; an agent receives only the destination, the size and the unzip flag.
- A failed insert into the NeDB store threw inside a callback and could stop the whole MeshCentral process; it now rejects normally.
- Errors thrown while handling a browser message are caught for every action, not only for some.

### Removed
- Unused code in `db.js`: `getDBVersion`, `updateDBVersion`, `dbVersion`, `getMapsByServerPath`, `update`. (`getDBVersion` also threw on a database error.)

### Fixed
- The management page's `fdHost()` called itself; it only worked because the error was swallowed.

### Added
- `tests/security.test.js`: permission rules (including a stored Default of "allowed" against a copy of MeshCentral 1.3.1's rules), source-file ownership, id and path checks, the message gate, and the agent's handling of paths. Run it with `node tests/security.test.js`.

### Not covered
- A user with `manage` still writes files as the agent's account and can have archives expanded; that is what the plugin does, see the readme.
- Distributions outlive the grant of the user who made them.

## [1.1.1]

### Changed
- **The File Distribution tab on a device is now hidden from users who are not allowed to use it**, instead of showing a "no permission" notice. The tab is registered on the device's Plugins page only after the server has confirmed `view` for that device. That also covers users who have the plugin permission but not the MeshCentral right to manage computers on the device. If File Distribution is the only plugin tab, the device's Plugins page tab disappears as well.
- On the first look at a device, before the server has answered, the tab stays hidden and appears once access is confirmed. The answer is remembered for the rest of the page session, so the tab is there immediately on later refreshes.
- A grant or a revoke while the device page is open adds or removes the tab within a few seconds, without reloading. If the open tab is removed, another plugin tab is opened, or the device's General page when there is none.
- The periodic access re-check now runs while any device page is open, not only while the tab is on the page, since a hidden tab is not on the page.

### Removed
- The "You do not have permission to use this plugin for this device" notice, the "Checking permissions" notice and the "Check again" link of the device tab.

## [1.1.0]

### Changed: access is now DENIED by default (existing users lose access until granted)
- **After this update nobody can use the plugin until an administrator grants a permission.** The plugin registers two permissions, `view` and `manage`, with MeshCentral's plugin permission system, and both default to **denied**. Open the plugin permissions dialog in MeshCentral and grant them to users or user groups, globally, per device group or per device (most specific wins: device, then group, then global, then the default).
- **Existing users must be granted access.** The earlier unreleased build registered both permissions as *allowed*, so everybody could use the plugin; that is no longer the case.
- `view`: open the File Distribution tab of a device and the management page, and see the distributions. `manage`: add and remove distributions (single device and bulk); it needs `view` as well.
- A user needs the plugin permission **and** the MeshCentral right to manage computers on the device. Both are checked on the server for every request, per device. Whether full site administrators are allowed is decided by MeshCentral's own permission API (in MeshCentral 1.3.1 full administrators always pass); the plugin no longer assumes it and logs `siteadmin` with every decision.
- Anything that cannot be confirmed is refused: an error, a missing API or an unexpected answer means denied. If this MeshCentral has no plugin permission API at all, only full administrators can use the plugin.
- **Check the stored default.** MeshCentral saves each permission's *Default* in the database the first time the permissions dialog is saved, and that saved value wins over the one the plugin registers. If the dialog was saved while the default was *allowed*, users are still allowed without a grant. The plugin logs a warning at startup when it sees this; set Default to Denied for both permissions in the dialog.

### Added
- The device tab asks the server what the user may do on that device before it loads anything, shows a short notice when access is missing, and asks again on every refresh of the device page and every few seconds, so a grant or a revoke takes effect without reloading the page. Users without `manage` get the list read-only.
- The management page needs `view`; while it is open it re-checks access every 20 seconds and says so when access is removed.
- Log lines for every decision (once per user, permission and device per minute for refusals, per five minutes for grants) with user, `siteadmin`, permission, result, what the API returned and which call shape was used, plus one startup line naming the detected permission API.
- Tests: `tests/server.test.js`, `tests/browser.test.js`, `tests/agent_pages.test.js`.

### Fixed (security)
- The old permission check allowed everything when MeshCentral had no permission data for the plugin, and always for full administrators. It has been removed.
- Live map updates were broadcast to every signed-in user, whatever their rights. They now go only to the sessions of users who may view that device.
- The My Devices button setting is sent as "off" to users without `view`, so the button no longer appears for them.
- The device group used for a permission is read from the stored device, never from the browser, so a grant on one group cannot be applied to a device in another.
- A stored client path containing `</script>` could break out of the device page's script block; it is now escaped.
- The agent module (0.14.0) refuses `setMaps`, `addMap`, `removeMap` and `sendFile` when they arrive with a user session id. MeshCentral can forward a browser command straight to an agent without calling the server plugin (and the agent console can run plugin commands), which bypassed every check above. **Refresh the agent cores after updating.**

### Not covered
- Nothing the plugin can see covers a user who already has MeshCentral remote-control rights typing agent console commands for other modules; this only closes the plugin's own commands.
- The device tab's checks run in the browser as well, so they are a convenience; the enforcement is on the server (and, for forwarded commands, in the agent).

## [0.16.0]

### Added
- **Progress bar directly in the device label.** While a file is being sent to a device, the label fills green from left to right and shows the percentage. When the file is delivered, the label becomes fully green — the same look as before.
- In the collapsed distribution row, it is now visible how many devices are currently receiving the file and the average percentage, without expanding the list.
- While a file is actually being transferred, the overview refreshes every 1.2 seconds instead of five, so the progress bar moves smoothly. Once the transfer ends, the refresh rate returns to normal.

### How this is calculated
The progress is taken from the server, not from the device: the server tracks the transfer itself and knows how many bytes it has sent. Because of that, the agent module did not change and no kernel update is required. The value is stored only in server memory, not in the database, and disappears as soon as the transfer ends.

The bar shows what the server has sent, while delivery confirmation still comes from the device after it verifies the file size. So 100% on the bar means “the server sent everything,” while the green label without a bar means “the file is fully present on disk.”

## [0.15.1]

### Fixed
- Rows in the “Current distributions” list did not expand. A distribution is identified by a key built from two paths joined by a null byte, and that key was passed through a markup attribute — but a null byte is not preserved in that transfer, so the value never matched the original. The attribute now carries the row number, and the key is read from the already built list of distributions.

## [0.15.0]

### Added
- The “Current distributions” section now adjusts its height to fit the content by default. Once it is dragged by the corner, the height becomes fixed and is remembered.
- Each distribution is collapsed into a single row. In the “Devices” column, you can see how many of how many were delivered, and if there are errors, how many were not delivered. It expands by clicking the triangle or the same cell; expanded rows are remembered in the browser and survive auto-refresh.
- In the “My Files” tree, each file shows whether it is being distributed. For folders, it shows how many files inside participate in distributions.

### Note
The flag is updated together with the distribution overview, including automatically while files are still in the path. The selected files and expanded folders are preserved.

## [0.14.2]

### Fixed
- **Delivery states were not being saved, and the server log showed `Update document requires atomic operators`.** The state write went directly to the MongoDB driver, bypassing the wrapper that wraps fields in `$set`. MongoDB rejects this update. The call now goes through the same wrapper used by the rest of the plugin.
- State writing is also protected by a try/catch: the driver can report an error by throwing instead of returning a rejected promise, and in that case the normal handling never runs. A state write failure can no longer break the plugin.

## [0.14.1]

### Changed
- Expanded folders are remembered in the browser and restored after distribution and after page reload.
- A folder is identified by its path instead of its index. The index shifted when files were added or removed in “My Files,” causing the wrong folders to expand after those changes.

## [0.14.0]

### Added
- **Files from “My Files” are shown as a folder tree**, rather than a flat list of full paths. Next to each folder name, the number of files in it, including nested ones, is shown.
- Selecting a folder selects all files inside it, including nested folders at any depth. Clearing the selection removes only those files.
- The folder checkbox reflects the contents: checked when everything inside is selected, and shown as intermediate when only part is selected.
- Links for “Expand all” and “Collapse all.” By default, folders are collapsed so a long list does not take over the whole block.

### Fixed
- The literal `\n` appeared under the file list — a leftover from an incorrectly inserted markup string.

## [0.13.0]

### Added
- **In “Current distributions,” it is visible whether each file was delivered to each device.** The device label is colored: green — the file was delivered and confirmed by the device itself, blue — currently being transferred, gray — waiting to be sent, red — not delivered. Hovering shows an explanation and details.
- Next to the number of devices, it now shows how many of them already received the file: “delivered 13 of 16.” This makes it easier to judge when the next batch can be started.
- While something is in the path, the overview refreshes automatically every five seconds and stops once all devices have confirmed delivery.

### How this is determined
- Confirmation comes from the agent, not the server: the device reports success only after verifying the size of the received file against the expected value. So green means “the file is fully on disk,” not “the server finished sending it.”
- A periodic check every 20 minutes confirms the state again, so distributions created before this version will gradually be colored as well, and a file deleted manually on the device will stop being counted as delivered.

## [0.12.0]

### Fixed — important
- **The MeshCentral server could be killed by the system due to memory exhaustion while distributing large files to multiple machines.** The transfer inherited from the original project read the file as a stream and pushed each chunk directly into the agent socket without any control. The disk is fast, the network is slow, so all unsent data accumulated in memory, and hex encoding doubled the size: 61 MB to ten machines meant well over a gigabyte queued at once.
- Transfers are now queued, only two run at a time, and the next chunk is read only after the socket has drained. If the MeshCentral version does not report socket depth, a fixed pace is used; the amount of memory used is limited in both cases.
- Transfer stops immediately when the agent disconnects, and the queue continues to work.
- A repeated request for the same file to the same device is ignored while the transfer is ongoing or waiting in the queue.

### Measured
On a sample: a 6 MB file sent to ten machines. The old approach kept around 120 MB in memory; the new one keeps about 4.3 MB for the same volume of transferred data. Memory usage is now almost independent of file size and the number of machines.

## [0.11.0]

### Added
- **The destination directory is created on the device if it does not exist.** Previously, sending to a non-existent folder simply failed: the write crashed, and the log only showed `write failed`.
- The entire missing hierarchy is created, not just one level: for `C:\install\deep\nested`, all three folders are created.
- The directory is prepared ahead of time when the distribution is received, rather than at the moment the first chunk is written. This matters when the agent does not have `mkdirSync` and must call a system command instead: it is asynchronous, and the extra time comes from fetching the file from the server.
- Right before the actual write, the directory presence is checked again. If it is still missing, the transfer stops with a clear reason in the report instead of a write error.

### Notes
- Network paths are handled correctly: `\\server\share` is left alone, and only nested folders inside the share are created.
- A failure to gain permission to create the folder does not crash the module: the reason is written to the log, and a fallback attempt is made with a system command.

## [0.10.7]

### Fixed
- **The button on “My Devices” disappeared after a normal page refresh.** The actual cause was different from what was assumed in 0.10.6. On startup, the plugin asked the server whether to show the button and inserted it only after receiving the answer. During a page refresh, the request could be sent before the connection to the server was ready, and the answer never arrived, so the button never appeared. “Save” helped because by then the connection was already established.
- The last known setting is now stored in the browser, and the button appears immediately on load without waiting for the server — the same way Quick Commands does it. Requests to the server are retried until a response arrives, and if needed the response corrects the button state.

### About the fix in 0.10.6
The assumption that MeshCentral rebuilds the toolbar was disproved by the Quick Commands code: it inserts the button once and never restores it, yet it still does not disappear. The observer from 0.10.6 remains as a safeguard: it does not interfere and costs only one ID lookup per batch of changes.

## [0.10.6]

### Fixed
- **The distribution button disappeared from the “My Devices” panel.** MeshCentral rebuilds the toolbar when the view, filter, or page changes, and the button was destroyed along with the old markup. The insertion happened only once and was marked with a flag, so the button did not reappear until the page was reloaded. “Save” in the settings only helped because users refreshed the page after that.
  The insertion now checks whether the button is actually present on the page, and a markup observer restores it after each toolbar rebuild. The markup change checks are grouped into a single pass to avoid overloading the page.
- Turning the button off in the settings now removes it immediately, without reloading.
- The “enabled / disabled” state is now tracked against the current group-action button instead of the one that existed before the toolbar was rebuilt.

## [0.10.5]

### Fixed
- **Unpacking did not start even though the flag was received and the file arrived intact.** The call was deferred via `setTimeout`, and in the agent environment a timer that nobody keeps a reference to can be garbage-collected before firing — so no log entry ever appeared. It is telling that the original code stores its periodic timer in a module variable for exactly this reason. The deferred call was removed: after the process launch fix in 0.10.1 it was no longer needed, the file was already written and the stream was closed, and the unpacking procedure itself is protected by its own error handling.
- In `filedist.txt`, it is now clear exactly what was saved for each distribution (`stored map ... unzip=true`) and which flag value passed the check before unpacking.