# Startup for all programs

## 1. Thunderbird

### 1.1 Place a `startup.sh` script in the Thunderbird application directory `/home/user/Applications/thunderbird/`.

```bash
nano /home/user/Applications/thunderbird/startup.sh
```

and paste:

```bash
#!/usr/bin/env bash
sleep 4
MOZ_ENABLE_WAYLAND=0 /home/user/Applications/thunderbird/thunderbird &
sleep 6
xdotool search --sync --onlyvisible --class thunderbird windowminimize %@
```

**Explanation:**
- `sleep 4` makes Thunderbird wait until all KDE panels have loaded. The panels finish loading at most 3.3 seconds after the autostart apps are launched. Thunderbird is the first of the delayed apps; the others start later, one at a time. Firefox has no delay and starts at once (see section 4).
- the `MOZ_ENABLE_WAYLAND=0` ensures that the xdotool can interact with the Thunderbird window correctly when using Wayland.
- `sleep 6` ensures that there is enough time for the Thunderbird window to appear before xdotool tries to minimize it.

### 1.2 Make the `startup.sh` script executable.

```bash
chmod +x /home/user/Applications/thunderbird/startup.sh
```

### 1.3 Add the `startup.sh` script to your system's startup applications.

Create a `.desktop` file for Thunderbird in the `/home/user/.config/autostart/` directory.

```bash
nano /home/user/.config/autostart/start.thunderbird.desktop
```
and paste:
```ini
[Desktop Entry]
Name=Startup Script for Thunderbird
Comment=Start Thunderbird at login
Icon=/home/user/Applications/thunderbird/chrome/icons/default/default48.png
Exec=/home/user/Applications/thunderbird/startup.sh
Type=Application
Terminal=False
```

### 1.4 Start Thunderbird on the left monitor

A KWin rule in `~/.config/kwinrulesrc` is required to position the Thunderbird window on the left monitor:

| Property | Value |
|---|---|
| Window class | `thunderbird` |
| Window role | `3pane` (the main window only; compose and dialog windows use other roles) |
| Position | `0,60`, a point on the left monitor |
| Size | `1920×1036` |
| State | Maximized |

The window is maximized, so the position only picks the monitor, and the size is replaced by the maximized size.

Thunderbird draws its own title bar, so right-clicking it opens Thunderbird's menu instead of KDE's window menu. Enter the rule through System Settings:

**Steps:**

1. Open **System Settings → Apps & Windows → Window Management → Window Rules**, then click **Add New…**
2. Fill in the matching section:
   - **Description:** `Thunderbird on left monitor`
   - **Window class (application):** `Exact Match` → `thunderbird`
   - **Match whole window class:** `No`
   - **Window types:** `Normal Window`
3. Click **Add Property…** and add these:

   | Property | Mode | Value |
   |---|---|---|
   | Window role | Exact Match | `3pane` |
   | Position | Apply Initially | `0`, `60` |
   | Size | Apply Initially | `1920`, `1036` |
   | Maximized horizontally | Apply Initially | Yes |
   | Maximized vertically | Apply Initially | Yes |

4. Click **Apply**.
5. Quit Thunderbird completely (**☰ → Quit**), then log out and back in.

The window role match keeps the rule to the main window, so new message windows will still open wherever you're working. **Apply Initially** only sets the starting position, so you can still move Thunderbird later.

**Check the rule in `~/.config/kwinrulesrc`:**

```bash
nano ~/.config/kwinrulesrc
```

you should have a new rule section for Thunderbird, similar to the following:

```ini
[General]
count=1
rules=1d07f57d-ca6e-4177-a9d5-394bc4883a08

[1d07f57d-ca6e-4177-a9d5-394bc4883a08]
Description=Thunderbird on left monitor
maximizehoriz=true
maximizehorizrule=3
maximizevert=true
maximizevertrule=3
position=0,60
positionrule=3
size=1920,1036
sizerule=3
types=1
windowrole=3pane
windowrolematch=1
wmclass=thunderbird
wmclassmatch=1
```

**Explanation:**
- `wmclass=` must be exactly `thunderbird`. KWin compares it only with the window class `thunderbird`, so a value like `Mail / thunderbird` never matches and the rule does nothing.

## 2 WhatsApp (Web App)

The `.desktop` file for the WhatsApp web app is created by Brave and can be found in `~/.local/share/applications/`.

If that `.desktop` file is recreated or modified, you need to reapply all the steps for setting up the window rule and autostart entry for the web app.

### 2.1 Add the `.desktop` file to startup applications

Find the `.desktop` file for the WhatsApp web app in `~/.local/share/applications/`.
Copy or move it to `~/.config/autostart/` to add it to startup applications.

### 2.2 Set up the window rule for WhatsApp (Web App)

```bash
nano /home/user/.config/kwinrulesrc
```

and add new rules:

```ini
[General]
count=2
rules=1d07f57d-ca6e-4177-a9d5-394bc4883a08,f540a6b0-3237-44df-a91e-cfada7523efd

[1d07f57d-ca6e-4177-a9d5-394bc4883a08]
Description=Thunderbird on left monitor
maximizehoriz=true
maximizehorizrule=3
maximizevert=true
maximizevertrule=3
position=0,60
positionrule=3
size=1920,1036
sizerule=3
types=1
windowrole=3pane
windowrolematch=1
wmclass=thunderbird
wmclassmatch=1

[f540a6b0-3237-44df-a91e-cfada7523efd]
Description=WhatsApp on right monitor
position=3840,0
positionrule=3
types=1
wmclass=hnpfjngllnobngcgfapefoaidbinmjnm
wmclassmatch=2
```

### 2.3 Create a shared startup script

```bash
mkdir -p /home/user/Applications/brave-apps
nano /home/user/Applications/brave-apps/startup.sh
```

Paste:

```bash
#!/usr/bin/env bash
APP_ID="$1"
sleep "${2:-0}"
/opt/brave.com/brave/brave-browser --profile-directory=Default --app-id="$APP_ID" &
sleep 5

JS=$(mktemp --suffix=.js)
cat > "$JS" <<EOF
for (const w of workspace.windowList()) {
    if (w.resourceClass.includes("$APP_ID")) w.minimized = true;
}
EOF

ID=$(qdbus6 org.kde.KWin /Scripting org.kde.kwin.Scripting.loadScript "$JS" "minimize-$APP_ID")
qdbus6 org.kde.KWin /Scripting/Script$ID org.kde.kwin.Script.run
sleep 1
qdbus6 org.kde.KWin /Scripting org.kde.kwin.Scripting.unloadScript "minimize-$APP_ID"
rm -f "$JS"
```

**Explanation:**
- the second argument is the startup delay in seconds. It makes each web app wait so the apps start one at a time, after Thunderbird. If it is missing, the app starts at once.

```bash
chmod +x /home/user/Applications/brave-apps/startup.sh
```

### 2.4 Point the autostart entry at the script

In this file, change only the Exec= line:

```ini
nano ~/.config/autostart/brave-hnpfjngllnobngcgfapefoaidbinmjnm-Default.desktop
```
```bash
Exec=/home/user/Applications/brave-apps/startup.sh hnpfjngllnobngcgfapefoaidbinmjnm 6
```

### 2.5 Test

Before logging out, you can test the script with WhatsApp already open:
```bash
/home/user/Applications/brave-apps/startup.sh hnpfjngllnobngcgfapefoaidbinmjnm
```

## 3. Teams and Telegram (Web Wrappers)

The Teams and Telegram web wrappers are installed in `/home/user/.local/bin/`. Their autostart entries are in `~/.config/autostart/`.

The wrappers are started directly, without a startup script. The delay is added in the `Exec=` line of each autostart entry.

### 3.1 Delay the Teams start

Open the Teams autostart entry:

```bash
nano ~/.config/autostart/ro.binarylogic.teams-web-wrapper.desktop
```

Change only the Exec= line:

```ini
Exec=sh -c "sleep 8 && exec /home/user/.local/bin/teams-web-wrapper --start-minimized"
```

### 3.2 Delay the Telegram start

Open the Telegram autostart entry:

```bash
nano ~/.config/autostart/ro.binarylogic.telegram-web-wrapper.desktop
```

Change only the Exec= line:

```ini
Exec=sh -c "sleep 10 && exec /home/user/.local/bin/telegram-web-wrapper --start-minimized"
```

**Explanation:**
- `sleep 8` and `sleep 10` make Teams and Telegram start after WhatsApp, one at a time.
- `exec` replaces the shell with the wrapper, so the wrapper keeps running as the autostart process.
- `--start-minimized` starts Teams and Telegram hidden in the system tray, without showing their windows. Without a system tray, they start minimized instead. The delays make sure the tray is already loaded.

### 3.3 Set up the window rules for Teams and Telegram

Add window rules that place Teams and Telegram on the right monitor. Without them, KWin picks the position itself, at startup and each time a window is opened from the system tray. Teams ended up in the bottom-right corner of the right monitor, and Telegram between the middle and right monitors, with most of each window below or beside the screens.

The rules `Teams Web Wrapper: remember window position` and `Telegram Web Wrapper: remember window position`, added by the installers, do not prevent this. They have no saved position, so KWin has nothing to restore.

Open the KWin rules file:

```bash
nano ~/.config/kwinrulesrc
```

Add these rules:

```ini
[0c1e964b-c50c-43a7-b1a8-f325b514e92e]
Description=Teams on right monitor
position=3880,40
positionrule=3
types=1
wmclass=teams-web-wrapper
wmclasscomplete=true
wmclassmatch=2

[9410e3ed-d0a1-4ed4-a0c2-92df3ee27898]
Description=Telegram on right monitor
position=3880,40
positionrule=3
types=1
wmclass=telegram-web-wrapper
wmclasscomplete=true
wmclassmatch=2
```

Add both rule IDs at the start of the `rules=` line in the `[General]` section, and increase `count=` by 2. KWin ignores any rule section whose ID is not in the `rules=` line. KWin uses the first rule that sets a position, so these rules must come before `ro.binarylogic.teams-web-wrapper` and `ro.binarylogic.telegram-web-wrapper`.

Reload the KWin rules:

```bash
qdbus6 org.kde.KWin /KWin reconfigure
```

**Explanation:**
- `position=3880,40` with `positionrule=3` (Apply Initially) places the top-left corner of each window on the right monitor. Teams (1392×933) and Telegram (1547×985) fit on the screen from there.
- You can still move the windows after they open.

### 3.4 Test

Log out and log back in.

Firefox starts at once, without a delay. The KDE panels finish loading within about 3.3 seconds. Then the delayed apps start one at a time: Thunderbird at 4 seconds, WhatsApp at 6, Teams at 8 and Telegram at 10.

Teams and Telegram start hidden in the system tray. When you open them from the tray, they open fully visible on the right monitor.

## 4. Firefox

### 4.1 Set up the window rule for Firefox

Add a window rule that places Firefox on the middle monitor. On Wayland, Firefox cannot choose its own position, so KWin opens it on whichever monitor it picks.

Open the KWin rules file:

```bash
nano ~/.config/kwinrulesrc
```

Add this rule:

```ini
[b251723f-5970-4121-b3c5-801a255854b8]
Description=Firefox on middle monitor
position=1920,0
positionrule=3
types=1
wmclass=firefox
wmclassmatch=1
```

Add the rule ID to the `rules=` line in the `[General]` section, and increase `count=` by 1. KWin ignores any rule section whose ID is not in the `rules=` line.

After sections 1.4, 2.2, 3.3 and 4.1, the `[General]` section lists every rule ID, with the Teams and Telegram rules before the installer rules:

```ini
[General]
count=7
rules=0c1e964b-c50c-43a7-b1a8-f325b514e92e,9410e3ed-d0a1-4ed4-a0c2-92df3ee27898,1d07f57d-ca6e-4177-a9d5-394bc4883a08,f540a6b0-3237-44df-a91e-cfada7523efd,ro.binarylogic.telegram-web-wrapper,ro.binarylogic.teams-web-wrapper,b251723f-5970-4121-b3c5-801a255854b8
```

The two `ro.binarylogic.*` rules are added by the Teams and Telegram installers. Keep any other rules you have, for example for other apps, in the list. `count=` must equal the number of IDs in `rules=`.

Reload the KWin rules:

```bash
qdbus6 org.kde.KWin /KWin reconfigure
```

**Explanation:**
- `position=1920,0` is the top-left corner of the middle monitor. Firefox then restores its own maximized state on that monitor.
- `positionrule=3` (Apply Initially) applies to every new Firefox window, so new windows also open on the middle monitor. You can still move them.
- Firefox keeps its autostart entry without a delay, so it starts before the KDE panels have loaded.

## 5. KeePassXC

### 5.1 Start KeePassXC minimized at login only

Start KeePassXC minimized only from its autostart entry, so it still opens normally when you start it from the menu.

Open the KeePassXC autostart entry:

```bash
nano ~/.config/autostart/org.keepassxc.KeePassXC.desktop
```

Change only the Exec= line:

```ini
Exec=sh -c "sleep 12 && exec keepassxc --minimized"
```

Keep **Minimize window at application startup** turned off in **Tools → Settings → General**. That setting would minimize KeePassXC every time it starts.

**Explanation:**
- `--minimized` starts KeePassXC minimized to the system tray. It applies only to this start, not to the KeePassXC settings.
- `sleep 12` makes KeePassXC start after Telegram, when the system tray is already loaded. Without the tray, KeePassXC cannot hide in it.
- the `X-GNOME-Autostart-Delay` key in the KeePassXC autostart entry does nothing, because systemd ignores it.

### 5.2 Test

Log out and log back in.

Firefox opens on the middle monitor. KeePassXC starts at 12 seconds, hidden in the system tray. When you start KeePassXC from the menu, its window opens normally.