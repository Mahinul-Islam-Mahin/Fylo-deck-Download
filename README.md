# LAN Stream Deck

A production-ready LAN-based virtual Stream Deck system. Use your phone as a customizable controller for your PC over your local network — no cloud required.

## Architecture

```
┌─────────────────────┐         WebSocket          ┌─────────────────────┐
│   Desktop App       │◄──────────────────────────►│   Mobile App        │
│   (Electron)        │    LAN-only, JSON protocol  │   (Flutter)         │
│                     │                             │                     │
│  ┌───────────────┐  │                             │  ┌───────────────┐  │
│  │ WebSocket Srv │  │     Pairing: QR + Token     │  │ WebSocket Svc │  │
│  │ Action Engine │  │     Auth: Token + Approval   │  │ Deck UI       │  │
│  │ Storage (JSON)│  │     Real-time events         │  │ Page Switcher │  │
│  │ QR Generator  │  │                             │  │ Connection Mgr│  │
│  │ Security      │  │                             │  └───────────────┘  │
│  └───────────────┘  │                             │                     │
└─────────────────────┘                             └─────────────────────┘
```

## Project Structure

```
stream-deck/
├── desktop/                          # Electron desktop app
│   ├── package.json
│   ├── tsconfig.main.json
│   ├── tsconfig.renderer.json
│   ├── webpack.config.js
│   └── src/
│       ├── main/                     # Electron main process
│       │   ├── main.ts               # Entry point, IPC handlers
│       │   ├── preload.ts            # Context bridge
│       │   ├── models/
│       │   │   ├── types.ts          # All TypeScript interfaces
│       │   │   └── messages.ts       # WebSocket message protocol
│       │   ├── server/
│       │   │   └── index.ts          # WebSocket server
│       │   ├── storage/
│       │   │   └── index.ts          # JSON-based local storage
│       │   ├── actions/
│       │   │   └── index.ts          # Action execution engine
│       │   ├── security/
│       │   │   └── index.ts          # Auth, rate limiting
│       │   ├── pairing/
│       │   │   └── index.ts          # QR code generation
│       │   └── utils/
│       └── renderer/                 # React UI
│           ├── index.html
│           ├── index.tsx
│           ├── App.tsx
│           ├── types/
│           │   └── index.ts          # Renderer type definitions
│           ├── hooks/
│           │   └── useApp.ts         # Main app state hook
│           ├── components/
│           │   ├── Sidebar.tsx
│           │   ├── ApprovalDialog.tsx
│           │   ├── ButtonEditorModal.tsx
│           │   └── Toast.tsx
│           ├── pages/
│           │   ├── DashboardPage.tsx
│           │   ├── EditorPage.tsx
│           │   ├── DevicesPage.tsx
│           │   └── SettingsPage.tsx
│           └── styles/
│               └── global.css
│
└── mobile/                           # Flutter mobile app
    ├── pubspec.yaml
    └── lib/
        ├── main.dart                 # App entry, providers, splash
        ├── core/
        │   ├── models/
        │   │   └── models.dart       # All Dart model classes
        │   └── services/
        │       ├── websocket_service.dart  # WebSocket client
        │       └── storage_service.dart    # SharedPreferences
        ├── features/
        │   ├── pairing/
        │   │   └── screens/
        │   │       └── pairing_screen.dart # Connect + QR scan
        │   ├── deck/
        │   │   └── screens/
        │   │       └── deck_screen.dart    # Button grid controller
        │   └── settings/
        │       └── screens/
        │           └── settings_screen.dart
        └── shared/
            └── theme/
                └── app_theme.dart    # Dark theme definition
```

## Supported Action Types

| Type | Description | Configuration |
|------|-------------|---------------|
| `open_app` | Launch an executable | path, args, workingDirectory |
| `open_website` | Open URL in browser | url |
| `open_folder` | Open folder in explorer | path |
| `open_file` | Open file with default app | path |
| `hotkey` | Simulate key combination | keys[] |
| `command` | Run shell command | command, shell |
| `media_control` | Play/pause/next/volume | action |

## WebSocket Protocol

### Phone → PC
```json
{ "type": "auth", "token": "abc123", "deviceId": "uuid", "deviceName": "My Phone" }
{ "type": "get_layout" }
{ "type": "trigger_action", "buttonId": "btn_1" }
{ "type": "switch_page", "pageId": "page_2" }
{ "type": "ping" }
```

### PC → Phone
```json
{ "type": "auth_success", "deviceId": "uuid" }
{ "type": "auth_error", "error": "message" }
{ "type": "layout_data", "profile": {...}, "currentPageId": "..." }
{ "type": "layout_updated", "profile": {...} }
{ "type": "action_result", "buttonId": "btn_1", "success": true, "message": "..." }
{ "type": "connection_status", "status": "pending_approval" }
{ "type": "pong" }
```

### Pairing Flow
1. Desktop starts server, generates token + QR code
2. Mobile scans QR (or enters IP:port + token manually)
3. Mobile connects via WebSocket, sends auth with token
4. Desktop shows approval dialog
5. User approves on desktop
6. Desktop sends `auth_success` + device token for future reconnections
7. Mobile requests layout, deck loads

## Setup Instructions

### Desktop App

**Prerequisites:**
- Node.js 18+
- npm or yarn

**Install & Run:**
```bash
cd desktop
npm install
npm run build
npm start
```

**Development mode:**
```bash
cd desktop
npm install
npm run dev          # Starts webpack dev server for renderer
npm run dev:main     # Watches and compiles main process
# In another terminal:
npm run start        # Start Electron
```

**Build installer:**
```bash
cd desktop
npm run dist
# Output in desktop/release/
```

### Mobile App

**Prerequisites:**
- Flutter SDK 3.0+
- Android Studio / Xcode

**Install & Run:**
```bash
cd mobile
flutter pub get
flutter run
```

**Build APK:**
```bash
cd mobile
flutter build apk --release
# Output: mobile/build/app/outputs/flutter-apk/app-release.apk
```

**Build iOS:**
```bash
cd mobile
flutter build ios --release
```

## Usage

1. **Start the desktop app** and click "Start Server" on the Dashboard
2. **Note the IP address, port, and pairing token** shown on the Dashboard
3. **Open the mobile app** and either:
   - Tap "Scan QR Code" and point at the desktop QR code
   - Enter IP, port, and token manually
4. **Approve the device** on the desktop when prompted
5. **Use the button grid** on your phone to trigger actions on your PC
6. **Create buttons** in the desktop Button Editor:
   - Click an empty grid cell
   - Set label, icon, colors
   - Choose an action type
   - Configure the action details
   - Save

## Security

- **LAN-only**: WebSocket server only accepts connections from private/local IPs
- **Pairing token**: One-time token for initial device pairing
- **Device approval**: Desktop user must approve each new device
- **Trusted devices**: Approved devices stored locally, get persistent token
- **Rate limiting**: Failed auth attempts are rate-limited per IP
- **No cloud**: Everything stays on your local network

## Configuration

Desktop config stored in `%APPDATA%/lan-stream-deck/streamdeck-data/config.json`:
```json
{
  "port": 4587,
  "autoStart": true,
  "requireApproval": true,
  "theme": "dark"
}
```

## Future Features

- OBS integration
- Macro chains / sequences
- Custom icon uploads
- Multi-phone support
- mDNS auto-discovery
- iOS support
- Plugin system
- Toggle/live state buttons
- Text snippet paste
- App-specific integrations

## License

MIT
