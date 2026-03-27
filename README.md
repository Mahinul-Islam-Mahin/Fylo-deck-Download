# Fylo Deck

A powerful LAN-based virtual Stream Deck system. Use your phone as a customizable controller for your PC over your local network — no cloud required.

## Features Overview

| Feature | Desktop | Mobile |
|---------|---------|--------|
| Button Grid Editor | ✅ | ✅ View & Tap |
| Multiple Pages | ✅ | ✅ |
| Custom Icons | ✅ | ✅ |
| QR Code Pairing | ✅ | ✅ Scanner |
| Mouse Tracking | ✅ | ✅ Display |
| VMacro System | ✅ | ✅ Trigger |
| Mouse Automation | ✅ | ✅ Trigger |
| Theme Customization | ✅ | ✅ |

---

## Supported Action Types

### Basic Actions

| Type | Description | Configuration |
|------|-------------|---------------|
| `open_app` | Launch an executable | path, args, workingDirectory |
| `open_website` | Open URL in browser | url |
| `open_folder` | Open folder in explorer | path |
| `open_file` | Open file with default app | path |
| `hotkey` | Simulate key combination | keys[] |
| `command` | Run shell command | command, shell |
| `media_control` | Play/pause/next/volume | action |
| `mouse_location` | Track mouse position | action (get/set/click) |

### VMacro Actions (under maintenance)

| Type | Description | Configuration |
|------|-------------|---------------|
| `vmacro` | Execute macro sequence | macro, repeat, delay |
| `vmacro_toggle` | Toggle macro on/off | macroOn, macroOff |
| `vmacro_pin` | Pin macro to stay active | macroPinned, macroUnpinned |
| `sticky_keystroke` | Hold keys while pressed | keys, holdWhilePressed |
| `keystroke_ptt` | Push-to-talk keys | keys, releaseDelay |

---

## VMacro Command Reference (under maintenance)

### Keyboard Commands (under maintenance)

| Command | Description | Example |
|---------|-------------|---------|
| `{ctrl}` | Control key | `{ctrl}{c}` = Copy |
| `{alt}` | Alt key | `{alt}{tab}` = Switch window |
| `{shift}` | Shift key | `{shift}{home}` = Select |
| `{win}` | Windows key | `{win}{d}` = Show desktop |
| `{enter}` | Enter key | `{enter}` |
| `{esc}` | Escape key | `{esc}` |
| `{tab}` | Tab key | `{tab}` |
| `{space}` | Space key | `{space}` |
| `{f1}` - `{f12}` | Function keys | `{f5}` = Refresh |
| `{backspace}` | Backspace | `{backspace}` |
| `{delete}` | Delete key | `{delete}` |
| `{up}` `{down}` `{left}` `{right}` | Arrow keys | `{up}` |

### Mouse Commands

| Command | Description | Example |
|---------|-------------|---------|
| `{mouse:x,y}` | Move cursor to coordinates | `{mouse:500,300}` |
| `{lclick}` | Left click at current position | `{lclick}` |
| `{rclick}` | Right click at current position | `{rclick}` |
| `{dclick}` | Double click at current position | `{dclick}` |
| `{mousedrag:x1,y1,x2,y2}` | Drag from point to point | `{mousedrag:100,100,500,500}` |
| `{getmouse}` | Debug: show current mouse position | `{getmouse}` |

### Timing Commands

| Command | Description | Example |
|---------|-------------|---------|
| `wait:ms` | Wait for milliseconds | `wait:100` = Wait 100ms |

### Text Commands

| Command | Description | Example |
|---------|-------------|---------|
| Plain text | Type text character by character | `Hello World` |

---

## VMacro Examples

### Copy & Paste
```
{ctrl}{c} wait:50 {ctrl}{v}
```

### Save File
```
{ctrl}{s}
```

### Alt+F4 (Close Window)
```
{alt}{f4}
```

### Open Task Manager
```
{ctrl}{shift}{esc}
```

### Mouse Click at Position
```
{mouse:500,300} wait:50 {lclick}
```

### Drag & Drop
```
{mousedrag:100,100,500,500}
```

### Complex Macro with Mouse & Keyboard
```
{mouse:500,300} wait:50 {lclick} wait:100 {ctrl}{c} wait:50 {mouse:800,400} wait:50 {lclick} wait:100 {ctrl}{v}
```

---

## Game Automation (Valorant Insta-Lock)

### Prerequisites
- Valorant must be in **Windowed Fullscreen** mode
- Screen resolution: 1920x1080 (scale for other resolutions)
- Run Fylo Deck as **Administrator**

### Step 1: Find Agent Coordinates
1. Create a VMacro button with: `{getmouse}`
2. Open Valorant agent selection screen
3. Hover over the agent you want
4. Press the button - note the coordinates shown

### Step 2: Create Insta-Lock Macro
```
{mouse:380,480} wait:100 {lclick} wait:100 {mouse:960,780} wait:100 {lclick}
```

### Agent Coordinates (under maintenance) 

| Agent | X | Y | Macro |
|-------|---|---|-------|
| Jett | 380 | 480 | `{mouse:380,480} wait:100 {lclick} wait:100 {mouse:960,780} wait:100 {lclick}` |
| Reyna | 480 | 480 | `{mouse:480,480} wait:100 {lclick} wait:100 {mouse:960,780} wait:100 {lclick}` |
| Phoenix | 580 | 480 | `{mouse:580,480} wait:100 {lclick} wait:100 {mouse:960,780} wait:100 {lclick}` |
| Sage | 680 | 480 | `{mouse:680,480} wait:100 {lclick} wait:100 {mouse:960,780} wait:100 {lclick}` |
| Killjoy | 380 | 580 | `{mouse:380,580} wait:100 {lclick} wait:100 {mouse:960,780} wait:100 {lclick}` |
| Chamber | 480 | 580 | `{mouse:480,580} wait:100 {lclick} wait:100 {mouse:960,780} wait:100 {lclick}` |
| Raze | 580 | 580 | `{mouse:580,580} wait:100 {lclick} wait:100 {mouse:960,780} wait:100 {lclick}` |
| Omen | 680 | 580 | `{mouse:680,580} wait:100 {lclick} wait:100 {mouse:960,780} wait:100 {lclick}` |

### Resolution Scaling

| Resolution | Scale Factor | Example (Jett X=380) |
|------------|--------------|----------------------|
| 2560x1440 | ×1.33 | 505 |
| 1920x1080 | ×1.0 | 380 |
| 1600x900 | ×0.83 | 315 |
| 1366x768 | ×0.71 | 270 |
| 1280x720 | ×0.67 | 255 |

### ⚠️ Warning
- Use in **Custom Games** or **Practice Mode** only
- Automation in competitive matches may result in **account ban**
- Vanguard anti-cheat may detect automated inputs

---

## WebSocket Protocol

### Phone → PC Messages

| Type | Description | Payload |
|------|-------------|---------|
| `auth` | Authenticate device | token, deviceId, deviceName |
| `get_layout` | Request button layout | - |
| `trigger_action` | Execute button action | buttonId |
| `switch_page` | Switch to different page | pageId |
| `get_mouse_position` | Get current mouse pos | buttonId |
| `ping` | Keep connection alive | - |

### PC → Phone Messages

| Type | Description | Payload |
|------|-------------|---------|
| `auth_success` | Auth successful | deviceId, deviceToken |
| `auth_error` | Auth failed | error |
| `layout_data` | Button layout data | profile, currentPageId |
| `layout_updated` | Layout changed | profile |
| `action_result` | Action execution result | buttonId, success, message |
| `mouse_position` | Mouse coordinates | buttonId, x, y |
| `connection_status` | Connection state | status |
| `pong` | Ping response | - |

### Pairing Flow
1. Desktop starts server, generates token + QR code
2. Mobile scans QR (or enters IP:port + token manually)
3. Mobile connects via WebSocket, sends auth with token
4. Desktop shows approval dialog
5. User approves on desktop
6. Desktop sends `auth_success` + device token for future reconnections
7. Mobile requests layout, deck loads

---
## Usage Guide

### Initial Setup
1. **Start the desktop app** and click "Start Server" on the Dashboard
2. **Note the IP address, port, and pairing token** shown on the Dashboard
3. **Open the mobile app** and either:
   - Tap "Scan QR Code" and point at the desktop QR code
   - Enter IP, port, and token manually
4. **Approve the device** on the desktop when prompted
5. **Use the button grid** on your phone to trigger actions on your PC

### Creating Buttons
1. Open the desktop app Button Editor
2. Click an empty grid cell
3. Set label, icon, colors
4. Choose an action type
5. Configure the action details
6. Click Save

### Creating VMacro Buttons
1. Select Action Type: **VMacro**
2. Enter macro commands (see command reference above)
3. Use quick-insert buttons for common commands
4. Set repeat count and delay if needed
5. Click Save

### Mouse Location Buttons
1. Select Action Type: **Mouse Location**
2. Set X and Y coordinates
3. Choose action: Get, Set, Click, Double-Click, Right-Click
4. Click Save
5. Mobile app will show live coordinates for "Get" action 

---- 

## Security

- **LAN-only**: WebSocket server only accepts connections from private/local IPs
- **Pairing token**: One-time token for initial device pairing
- **Device approval**: Desktop user must approve each new device
- **Trusted devices**: Approved devices stored locally, get persistent token
- **Rate limiting**: Failed auth attempts are rate-limited per IP
- **No cloud**: Everything stays on your local network

---

## Troubleshooting
For Any Type of Help or Report. (Discord)[https://discord.gg/CykHx9GeAj], (website)[https://fylodeck.web.app], (Report Here)[https://forms.gle/gKa2mHRSDig7rBKr8]

## Other Project

 You can Visit Our Website (Fylo Ai)[https://fyloai.web.app/], (FyloTV)[https://fylotv.web.app/]
---

## Changelog
### v2.1.0
- Added VMacro mouse commands: `{mouse:x,y}`, `{lclick}`, `{rclick}`, `{dclick}`, `{mousedrag}`
- Added `{getmouse}` debug command
- Added Valorant insta-lock templates
- Added C# helper for reliable mouse automation
- Improved VMacro parser to handle double braces
- Added comprehensive logging for debugging
- Added VMacro system for keyboard automation
- Added mouse location tracking
- Added sticky keystroke and push-to-talk features
- Added theme customization
(Downlaod)[https://github.com/Mahinul-Islam-Mahin/Fylo-deck-Download/releases/tag/V2.1.0]

### v2.0.0
- Complete rewrite with Electron + React + Flutter
- WebSocket-based communication
- QR code pairing
- Device approval system
- Multiple page support

---

## License

MIT
