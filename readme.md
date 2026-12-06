# MeshCentral-FileDistribution-Fork

Distribute files from the **My Files** section to end devices.

This is a fork of [meshcentral-community/MeshCentral-FileDistribution](https://github.com/meshcentral-community/MeshCentral-FileDistribution),
**made by a non-programmer with the help of Claude, for personal use**. It is published as is, with no
warranty and no commitment to support. If it is useful to someone else, good,
but it was not designed as a replacement for the original for a wide audience.

The community repository is itself a fork of
[ryanblenis/MeshCentral-FileDistribution](https://github.com/ryanblenis/MeshCentral-FileDistribution)
and exists to preserve the code, not to develop it: it has no changes of its own.
So the problems of the original, which has not been updated since 2021, are still there,
in particular the plugin does not work in MeshCentral's modern theme.

The author of the original work is Ryan Blenis.

## What changed

**Works in the modern theme.** The original showed dialogs through
`parent.setDialogMode()`. In `default3.handlebars` that function is called without
errors but the window is never shown, so the `[+]` button looked dead. This fork
draws its own modal windows inside its own iframe and does not depend on the
internals of the theme.

**Closed a permissions hole.** In the original, `serveraction` checked nothing:
any authenticated user could send a message by hand and distribute an arbitrary
file from the server to an arbitrary device, including devices they cannot see.
Now every action checks the rights on the specific node.

The full list of changes is in [changelog.md](changelog.md).

## Installation

Plugins must be enabled in `meshcentral-data/config.json`:

```json
"plugins": { "enabled": true }
```

Then **My Server → Plugins → Download plugin** and the manifest address:

```
https://raw.githubusercontent.com/Avtomax88/MeshCentral-FileDistribution-Fork/main/config.json
```

`shortName` stayed `filedist` and the database collection is still `plugin_filedistribution`,
so existing distributions are kept when you move from the original or from the
community version. You cannot install two of them at the same time: they would take the same folder and the same
database collection.

After installing, **update the agent cores**: the plugin adds a module to meshcore.

## How it works

Files are distributed from the server to the chosen path on the chosen device. The agent
checks its files every 20 minutes: if a file is missing or its size does not
match, it requests the file from the server. The server also checks the
source files in My Files every 20 minutes and sends the changed ones to the agents that are currently
online; offline ones get the update when they connect.

If the specified folder does not exist on the device, it is created together with all the
missing nesting.

When you delete a distribution you can choose whether to also delete the file from the device. By default
the file stays in place and simply stops being updated. Deletion only reaches
devices that are online right now: an offline device keeps the file but forgets the distribution itself
the next time it connects.

Exactly one file is deleted, at the path taken from the database. The browser does not send the path, so it
cannot be substituted. Before deleting, the agent compares the file's size with the one that
was distributed: if the file on the device was replaced or changed, it stays
in place. The reason for refusing is written to the agent's debug log.

## Bulk distribution

The page **My Server → Plugins → File Distribution** lets you distribute a file to
several devices at once and shows all existing distributions.

Devices are selected with filters by state (all, online, offline), by group,
and by a name search. The "select shown" and "clear shown" buttons act
on the current filter result, so you can build a selection in parts.

The device list comes from the interface, but the server makes the decision: rights on
each node are re-checked before writing, and unavailable nodes are skipped
silently. Distributing the same file to the same path again does not create a duplicate.

Bulk operations run in batches of 10 nodes so the server is not hung.
The limit is 1000 devices at a time.

The tab on the device page remains for pointed work on a single machine. It has an **Open File Distribution page** button that opens the bulk page in a new browser tab with that device already ticked. The button is drawn only for users who hold `view` at the **global** level, which that page requires (`view` on the device or the group alone is not enough); the server decides this when the tab is drawn and checks it again when the page is requested, and the tab follows a grant or a revoke within a few seconds.

## Interface language

English. The strings live in `includes/fdlang.js`. To add a language, copy the `en` block,
translate the values and add the language name to the list in the settings dialog.
A key without a translation is shown in English, so an incomplete dictionary breaks
nothing. The choice is stored in the browser, is per user, and does not
require administrator rights.

## Permissions

**Access is closed for everyone by default.** After installing or updating, nobody will be able to use the plugin until an administrator grants rights. This is intentional, not a configuration error: existing users must be granted rights.

The plugin registers two permissions in MeshCentral's own plugin permission system. The administrator manages them in the plugin permissions dialog: globally, for a device group, or for an individual device (the most specific level wins: device, then group, then global, then the default value).

| Permission | What it allows |
|---|---|
| `view` | Open the File Distribution tab on a device and the bulk distribution page, see the list of distributions |
| `manage` | Add and remove distributions (for one device and in bulk). Needed together with `view`: the server refuses `manage` on a device where `view` is not granted too |

For an action on a device **both** conditions are needed: the plugin permission for that device **and** the MeshCentral right to manage computers (`MESHRIGHT_MANAGECOMPUTERS`) on the group or the device itself. The server re-checks them on every request and for every device; anything that could not be confirmed (an error, no API, an unexpected answer) is refused. If this MeshCentral version has no plugin permission API, only full administrators can use the plugin. Whether MeshCentral lets full administrators through is decided by its own API (in 1.3.1 it does); the plugin assumes nothing and writes `siteadmin` into every log line.

The bulk distribution page (**My Server → Plugins → File Distribution**, and the button on "My Devices") needs `view` at the **global** level. The device tab also works with rights granted only on a group or a device. Inside bulk operations, rights are checked separately for each device and unavailable ones are skipped.

The tab on a device is hidden until the server confirms that the user may view File Distribution on that device. Without `view` (or without the MeshCentral right to manage computers on the device) the tab does not appear on the device's Plugins page, and when it is the only plugin tab the Plugins page tab is hidden too. The browser asks the server what is allowed on that device on every refresh of the device page and every few seconds, so granting and revoking rights show or remove the tab without reloading the page. Without `manage` the list is shown read-only. The bulk distribution page re-checks access every 20 seconds.

**Only named users get in, whatever the stored default says.** MeshCentral writes each permission's "Default" to the database the first time the permissions dialog is saved, and that stored value is stronger than the one the plugin registers. If the dialog was saved while the default was "allowed" (or "inherited"), MeshCentral on its own lets every user in. The plugin does not accept that: when the stored default is not "denied" it additionally requires that the user, or one of the user's groups, is named as allowed for the permission on the device, the device group or globally (a full administrator is let through by MeshCentral itself and is not affected). At startup the plugin still writes a warning to the log when it sees such a default; set Default = Denied for both permissions in the dialog as well.

In the server log look for the lines `FileDistribution: permission "view" granted to ...` / `refused for ...`: they contain the user, `siteadmin`, the permission, the result and the API call shape. One line at startup names the permission API that was found.

**What the plugin cannot guarantee.** MeshCentral can forward a command from the browser straight to the agent (`routeToNode`) without calling the plugin's server part, and the agent console lets a user type module commands. For this reason the agent module (0.14.0 and later) refuses `setMaps`, `addMap`, `removeMap` and `sendFile` that arrive with a user session id, and accepts them only from the server part. For this, **update the agent cores** after updating. Other agent console commands typed by a user who has remote control rights on the device are not restricted by the plugin: those are MeshCentral rights, not the plugin's. The checks in the browser tab are a convenience; the server and the agent do the enforcing.

How to check on your own server: after restarting MeshCentral press Ctrl+F5 (the browser caches the plugin's client code, and an old tab does not check rights at all). Then check that the permissions `File Distribution: view` and `File Distribution: manage` appeared in the permissions dialog. The tests in `tests/` run against stubs and do not verify this (`tests/security.test.js` checks the permission rules, the source-file rule and the agent's handling of paths; `tests/ui.test.js` checks that the device tab and the button follow the permissions and needs `npm install jsdom`, otherwise it is skipped; run them with `node tests/security.test.js` and `node tests/ui.test.js`).

## Known limitations

Some of them are inherited from the original and are not fixed in this version.

- **Files are compared by size, not by hash**, because MeshAgent has no
  convenient hashing. A change to a file that does not change its size will not be
  noticed. Work around it by putting a version in the file name.
- **Transfer is inefficient**: the file is read as hex, which doubles the volume on
  the wire. There is flow control, though: two transfers run at a time,
  each waits for the socket to drain, so server memory use stays moderate
  regardless of file size and the number of machines.
- **What `manage` means.** A user with `manage` on a device writes files, as the agent's account (normally SYSTEM), to any path on that device, replaces files that are already there and can have an archive expanded. That is the plugin's purpose, so grant `manage` as you would grant remote control. The plugin still asks for MeshCentral's "manage computers" right on the device on top of it.
- **Source files.** A user can only distribute files MeshCentral itself lets them read: their own My Files folder, or a device group folder on which they hold the "server files" right. Distributions that were created before this was enforced are not re-checked, so look through the list of current distributions once and remove any that point at a file of somebody else.
- **Distributions outlive the grant.** A distribution is state of the plugin, not of the user who created it. Revoking `manage` stops a user from adding or removing distributions; the ones already in place keep being kept up to date on the devices.
- The overview lists the source path of every distribution the viewer may see, including a path in somebody else's folder created earlier.
- There is no configuration: the 20 minute interval is set in the code.

## Origin and credits

The plugin is not an independent development. Below is an honest list of what
came from where.

### Taken as code

**[ryanblenis/MeshCentral-FileDistribution](https://github.com/ryanblenis/MeshCentral-FileDistribution)**
by **Ryan Blenis**, Apache-2.0 license. This is the foundation: the idea of the plugin itself, the
project structure, the database layer (`db.js`), the `nemongo.js` shim for
making NeDB compatible with MongoDB syntax, the agent module and the file transfer protocol
between server and agent. Most of the working code is his, including
files where the changes touched individual lines. The author headers in the files
are preserved.

**[meshcentral-community/MeshCentral-FileDistribution](https://github.com/meshcentral-community/MeshCentral-FileDistribution)**
is the community fork this repository branched from. It has no changes of its own;
its purpose is to keep the original available.

**[MeshCentral](https://github.com/Ylianst/MeshCentral)** by **Ylian
Saint-Hilaire**. The plugin runs inside MeshCentral and relies on its hook
system.

### Studied as an approach, no code taken

**[v3DJG6GL/MeshCentral-QuickCommands](https://github.com/v3DJG6GL/MeshCentral-QuickCommands)**
was used to work out how a plugin can add a button to the "My
Devices" panel: hooking into the standard group actions button, getting the checked
devices and tracking its state. The same source gave the understanding of how the server
delivers a reply to the browser. No code was copied; the implementation was written anew.

**[InnovoDeveloper/MeshCentral-ScriptTask](https://github.com/InnovoDeveloper/MeshCentral-ScriptTask)**
is a fork of ScriptTask, studied for its approach to choosing devices: filters with
counters, selection by groups and tags, and actions on the filtered list.
The implementation here is its own and noticeably simpler.

### On intentions

The project was made for the needs of a single MeshCentral server and solves
specific tasks of its owner. There was no aim to appropriate someone else's work or to profit from it:
the original is distributed under Apache-2.0, which expressly permits such
use as long as attribution and the license are kept, and both of those
conditions are met.

The repository is public only because MeshCentral installs plugins
from a link to a public `config.json`; otherwise installing would be inconvenient. It is not a
product, it is not promoted as an alternative to the original, does not claim its
audience and does not imply support for third-party users. If the original
or the community fork starts being developed again, it is more sensible to use them.

If the authors of the listed projects have objections to the
use of their work, it is enough to write in the issues and the matter will be settled.

## License

Apache-2.0, like the original. Authorship of the original work is Ryan Blenis;
the copyright is kept in the file headers. The changes in this fork
are distributed under the same terms.