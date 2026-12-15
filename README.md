<p align="center">
  <img src="docs/logo.svg" width="112" alt="Pult">
</p>

<h1 align="center">Pult</h1>

<p align="center">A connection manager for Windows: RDP, SSH, Telnet, web interfaces and your own programs, one hotkey away.</p>

<p align="center">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-dea584?logo=rust&logoColor=black">
  <img alt="Tauri 2" src="https://img.shields.io/badge/Tauri-2-24c8db">
  <img alt="License: freeware" src="https://img.shields.io/badge/license-freeware-6d28d9">
</p>

<p align="center"><b>English</b> | <a href="README.ru.md">Русский</a></p>

<p align="center">
  <img src="docs/screenshots/en/main.png" width="860" alt="Main window">
</p>

A connection manager for Windows. RDP starts through `mstsc`, everything else through programs from your own list (PuTTY / KiTTy for SSH and Telnet, WinBox, Firefox, VLC…). Each program starts with its own command-line switches and parameters, and Pult fills in the connection's address, port, login, password and other fields: see [Template examples](#template-examples). Connections are kept in Pult's own file; they can be loaded from a CSV table and moved between computers with a password-protected export.

The interface is in English (default) and Russian: the language is chosen in Settings → General and changes at once in all windows, the tray icon menu and the program's messages.

Pult is written in Rust on Tauri 2, with the interface in Svelte 5: a single exe of about 6 MB that starts instantly and needs no .NET or Java.


## Download

The latest version is on the [Releases](https://github.com/zigd25-create/pult/releases) page:

- **Portable**, `Pult-…-portable.zip`: unpack into any folder (or onto a USB drive) and run `pult.exe`. All files are kept next to it, so moving Pult means copying the folder.
- **Installer**, `Pult-…-setup.exe`: installs for the current user, without administrator rights, with a Start menu shortcut and removal through Windows Settings.

Requirements:

- Windows 10 (version 1803 or later) or Windows 11, 64-bit; Windows Server 2016, 2019 or 2022 with the desktop (not Server Core).
- Microsoft Edge WebView2 Runtime. It is built into Windows 11 and comes with updates on most Windows 10; servers and Windows 10 without updates often lack it. The installer downloads and adds it when it is missing (this needs the internet and can take several minutes); for the portable version, install it from Microsoft ("WebView2 Runtime", Evergreen Standalone Installer, x64).
- If right after WebView2 was installed Pult stays in the tray and its window does not open, quit it (Quit in the tray menu, or end pult.exe in Task Manager if the menu does not respond) and start it again.

## Screenshots

<table>
  <tr>
    <td align="center" valign="top"><img src="docs/screenshots/en/quick.png" width="420" alt="Quick search from anywhere: favorites and recent"><br><sub>Quick search from anywhere: favorites and recent</sub></td>
    <td align="center" valign="top"><img src="docs/screenshots/en/list.png" width="420" alt="Connection list (Alt+W): the whole tree as a menu"><br><sub>Connection list (Alt+W): the whole tree as a menu</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="docs/screenshots/en/editor-connection.png" width="420" alt="Connection editor: program variables, inheritance from the folder"><br><sub>Connection editor: program variables, inheritance from the folder</sub></td>
    <td align="center" valign="top"><img src="docs/screenshots/en/editor-icons.png" width="420" alt="Own icons: roles, devices and 66 vendor logos"><br><sub>Own icons: roles, devices and 66 vendor logos</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="docs/screenshots/en/programs.png" width="420" alt="External programs: variables and conditions in the command line"><br><sub>External programs: variables and conditions in the command line</sub></td>
    <td align="center" valign="top"><img src="docs/screenshots/en/stats.png" width="420" alt="Launch statistics"><br><sub>Launch statistics</sub></td>
  </tr>
</table>

<details>
<summary><b>Settings</b></summary>
<br>
<table>
  <tr>
    <td align="center" valign="top"><img src="docs/screenshots/en/settings-general.png" width="420" alt="General: language, startup, theme"><br><sub>General: language, startup, theme</sub></td>
    <td align="center" valign="top"><img src="docs/screenshots/en/settings-quick.png" width="420" alt="Quick search: size, position, buttons and menu"><br><sub>Quick search: size, position, buttons and menu</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="docs/screenshots/en/settings-list.png" width="420" alt="Connection list: sections and buttons"><br><sub>Connection list: sections and buttons</sub></td>
    <td align="center" valign="top"><img src="docs/screenshots/en/settings-import.png" width="420" alt="Import: CSV table or a Pult file"><br><sub>Import: CSV table or a Pult file</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="docs/screenshots/en/apps.png" width="420" alt="Programs window (Alt+R): programs without a connection"><br><sub>Programs window (Alt+R): programs without a connection</sub></td>
    <td></td>
  </tr>
</table>
</details>

## Using it

- **Main window:** the folder tree and a search by name, address, folder and description. Double-click or Enter connects. Ctrl+F goes to the search, the arrows move through the list, ←/→ collapse and expand a folder. The details panel on the right is hidden by the panel button in the header or Ctrl+B; drag its left edge to change its width (double-click the edge for the default width), and the width is remembered. The "New connection" and "New folder" buttons are in the top row of the side panel (when the panel is hidden, at the bottom left of the window). Next to them it says where the new item will go: "/ folder / subfolder" (the top level is just "/"); for a selected connection this is its folder, so the details do not show the folder separately. The star on a connection (shown on hover; always shown, in yellow, on favorites) and in the header of the details panel adds it to favorites: it comes first in the quick search and connection list windows; the context menu has the same item. At the bottom of the window: "Check reachability" (ping and port of all connections in the background; each one gets a dot: green, the port answers; yellow, only ping answers; red, nothing; the tooltip shows the response time; for a folder or one connection use the context menu item), "Expand all / Collapse all" (if any folder is open it collapses everything, otherwise it expands everything), the status line, "Undo" and the number of connections. Icon buttons show their name in a tooltip on hover.
- **Quick search:** the `hotkey` from anywhere. Type part of a name: Enter connects, Ctrl+Enter opens the web interface (if turned on for the connection), Esc closes. While nothing is typed, favorites and recent connections are shown at the top. Each connection has "copy login" and "copy password" icons on the right, as in the main window; the window stays open after copying. The window appears on the monitor with the mouse.
- **Connection list:** the `list_hotkey` (Alt+W by default) opens the whole tree as a menu. A click or Enter on a connection connects and closes the list; on a folder it expands it. Typing filters the list; Esc or a click outside closes it. Folders opened here and in the main window are shared. At the top are the "Favorites" and "Recent" sections (the last opened ones; how many is set in Settings, 5 by default), below them the whole tree; each of the three sections can be switched on and off in Settings (with all of them off, only the search remains). The cursor over the rows is a hand: a connection opens with a single click. Each connection has buttons: ping, port check, copy the login, the password and the name; which of them to show, the window size and where it opens (any corner or the center of the monitor with the mouse) are in Settings, Connection list section.
- **Actions on a connection in the quick search and the list:** open web, ping, port check, copy the login, the password and the name. For each action, Settings (the Quick search and Connection list sections, the "Actions on each connection" table) chooses separately: "Button", a button on the connection's row; "Menu", an item of the right-click menu on the row; both or neither are possible too. "Connect" is always first in the menu. "Open web" exists only on connections with web access turned on; after it the window closes, after copying and checks it stays open.
- **Programs** (the button with squares in the header, next to Settings): the list of external programs. Add, copy, delete, rename; the path to the program and the working folder with "Browse…", the program's own variables (see "Program variables"), arguments with variables (the buttons insert `%HOST%` and others at the cursor), run as administrator, a note. The resulting command line for the selected connection is shown at the bottom, with the password hidden by asterisks. On the right, each program shows how many connections use it; if connections refer to a program that is not in the list, this is shown separately. Changes are written with "Save" (Ctrl+S).
- In the lists, a connection shows the icon of its program (mstsc or an external program from the list), or its own icon if one is set in the editor. If the program's icon cannot be read, a colored badge with the program's name is shown. The theme is in Settings, General section: dark, light or as in Windows.
- **Programs window:** the `apps_hotkey` (Alt+R by default) or the "Programs without a connection" item of the tray icon menu opens a window where programs start on their own, as from a shortcut: without a connection and without parameters. It lists RDP (the usual Remote Desktop Connection window) and each program from the Programs list once; PuTTY / KiTTy, used by both SSH and Telnet, is one row. Typing filters, Enter or a click starts the program and closes the window, Esc or a click outside closes it. Which programs to show: Settings → Programs window. These launches go to the log and to the statistics (in the Programs section, without a connection).
- Command-line switches: `pult.exe --list`, `--quick`, `--apps` or `--main` open that window in the running instance (a second call hides a pop-up window), for example from a shortcut or another hotkey program.
- The search understands the keyboard layout: «кщгеук» (typed in the Russian layout) finds "router".
- Closing the main window hides the program to the tray. Exit through the tray icon menu.

## Editing connections and folders

The editor opens in the right panel: the "Edit" button or F4 (F2 goes straight to the name). While open, it follows the selection in the tree. Field edits are written with "Save" (Ctrl+S); Esc or "Close" leaves without writing; with unsaved changes another connection cannot be selected, and the program says so. Creating, copying, moving and deleting are written to the file at once.

- **Connection:** name, description, type (RDP or an external program), address and port, user, domain, password; for RDP, the screen size, colors, sound, server certificate check, redirection of drives, printers, the clipboard and more, and the console (admin) session; for an external program, the fields of its variables (for example "PuTTY / KiTTy session"). Only RDP has a domain.
- **Own icon of a connection or a folder:** the "Icon" field under the description in the connection or folder editor opens a set of 59 role and device icons (server, hypervisor, virtual machine, container, router, switch, firewall, VPN, NAS, camera, UPS and more; Material Design Icons, Apache 2.0) and 66 vendor and system logos (Proxmox, VMware, MikroTik, Cisco, TP-Link, Synology, Docker, Ubuntu, PostgreSQL and more, from Simple Icons, CC0; Hyper-V, Microsoft SQL Server, 1C, D-Link and ZyXEL are drawn in Pult). There is a search line above the set. The "On a tile / No background" switch chooses how the icon is drawn: a white sign on a colored tile, or a colored sign without a background (logos too dark to show without a background use the text color). The chosen icon replaces the program's icon or the colored badge in the main window's tree, in the quick search (Alt+Q) and in the connection list (Alt+W); "—" means the program's icon. On a folder, the icon is shown after the arrow in the main window's tree and in the connection list (Alt+W); "—" on a folder means no icon. **The website's icon:** the set starts with a field for a website address (for example, the organisation's) and a "Download" button. Pult finds the page's icon (favicon, apple-touch-icon; otherwise `/favicon.ico`), downloads it once through WinHTTP (with the Windows proxy) and keeps it in the connection file as an image (200 KB at most), so no network is needed later. Kept in the fields `icon` (`site` for the website's icon), `icon.bare`, `icon.image` and `icon.site`.
- **Web access:** a second way to open the same device or server, its web interface in the default Windows browser. It is turned on with the "Web access" check box in the Web section of the connection editor and exists on connections of any type, including those that open in a browser themselves (for example, when the server's working link is one page and its admin page is another). Fields: the scheme (http or https), the host (empty: the connection's host), the port (empty: the connection's port, or 80 for http and 443 for https if it has none) and the path (empty: `/`; add the rest of the link yourself, for example `webfig/`); the resulting address is shown below them. It opens with "Open web" in the right-click menu and the globe button in the details panel of the main window; in the quick search (Alt+Q) and the connection list (Alt+W), with the globe button on the connection's row (the first button on the right, present only on connections with web access); everywhere, with Ctrl+Enter. From the quick search and the list, the window closes after opening. The connection's password (its own or the folder's) is copied to the clipboard for 30 seconds, as with the copy button, ready to paste into the login form.
- **Folder:** name, description and "For connections inside the folder": user, domain, password and values of program variables. A connection with an empty field takes the value from the nearest folder above where it is set; the connection editor shows this as a hint in the field.
- **Password, address, user:** the details panel has icon buttons next to them. The eye shows the password for 15 seconds; the copy button puts the password on the clipboard for 30 seconds (then the clipboard is cleared, unless something else was copied after it), and it does not go to the Win+V history or the cloud clipboard. The address and the user are copied the usual way. The login and password can also be copied right in the list: each connection has two icons on the right, a person (login) and a key (password); they are brighter on hover and on the selected row, and if there is no login or password (neither on the connection nor on its folders), there is no icon. Next to the address there are two more icons: the pulse opens a PowerShell window that pings the address once a second; the plug opens a PowerShell window that checks the connection's TCP port once a second (its own port or, for RDP, 3389) and writes "open" with the delay or "no answer". Ctrl+C or Esc in the window stops the check and closes it.
- **Keys:** Ctrl+N, new connection; Ctrl+Shift+N, new folder (inside the selected folder, next to the selected connection or, if nothing is selected, at the top level; a click on an empty part of the list clears the selection, and the line above the details in the side panel shows where the new item will be created; the right-click menu also has "New folder at the top level"); Ctrl+D, copy of the connection; Ctrl+M, "Move to…" (a list of folders with a search); Delete, delete (only when the focus is in the tree, after a click on a row; in the search field Delete edits the text, and even an empty field deletes nothing); Ctrl+Z, undo the last change (up to 100 steps while the program runs). The same commands are in the right-click menu; "Edit", "Move" and "Delete" are icons in the details panel under the connection's data, creation is in icons in the top row of the side panel; the "Undo" button at the bottom also undoes the last change.
- **Drag and drop:** onto a folder, into it; onto a connection, into its folder; onto an empty part of the list, to the top level. Dragging is off during a search.
- **Deleting a folder with its contents** asks for confirmation and, before deleting, saves a copy of the connection file to the `backups` folder next to the exe (`pult-connections-YYYY-MM-DD_HH-MM-SS.json`).

## Connection file, import and export

Connections are kept in `pult-connections.json` next to the exe (the format is below). Import and export are in the Settings window, the Import and Export sections; they act at once, the Save button does not apply to them. While there are no connections, the main window offers to open the import or to create a connection by hand.

- **Import → From a CSV table…** adds connections to the existing ones (see "CSV table"). Before the import you see how many are new, how many match existing ones (same folder and same name: they can be updated or skipped), which columns are not recognized and which rows will not be imported and why. Before writing, a copy of the connection file is saved to the `backups` folder; undo with Ctrl+Z in the main window. The "CSV sample…" button saves a file with all the columns and two example rows.
- **Export** is a file with the connections and the list of programs for another computer. The passwords in the export file are encrypted with a password you set (8 characters or more; AES-256-GCM, PBKDF2-SHA256 key, 310,000 iterations). Exporting without passwords is possible too.
- **Import → From a Pult file…** **replaces all connections** with the file's contents. For an export file the program asks for its password (you can also import without passwords), and adds the programs from the file that are not in the list, without changing existing ones. A plainly copied `pult-connections.json` works too (including one encrypted with a master password, which will be asked for), with passwords, on any computer. Before the import you see what the file contains: its type and the number of folders, connections and passwords; the previous file is kept as `pult-connections.json.bak`.
- If even one password of an export file cannot be decrypted, the whole import is cancelled.

### CSV table

The first row names the columns, in any order; only "Name" is required, other columns can be left out:

| Column | Contents |
|---|---|
| `Folder` | A path with `/`: `Clients/Office`. Empty: the top level. Missing folders are created |
| `Name` | The connection's name |
| `Type` | `RDP` or the name of a program from the Programs list (`PuTTY`, `KiTTy`, `WinBox`…). Required for a new connection |
| `Host`, `Port`, `User`, `Password`, `Domain`, `Description` | As in the connection editor |
| the name or the label of a program variable | For example `CONTYPE` or "Connection type", `SESSION` or "PuTTY / KiTTy session". For a list, one of its values; for a check box, yes/no |

Columns can be named in English or in Russian with either interface language (`Папка`, `Имя`, `Тип`, `Адрес`, `Порт`, `Логин`, `Пароль`, `Домен`, `Описание`). The "CSV sample" button writes headers in the interface language. The separator is a semicolon, a comma or a tab (detected from the first row); the encoding is UTF-8 or Windows-1251, as Excel saves it. A value with a separator, quotes or a line break is put in quotes, and quotes inside are doubled (`"p""w"`), as Excel does. Matches are found case-insensitively; on update, filled cells replace values, empty ones leave them as they are, and the name stays the same. Rows with errors (no name or type, an unknown program, a value not in the list, a repeat in the file) are skipped, the rest are imported. There is no export to CSV.

### Connection file format

JSON: `{"version": 4, "nodes": [...]}`. A node is `{"id", "kind": "folder" | "connection", "parent": folder id, "attrs": {...}}`. Fields in `attrs`: `name`, `description`, `host`, `port`, `user`, `password`, `domain`; on a connection, `type` (`rdp` or `program`) and `program` (the program's name); the own icon, `icon` (the icon's name from the set, for example `router` or `mikrotik`) and `icon.bare` (`true`: no background); web access, `web` (`true` when on), `web.scheme`, `web.host`, `web.port`, `web.path`; RDP settings, `rdp.resolution`, `rdp.colors`, `rdp.sound`, `rdp.auth`, `rdp.credssp`, `rdp.console`, `rdp.clipboard`, `rdp.drives`, `rdp.printers`, `rdp.smartcards`, `rdp.ports`, `rdp.keys`, `rdp.wallpaper`, `rdp.fontsmoothing`, `rdp.themes`, `rdp.autoresize`; values of program variables, `var:NAME`. Empty fields are not stored. A file of an earlier format (versions 2–3, with old field names and many unused ones) is converted to this one on the first read, and a copy of the old one is saved to `backups`; imported old files and exports are converted the same way.

## Settings

The Settings window is divided into sections, with a menu on the left: General (language, autostart, start minimized to the tray, theme), Hotkeys, Quick search (size, position, favorites and recent, buttons on connections), Connection list (size, position, sections and buttons of the list window), Programs window (size, position and which programs to show), Statistics, Master password, Import, Export and Files (where the files of connections, programs, settings, the log and statistics are, with "Show in folder" buttons). Everything except import, export, the master password and the buttons that clear, pull and export statistics is written together with "Save" (Ctrl+S) and applies at once in all windows; closing with unsaved changes asks again.

A hotkey is set by pressing it: click the field and press the combination (Esc cancels, Backspace switches it off). While the field waits, the program's own combinations are released so that they can be pressed. A combination held by another program or already set in another field is not accepted, and an explanation appears under the field. On save all combinations are checked again: if any is taken, the settings are not saved and the previous combinations stay.

Settings are kept in `pult.json` next to the exe:

| Field | Meaning |
|---|---|
| `hotkey` | Quick search hotkey (Ctrl+Alt+Space by default), empty: off |
| `list_hotkey` | Connection list hotkey (Alt+W by default), empty: off |
| `apps_hotkey` | Programs window hotkey (Alt+R by default), empty: off |
| `apps_hidden` | Programs hidden in the programs window: `rdp` or the path to the exe in lower case |
| `main_hotkey` | Main window hotkey: show it (also from the tray) or hide it if it is already in front. Off by default |
| `list_width`, `list_height` | Size of the connection list window (440 × 640 by default) |
| `list_position` | Where the list window opens: `center`, `top` (centered, a fifth of the way down), `top-left`, `top-right`, `bottom-left`, `bottom-right`, on the monitor with the mouse |
| `quick_width`, `quick_height`, `quick_position` | Size and position of the quick search window (640 × 430, `top` by default) |
| `quick_icons` | Buttons on connections in the quick search: `web`, `ping`, `port`, `login`, `password`, `name` (`web`, `login`, `password` by default) |
| `quick_menu` | Right-click menu items on connections in the quick search, the same words (all by default) |
| `quick_recent_count`, `list_recent_count` | How many recent connections to show in the quick search and in the list window, 1 to 30 (8 and 5 by default); set with the number next to the "Recent" check box |
| `quick_favorites`, `quick_recent` | Whether the quick search shows favorites and recent connections while nothing is typed |
| `apps_width`, `apps_height`, `apps_position` | Size and position of the programs window (380 × 460, `top` by default) |
| `list_icons` | Buttons on connections in the list window: `web`, `ping`, `port`, `login`, `password`, `name` |
| `list_menu` | Right-click menu items on connections in the list window, the same words (all by default) |
| `list_favorites`, `list_recent`, `list_tree` | Whether the list window shows favorites, recent connections and the whole tree (all `true` by default). Search by typing always works |
| `start_hidden` | Start minimized to the tray, without the main window (`true` by default). The main window opens from the tray icon, its hotkey or by starting the exe again |
| `theme` | `dark`, `light` or `system` (as in Windows) |
| `stats_enabled` | Collect launch statistics (`true` by default) |
| `stats_source` | Record which window a connection was started from (`true` by default) |
| `stats_exclude` | Ids of connections and folders (with all their contents) whose launches are not recorded |
| `stats_keep` | How long launches are kept: `forever` (default), `2y`, `1y`, `6m`, `3m`, `1m` |
| `stats_period` | The period the statistics window opens with: `7`, `30` (default), `90`, `365`, `all` |
| `stats_chart` | Chart by `day` (default), `week` or `month` |
| `stats_idle_days` | "Not started for a long time": over 30, 90 (default), 180 or 365 days |
| `stats_rows` | Rows in the tables of the statistics window: 10, 20 (default), 50, 0 for all |
| `stats_blocks` | Blocks of the statistics window: `connections`, `tools`, `chart`, `journal`, `idle` |

Favorites and recent connections are kept separately, in `pult-marks.json` next to the exe, so that starting a connection does not rewrite the connection file.

The size and position of the main window (and whether it is maximized) are remembered in `pult-window.json` next to the exe and restored on the next start. If the monitor the window was on is gone, the window opens on the primary monitor with the same size.

## Launch statistics

The button with bars in the main window's header opens the statistics: how many times and when each connection was started, how many launches went through each program (RDP, PuTTY / KiTTy, WinBox…), a chart by day, week or month, a launch journal by time, and connections not started for longer than a set time or never (candidates for deletion). At the top: the period (7, 30, 90 days, a year, all time), a summary and, if recorded, which window launches came from. The statistics are only for viewing: the program does not use them and does not change the order in the lists.

Settings → Statistics: switch collecting on or off (what was collected stays), whether to record the launch window, which connections and folders not to count, how long to keep launches (forever, 2 years, a year, 6 or 3 months, a month; old records are removed when the program starts and on each connection), the default period and chart, the "not started for a long time" limit, the number of rows and which blocks to show. There are also buttons to pull past launches from `pult.log` (the connection is found by name; rows where the name belongs to several connections or the connection was deleted are skipped; pressing again creates no repeats), "Export to CSV…" (for Excel: date and time in local time, connection, folder, program, window), delete launches before a date, and "Clear all…".

Launches are kept in `pult-stats.json` next to the exe: the time, the id, the connection's name and folder at the time of the launch, the program and the window. With a master password this file is encrypted the same way as the connection file.

The "Start with Windows" check box is not kept in this file but in the current user's autostart (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, entry `Pult`), where the Startup tab of Task Manager sees it too. Started this way, the program goes to the tray without the main window. If the exe is moved to another folder, the entry is updated on the next start.

## Programs list

Kept in `pult-tools.json` next to the exe; while it does not exist, the list is empty, and programs are added in the Programs window (or come with an export file). Before each write, the previous file is kept as `pult-tools.json.bak`.

Connections choose a program by name. If you rename a program that connections use, the editor warns you: those connections will not start until a program is chosen for them again.

## Program variables

A program's command line uses variables `%NAME%`. Built-in ones exist on every connection: `%NAME%` (the name), `%HOST%`, `%PORT%`, `%USER%`, `%PASSWORD%`, `%DESCRIPTION%`. Everything else a program declares itself in the Programs window → "Program variables": the name (`SESSION`: Latin letters, digits, `_`), the field's label in the connection editor ("PuTTY / KiTTy session"), the kind and the default value:

- **Text**, a plain field;
- **Secret**, a field with asterisks and a "show" button; the value is not written to the log, and the sample command line shows asterisks;
- **List**, a choice from the options set on the program;
- **Check box**, the program sets a text (for example `-fullscreen`): on, it is inserted; off, nothing.

The value is set in each connection, in the editor, in a separate block under the program choice. An empty field takes the value from the nearest folder above (a folder has the variable fields of all programs), then the program's default; the field's hint shows where it will come from. The same name in different programs is one value: when a connection's program changes, values with the same names stay. In the connection file the value is kept as `"var:SESSION"`.

Substitution: the value goes in as is; inside quotes in the template, quotes in the value are escaped (`\"`), so write values with spaces in quotes (`-pw "%PASSWORD%"`). `[[ … ]]` is an optional part: it is left out if the variable inside it is empty or the check box is off (`[[-P %PORT%]]` gives `-P 22` or nothing). A name that is neither built in nor the program's is taken from Windows environment variables (`%ProgramFiles%`), and if it is not there either, it stays as written (the editor warns about it).

**Conditions** choose whole pieces of the line: `{if NAME=value}` … `{elif NAME=value}` … `{else}` … `{end}`; only the part whose condition holds remains. There are also `{if NAME!=value}`, `{if NAME}` (the variable is not empty) and, for numbers, `>`, `<`, `>=`, `<=` (if the value is not a number, the condition does not hold). Conditions are joined with `and` and `or`, `and` binds tighter, there are no brackets: `{if PORT=554 or PORT=8554}`, `{if PORT>=8000 and PORT<9000}`. Case does not matter, blocks can be nested, and `%VARIABLES%` and `[[ … ]]` work inside. A line with conditions can be split into lines and indented: at launch, line breaks and extra spaces outside quotes are removed (lines without conditions and line breaks are inserted exactly as written). The editor will not save a block without `{end}`, `{else}` without `{if}` or a condition without a variable name. An example, one PuTTY / KiTTy program for SSH and Telnet (only KiTTy has the `-cmd` and `-pass` switches) with a list variable `CONTYPE` ("Connection type": `ssh`, `telnet`, default `ssh`):

```
{if CONTYPE=ssh}
  [[-load "%SESSION%"]] -%CONTYPE% [[%USER%@]]%HOST% [[-P %PORT%]] [[-pw "%PASSWORD%"]] [[-cmd "%CMD%"]]
{else}
  -load "%SESSION%" -%CONTYPE% %USER%@%HOST% -P %PORT% -pass "%USER%\n%PASSWORD%%CMD%"
{end}
```

## Template examples

Ready-made command lines for popular programs. Each example gives the program path (the Programs window → "Program"), the variables to declare ("Program variables") and the arguments. The path may use Windows variables: `%ProgramFiles%`, `%SystemRoot%`, `%LOCALAPPDATA%`. Check the paths against your computer, and the switches against the version of the program you have.

### PuTTY

Path: `%ProgramFiles%\PuTTY\putty.exe`

- **SSH with login and password.** Empty fields drop out: without a port PuTTY takes 22, without a password it asks for one.
  ```
  -ssh [[%USER%@]]%HOST% [[-P %PORT%]] [[-pw "%PASSWORD%"]]
  ```
- **SSH with a saved PuTTY session**: font, colors, keep-alive and tunnels are taken from it. Variable `SESSION` (Text, "PuTTY session", default `Default Settings`).
  ```
  -load "%SESSION%" -ssh [[%USER%@]]%HOST% [[-P %PORT%]] [[-pw "%PASSWORD%"]]
  ```
- **SSH with a key instead of a password.** Variable `KEY` (Text, "Key file .ppk"); set it once on a folder, and every server inside uses the same key.
  ```
  -ssh [[%USER%@]]%HOST% [[-P %PORT%]] [[-i "%KEY%"]]
  ```
- **A tunnel to a web interface behind the server.** Variable `TUNNEL` (Text, for example `8080:192.168.1.10:80`); after login, the web interface opens at `http://localhost:8080`.
  ```
  -ssh [[%USER%@]]%HOST% [[-P %PORT%]] [[-pw "%PASSWORD%"]] [[-L %TUNNEL%]]
  ```
- **Telnet.** PuTTY cannot log in to Telnet by itself: the login and password are typed in the window (KiTTy can, see below).
  ```
  -telnet %HOST% [[-P %PORT%]]
  ```
- **A COM port** (switches, UPS, modems through a console cable). The connection's address is the port name (`COM3`); variable `SPEED` (List: `9600, 19200, 38400, 115200`, default `9600`).
  ```
  -serial %HOST% -sercfg %SPEED%,8,n,1,N
  ```
- **One program for SSH and Telnet.** Variable `CONTYPE` (List: `ssh, telnet`, default `ssh`); the type is chosen in each connection.
  ```
  {if CONTYPE=telnet}
    -telnet %HOST% [[-P %PORT%]]
  {else}
    -ssh [[%USER%@]]%HOST% [[-P %PORT%]] [[-pw "%PASSWORD%"]]
  {end}
  ```

### KiTTy

Path: the folder where KiTTy is, for example `D:\Programs\KiTTy\kitty_portable.exe`. KiTTy understands every PuTTY switch above and adds two of its own.

- **A command right after login** (`-cmd`): for example `sudo -i`, `cd /var/log` or `htop`. Variable `CMD` (Text, "Command after login"); an empty one drops out.
  ```
  -ssh [[%USER%@]]%HOST% [[-P %PORT%]] [[-pw "%PASSWORD%"]] [[-cmd "%CMD%"]]
  ```
- **Telnet with automatic login** (`-pass`): KiTTy answers the login and password prompts itself; `\n` separates the answers. Needs a saved session (variable `SESSION`, as for PuTTY).
  ```
  -load "%SESSION%" -telnet %USER%@%HOST% [[-P %PORT%]] -pass "%USER%\n%PASSWORD%"
  ```
- The full SSH and Telnet example with `CONTYPE` and `CMD` is in "Program variables".

### VLC: cameras and video streams

Path: `%ProgramFiles%\VideoLAN\VLC\vlc.exe`

- **An RTSP stream with the login in the address.** Variable `STREAM` (Text, "Stream path", default `/stream1`); the path differs from camera to camera. If the password has `@`, `:` or `/`, use the next example.
  ```
  "rtsp://%USER%:%PASSWORD%@%HOST%[[:%PORT%]]%STREAM%"
  ```
- **The login as separate options**: any characters in the password work.
  ```
  --rtsp-user="%USER%" --rtsp-pwd="%PASSWORD%" "rtsp://%HOST%[[:%PORT%]]%STREAM%"
  ```
- **Over TCP, full screen, small delay.** Check boxes `TCP` (text `--rtsp-tcp`: helps when the picture breaks up over a VPN or a poor channel) and `FULL` (text `--fullscreen`).
  ```
  [[%TCP%]] [[%FULL%]] --network-caching=300 --rtsp-user="%USER%" --rtsp-pwd="%PASSWORD%" "rtsp://%HOST%[[:%PORT%]]%STREAM%"
  ```
- **The stream path by camera make.** Variable `VENDOR` (List: `hikvision, dahua, other`); for `other` the path is taken from `STREAM`. The address is written on one line: line breaks are removed only outside quotes, and spaces must not get into the address.
  ```
  --rtsp-user="%USER%" --rtsp-pwd="%PASSWORD%"
  "rtsp://%HOST%[[:%PORT%]]{if VENDOR=hikvision}/Streaming/Channels/101{elif VENDOR=dahua}/cam/realmonitor?channel=1&subtype=0{else}%STREAM%{end}"
  ```

### WinBox (MikroTik)

Path: the folder where WinBox is, for example `D:\Programs\WinBox\winbox64.exe`. WinBox takes the address, login and password in that order; the address may also be a MAC address.

```
%HOST%[[:%PORT%]] "%USER%" "%PASSWORD%"
```

With an empty password `""` is passed, which is what WinBox expects.

### Browsers

Pult's own "Web" button opens the address in the default browser. A browser of its own is needed when a web interface has to open in a particular browser or window. Variable `SCHEME` (List: `https, http`, default `https`).

- **Chrome as an application window**, without tabs or an address bar: handy for router, NAS and hypervisor web interfaces. Path `%ProgramFiles%\Google\Chrome\Application\chrome.exe`.
  ```
  --app=%SCHEME%://%HOST%[[:%PORT%]]/
  ```
- **Edge, a private window.** Path `%ProgramFiles(x86)%\Microsoft\Edge\Application\msedge.exe`.
  ```
  --inprivate %SCHEME%://%HOST%[[:%PORT%]]/
  ```
- **Firefox, a private window.** Path `%ProgramFiles%\Mozilla Firefox\firefox.exe`.
  ```
  -private-window %SCHEME%://%HOST%[[:%PORT%]]/
  ```

### File transfer

- **WinSCP.** Path `%ProgramFiles(x86)%\WinSCP\WinSCP.exe`. Variable `PROTO` (List: `sftp, scp, ftp, ftps`, default `sftp`); the login and password go as separate switches, so any characters work.
  ```
  %PROTO%://%HOST%[[:%PORT%]]/ [[/username="%USER%"]] [[/password="%PASSWORD%"]]
  ```
  With a key: add the variable `KEY` and `[[/privatekey="%KEY%"]]`.
- **FileZilla.** Path `%ProgramFiles%\FileZilla FTP Client\filezilla.exe`.
  ```
  "sftp://%USER%:%PASSWORD%@%HOST%[[:%PORT%]]"
  ```

### AnyDesk

Path `%ProgramFiles(x86)%\AnyDesk\AnyDesk.exe`. The connection's address is the AnyDesk ID (or alias). Check box `PLAIN` (text `--plain`): a window without borders and menu.

```
%HOST% [[%PLAIN%]]
```

### Windows tools

- **OpenSSH built into Windows**, when PuTTY is not installed. Path `%SystemRoot%\System32\OpenSSH\ssh.exe`. It does not take a password on the command line: it asks in its window, or works by a key (`KEY` variable).
  ```
  [[-p %PORT%]] [[-i "%KEY%"]] [[%USER%@]]%HOST%
  ```
- **Ping, tracert or pathping in a console window.** Path `%SystemRoot%\System32\cmd.exe`. Variable `TOOL` (List: `ping, tracert, pathping`, default `ping`); ping runs non-stop, the window stays open.
  ```
  /k title %NAME% & {if TOOL=ping}ping -t{else}%TOOL%{end} %HOST%
  ```
- **A shared folder of a server** in Explorer. Path `%SystemRoot%\explorer.exe`. Variable `SHARE` (Text, "Shared folder", default `c$`).
  ```
  "\\%HOST%\%SHARE%"
  ```
- **A PowerShell session on a remote computer** (WinRM must be on there). Path `%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe`. The password is asked in a Windows dialog.
  ```
  -NoExit -Command "Enter-PSSession -ComputerName %HOST% [[-Credential %USER%]]"
  ```

## How connections start

- **External programs:** the path, arguments and working folder from the programs list, with variables substituted (see "Program variables"). The program starts directly, not through cmd: the arguments reach it exactly as they are after substitution.
- **SSH and Telnet:** Pult has no types of its own for them; this is the external program PuTTY / KiTTy (a command line with a condition on `CONTYPE`, see the example above), and the type is chosen in the connection's "Connection type" field.
- **RDP:** a temporary `.rdp` named after the connection (which is also the window title), with the connection's settings: clipboard, drives, printers, sound, keys, colors, certificate check. The window opens over the whole work area of the monitor under the mouse, and the resolution follows the window. The password is put into Credential Manager as `TERMSRV/address` only for the current Windows sign-in and removed when the last window to that address closes. The address is marked as trusted, so there is no warning about an unknown publisher.
- **Web:** the address `scheme://host:port/path` from the web access fields opens through Windows (ShellExecute), that is, in the default browser; the password goes to the clipboard for 30 seconds. The log gets `web: name: address`; such openings do not go to the launch statistics but do go to "Recent".

## Security

- **Without a master password, passwords in the connection file `pult-connections.json` are kept in plain text**: anyone with access to the file can read them. The file moves to another computer, or survives a Windows reinstall, by simple copying.
- **Master password** (Settings → Master password, optional, 8 characters or more): the whole connection file is encrypted, addresses, logins and passwords (AES-256-GCM, PBKDF2-SHA256 key, 600,000 iterations). The password is asked once when the program starts, in the main window; until then hotkeys and the tray open the main window with the prompt, afterwards they work as usual without asking again. The "Remember on this computer" check box keeps the key (not the password itself) in Windows Credential Manager for your account, and then the program does not ask for the password at start; on another computer and after reinstalling Windows the password has to be entered again. The same section changes or removes the master password (the current one is needed) and switches "remember" on or off. When the master password is set, changed or removed, the `.bak` file and the copies in the `backups` folder are rewritten the same way, so no plain copies remain. **A forgotten master password cannot be recovered.** An encrypted file can be copied to another computer: the import ("From a Pult file…") asks for its master password. The settings, programs and favorites files are not encrypted (the statistics are): they contain no passwords. The log `pult.log` is not encrypted either: it has no passwords, but it has the names and addresses of started connections.
- The connection file of the very first version (passwords encrypted with Windows DPAPI) is no longer read.
- An export file is protected only by the password you set: keep and pass it on as you would the passwords themselves.
- Passwords are not passed to the interface; they are read only when connecting.
- Passwords for WinBox, PuTTY / KiTTy and VLC are visible in the command line of their processes: these programs accept a password no other way.
- A CSV table with passwords is plain text: better delete it after the import.

## License

Pult is freeware: free to use at home and at work. All rights reserved by the author, ZiG. The terms are in [LICENSE](LICENSE.md); the components Pult is built from and their licenses are in [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES.md).

Role icons are [Material Design Icons](https://pictogrammers.com/library/mdi/) (Apache 2.0), vendor logos are [Simple Icons](https://simpleicons.org/) (CC0); names and logos belong to their owners.
