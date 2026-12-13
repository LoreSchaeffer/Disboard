<p align="center">
  <img src="icons/icon.png" alt="Disboard" width="128" height="128">
</p>

<h1 align="center">Disboard</h1>

<p align="center">
  A desktop soundboard and music player for tabletop sessions, streams and Discord voice channels.
</p>

<p align="center">
  <a href="https://github.com/LoreSchaeffer/Disboard/releases/latest"><img src="https://img.shields.io/github/v/release/LoreSchaeffer/Disboard?label=release" alt="Latest release"></a>
  <a href="https://github.com/LoreSchaeffer/Disboard/actions/workflows/build.yml"><img src="https://github.com/LoreSchaeffer/Disboard/actions/workflows/build.yml/badge.svg" alt="Build status"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-blue" alt="Platforms">
  <img src="https://img.shields.io/badge/license-BSD--3--Clause-green" alt="License">
</p>

---

## Features

- **Music board**: a customizable grid of buttons with a full player (play/pause, seek, next/previous, repeat one/all, shuffle and volume).
- **SFX board**: a separate grid for sound effects. Several effects can play at the same time, and you can stop one or all of them.
- **Multiple media sources** for each button: local audio/video files or direct URLs.
- **Per-button customization**: title, volume override, loop, start/end crop and custom colors for text, background and border (normal, hover and active).
- **Profiles**: as many grid profiles as you want for each board, each with its own size (up to 50×50). You can import and export them as `.zip` files, including their tracks.
- **Discord integration**: connect your own bot and stream playback straight into a voice channel.
- **Remote control**: a built-in HTTP + WebSocket server, with optional authentication, for controlling Disboard from other devices or tools (Stream Deck, web panels, scripts…).
- **Dual audio output**: pick separate devices for main output and preview, each with its own volume.
- **Cross-platform**: Windows, macOS and Linux.

## Installation

Download the latest build for your platform from the [Releases](https://github.com/LoreSchaeffer/Disboard/releases/latest) page:

| Platform | Package                |
|----------|------------------------|
| Windows  | `.exe` (NSIS installer) |
| macOS    | `.dmg` / `.zip`         |
| Linux    | `.AppImage` / `.deb`    |

### macOS

Disboard is not signed or notarized with an Apple Developer certificate, so macOS Gatekeeper blocks it the first time you open it. To install it:

1. Open the `.dmg` and drag **Disboard** into the **Applications** folder.
2. Open Disboard once. macOS will say it cannot verify the developer. Click **Done** (or **Cancel**).
3. Go to **System Settings → Privacy & Security**, scroll down to the **Security** section and click **Open Anyway** next to the message about Disboard.
4. Confirm with **Open Anyway** and enter your password if asked. From then on, Disboard opens normally.

If macOS says that **“Disboard” is damaged and can’t be opened**, the app is fine: macOS adds this quarantine flag to unsigned apps downloaded from the internet. Remove the flag from the Terminal and open the app again:

```bash
xattr -dr com.apple.quarantine /Applications/Disboard.app
```

> [!TIP]
> On macOS 14 (Sonoma) and earlier you can also right-click (or Control-click) the app in **Applications**, choose **Open**, then click **Open** in the dialog.

## Configuration

Open **Settings** from the title bar. It has the **General**, **Audio**, **Discord** and **Tracks** pages.

Some options are not in the UI yet. You can set them in `settings.json`, inside the app's user data folder:

| OS      | Path                                                        |
|---------|-------------------------------------------------------------|
| Windows | `%APPDATA%\disboard\data\config\settings.json`              |
| macOS   | `~/Library/Application Support/disboard/data/config/settings.json` |
| Linux   | `~/.config/disboard/data/config/settings.json`              |

Disboard watches this file and applies valid changes while it is running.

### Discord bot

1. Create an application and a bot in the [Discord Developer Portal](https://discord.com/developers/applications).
2. Invite the bot to your server with permission to **connect** and **speak** in voice channels.
3. In **Settings → Discord**, enable the integration, paste the bot token and pick the guild (server) and voice channel.

### Remote server

```json
{
  "remoteServer": {
    "enabled": true,
    "port": 4466,
    "authEnabled": true,
    "username": "admin",
    "password": "change-me"
  }
}
```

<details>
<summary><b>Remote protocol overview</b></summary>

All messages are JSON over WebSocket at `ws://<host>:<port>`:

```json
{ "op": "player:play_pause", "nonce": "optional-id", "args": [] }
```

- **Authentication** (only when it is enabled): the first message must be `auth:identify` with `args: [username, password]`, sent within 15 seconds. The response contains an `authToken`. Use it as the `?token=` query parameter for HTTP requests to `/api/*`.
- **Requests** (`grid_profiles:get_all`, `grid_profiles:get`, `grid_profiles:get_active`, `grid_profiles:buttons:get`, `tracks:get_all`, `tracks:get`, `settings:get`) get an answer with op `<op>:response`, plus `success`, `data` or `error`, and the original `nonce`.
- **Commands** (`player:play`, `player:pause`, `player:play_pause`, `player:next`, `player:previous`, `player:stop`, `player:seek`, `player:play_button`, `player:stop_sfx`, `player:volume`, `player:mute`, `player:repeat_mode`, `player:shuffle_mode`, `settings:set_*`, `window:open_board`) are fire-and-forget.
- **Events**: state changes are broadcast to every connected client as `{ "op": "<channel>", "args": [...] }`.
- **HTTP**: `GET /api/thumbnail/<id>` returns button and track thumbnails.

</details>

## Development

### Prerequisites

- [Node.js](https://nodejs.org/) 22+ (CI uses Node 25)
- A native build toolchain. It is needed because `@discordjs/opus` is rebuilt for Electron during `npm install`:
  - **Windows**: Visual Studio Build Tools (C++ workload) and Python 3
  - **macOS**: Xcode Command Line Tools
  - **Linux**: `build-essential`, `libssl-dev`, `pkg-config`, `python3`

### Getting started

```bash
git clone https://github.com/LoreSchaeffer/Disboard.git
cd Disboard
npm install
npm run dev
```

### Scripts

| Command           | Description                                            |
|-------------------|--------------------------------------------------------|
| `npm run dev`     | Start the app in development mode with hot reload      |
| `npm run build`   | Build main, preload and renderer bundles into `out/`   |
| `npm start`       | Preview the production build                           |
| `npm run package` | Build and package an unpacked app into `dist/`         |
| `npm run make`    | Build and create installers for the current platform   |
| `npm run lint`    | Run ESLint                                             |

### Tech stack

[Electron](https://www.electronjs.org/) · [electron-vite](https://electron-vite.org/) · [React 19](https://react.dev/) · TypeScript · [discord.js](https://discord.js.org/) + `@discordjs/voice` · FFmpeg (`fluent-ffmpeg`) · [Zod](https://zod.dev/) · `electron-store`

### Project structure

```
src/
├── main.ts            # Electron entry point
├── preload.ts         # Context bridge exposed to the renderer
├── main/
│   ├── ipc/           # IPC handlers (player, profiles, tracks, settings, Discord…)
│   ├── storage/       # Persistent stores (settings, profiles, tracks, cache)
│   └── utils/         # Discord bot, FFmpeg, downloads, remote server
├── shared/            # Code shared between main and renderer
├── types/             # Zod schemas and shared types
└── ui/                # React renderer (windows, components, contexts, hooks)
```

## Releases

Every push to `main` triggers the [build workflow](.github/workflows/build.yml). It builds the app on Windows, macOS and Linux and uploads the installers to a draft GitHub release named after the version in `package.json`. Once all three builds succeed, the release is published automatically.

To make a new release, bump `version` in `package.json` and merge into `main`.

## License

Distributed under the BSD 3-Clause License.

## Author

**LoreSchaeffer**: [lorenzo@multicore.network](mailto:lorenzo@multicore.network)
