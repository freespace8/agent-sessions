# CLAUDE.md - Agent Sessions

## Project Overview

Agent Sessions is a macOS desktop application for monitoring all running Claude Code sessions. It provides a unified dashboard to view session statuses, switch between terminal windows, and track which sessions need attention.

**Current Version:** 0.1.3
**Platform:** macOS only (Monterey+)
**Terminal Support:** iTerm2 and Terminal.app

## Tech Stack

### Backend (Rust/Tauri)
- **Tauri 2.x** - Cross-platform desktop framework
- **sysinfo** - Process detection and system information
- **tauri-plugin-global-shortcut** - Global hotkey registration
- **serde/serde_json** - Serialization for IPC

### Frontend (React/TypeScript)
- **React 19** with TypeScript
- **Vite 7** - Build tooling
- **Tailwind CSS 4** with custom theme
- **shadcn/ui** - UI component library (Radix primitives)
- **Tauri API** - IPC with Rust backend

## Directory Structure

```
agent-sessions/
├── src/                      # React frontend
│   ├── components/           # UI components
│   │   ├── ui/              # shadcn/ui components (button, card, badge, dialog)
│   │   ├── SessionCard.tsx  # Individual session display
│   │   ├── SessionGrid.tsx  # Grid layout for sessions
│   │   └── Settings.tsx     # Hotkey configuration dialog
│   ├── hooks/
│   │   └── useSessions.ts   # Session polling and state management
│   ├── types/
│   │   └── session.ts       # TypeScript interfaces
│   ├── lib/
│   │   └── utils.ts         # Utility functions (cn)
│   ├── App.tsx              # Main app component
│   ├── main.tsx             # Entry point
│   └── index.css            # Global styles and theme
├── src-tauri/               # Rust backend
│   ├── src/
│   │   ├── lib.rs          # Main Tauri app setup, commands, tray
│   │   ├── main.rs         # Entry point
│   │   ├── session.rs      # Session detection and JSONL parsing
│   │   ├── process.rs      # Claude process detection
│   │   └── terminal.rs     # AppleScript terminal focusing
│   ├── capabilities/       # Tauri permission config
│   ├── icons/             # App icons (various sizes)
│   ├── Cargo.toml         # Rust dependencies
│   └── tauri.conf.json    # Tauri configuration
├── scripts/
│   └── release.sh         # Build, sign, notarize script
├── docs/                   # Documentation and GitHub Pages
└── package.json           # Node.js dependencies
```

## Architecture

### Session Detection Flow

1. **Process Detection** (`process.rs`):
   - Scans system processes for Claude Code instances
   - Identifies Claude by checking if first arg is "claude" or ends with "/claude"
   - Collects PID, working directory, CPU usage

2. **Session Parsing** (`session.rs`):
   - Reads `~/.claude/projects/<encoded-path>/*.jsonl` files
   - Matches active processes to their session files
   - Parses JSONL to determine session state:
     - `waiting` - Assistant sent text-only response, awaiting user input
     - `thinking` - User sent message, Claude generating response
     - `processing` - Tool is executing
     - `idle` - No recent activity

3. **Frontend Polling** (`useSessions.ts`):
   - Polls `get_all_sessions` every 3 seconds
   - Updates tray icon with active/waiting counts
   - Sorts sessions by status priority (active > waiting > idle)

### Key Tauri Commands

```rust
#[tauri::command]
fn get_all_sessions() -> SessionsResponse      // Main session fetch
fn focus_session(pid: u32, project_path: String) -> Result<(), String>  // Focus terminal
fn update_tray_title(app: AppHandle, total: usize, waiting: usize) -> Result<(), String>
fn register_shortcut(app: AppHandle, shortcut: String) -> Result<(), String>
fn unregister_shortcut(app: AppHandle) -> Result<(), String>
```

### Terminal Focusing

Uses AppleScript to:
1. Get TTY for process PID
2. Search iTerm2 sessions by TTY
3. Fall back to Terminal.app if iTerm2 not found
4. Fall back to matching by project name

## Development

### Prerequisites
- Node.js 18+
- Rust (via rustup)
- Xcode Command Line Tools (for macOS)

### Commands

```bash
# Install dependencies
npm install

# Development mode (hot reload)
npm run tauri dev

# Build for production
npm run tauri build

# Type check
npm run build  # runs tsc && vite build

# Run Rust tests
cd src-tauri && cargo test
```

### Development Server
- Frontend: `http://localhost:1420`
- HMR enabled for React
- Vite watches `src/`, ignores `src-tauri/`

## Code Conventions

### TypeScript/React
- Use `@/` path alias for imports from `src/`
- Functional components with hooks
- Props interfaces defined inline or in `types/`
- Use shadcn/ui components from `components/ui/`
- Status colors defined in CSS custom properties

### Rust
- Use `#[tauri::command]` for IPC functions
- Return `Result<T, String>` for fallible operations
- Use `serde` derive macros with `#[serde(rename_all = "camelCase")]`
- Test private functions with `#[cfg(test)] mod tests`

### Styling
- Tailwind utility classes
- Custom theme in `index.css` using oklch colors
- Status colors: `--status-waiting`, `--status-thinking`, `--status-processing`, `--status-idle`
- Dark theme only (no light mode)

## Session Status Logic

```
Assistant message with tool_use → Processing
Assistant message (text only)  → Waiting
User message (regular)         → Thinking
User message (tool_result)     → Thinking/Processing
User message (local command)   → Waiting  (/clear, /help, etc.)
Unknown + file active          → Thinking
Unknown + file inactive        → Idle
```

## Testing

### Rust Unit Tests
Located in `src-tauri/src/session.rs` and `src-tauri/src/process.rs`:
- Path conversion tests
- Tool use/result detection
- Status determination logic
- Serialization roundtrips

```bash
cd src-tauri && cargo test
```

## Building & Releasing

### Local Build
```bash
npm run tauri build
# Output: src-tauri/target/release/bundle/
```

### Release Process (`scripts/release.sh`)

Requires environment variables:
- `APPLE_ID` - Apple ID email
- `APPLE_PASSWORD` - App-specific password
- `APPLE_TEAM_ID` - Developer Team ID

```bash
# Full release (both architectures)
./scripts/release.sh

# Single architecture
./scripts/release.sh --arch aarch64

# Skip build (use existing)
./scripts/release.sh --skip-build
```

Creates signed and notarized DMGs in `release/` directory.

### Distribution
- Homebrew: `brew install ozankasikci/tap/agent-sessions`
- DMG: GitHub Releases

## Key Files to Know

| File | Purpose |
|------|---------|
| `src-tauri/tauri.conf.json` | App config, version, window settings |
| `src-tauri/src/session.rs` | Core session detection logic |
| `src/hooks/useSessions.ts` | Frontend session state management |
| `src/components/SessionCard.tsx` | Session UI and status display |
| `src/index.css` | Theme and custom properties |

## Common Tasks

### Adding a New Tauri Command
1. Add function in `src-tauri/src/lib.rs` with `#[tauri::command]`
2. Register in `invoke_handler` macro
3. Call from frontend: `await invoke('command_name', { args })`

### Adding a New Session Status
1. Add variant to `SessionStatus` enum in `session.rs`
2. Update `determine_status()` logic
3. Update `status_sort_priority()` if needed
4. Add to TypeScript `SessionStatus` type
5. Add to `statusConfig` in `SessionCard.tsx`
6. Add CSS variable if new color needed

### Modifying the Tray Icon
- Icon file: `src-tauri/icons/tray-icon.png`
- Must be template image (monochrome) for macOS
- Embedded at compile time via `include_bytes!`

## Debugging

### Rust Logs
Use `println!` or `eprintln!` - visible in terminal running `tauri dev`

### Frontend DevTools
- Open with Cmd+Option+I in dev mode
- Console shows Tauri invoke errors

### Common Issues
- **Sessions not detected**: Check if Claude processes have correct cwd
- **Focus not working**: Verify iTerm2/Terminal has accessibility permissions
- **Hotkey not registering**: Check for conflicts with other apps
