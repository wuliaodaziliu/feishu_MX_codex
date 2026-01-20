# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Feishu (Lark) ↔ Codex CLI Bridge** - a Node.js application that creates a bidirectional bridge between Feishu chat platform and Codex CLI. It enables:
- Receiving messages from Feishu bots and sending them to Codex CLI
- Capturing Codex CLI output and sending it back to Feishu (via webhook or direct message)

## Architecture

The application follows a bridge pattern with these key components:

### Core Files
- **[bridge.js](bridge.js)** (590 lines) - Main application logic
- **[config.json](config.json)** - Configuration with Feishu credentials and operational settings
- **[package.json](package.json)** - Dependencies and scripts

### Key Dependencies
- `@larksuiteoapi/node-sdk` - Official Feishu/Lark SDK for Node.js
- `node-pty` - Pseudoterminal interface for spawning CLI processes

### Operational Modes
1. **`tui` mode** (interactive) - Preserves CLI context between messages
2. **`exec` mode** (non-interactive) - Executes commands independently

### Output Sources
1. **`session`** - Reads from Codex session logs (cleaner output)
2. **`pty`** - Direct terminal output capture

## Development Commands

### Installation & Setup
```bash
npm install
```

### Running the Application
```bash
npm start
```

### Configuration Management
- **Primary config**: `config.json` (gitignored, contains secrets)
- **Template**: `config.example.json` (mentioned in README but currently deleted)
- **Environment override**: Use `WORKING_DIR` environment variable or `--dir` CLI argument

### Key Configuration Fields
- `appId` / `appSecret` - Feishu application credentials
- `webhookUrl` - Group bot webhook URL
- `allowedOpenIds` - User whitelist for CLI control
- `codexCommand` / `codexArgs` - Codex CLI executable and arguments
- `mode` - `tui` (interactive) or `exec` (non-interactive)
- `outputSource` - `session` (clean) or `pty` (raw)

## Codebase Structure

### Main Application Flow (bridge.js)
1. **Configuration Loading** - Loads `config.json` with environment overrides
2. **Feishu Connection** - Establishes WebSocket connection using Feishu SDK
3. **Codex Process Management** - Spawns and manages Codex CLI process via `node-pty`
4. **Message Processing** - Handles bidirectional message flow:
   - Feishu → Codex: User messages sent to CLI input
   - Codex → Feishu: CLI output captured and sent to webhook
5. **Output Sanitization** - Removes ANSI codes and UI artifacts from CLI output

### Security Features
- **User Whitelisting**: Only `allowedOpenIds` can control the CLI
- **Working Directory Restriction**: Limits Codex operations to specified directory
- **Input Validation**: Validates commands and user permissions

### Event Handling
- **Feishu Events**: WebSocket-based `im.message.receive_v1` events
- **CLI Output**: Real-time terminal output capture with idle push timers
- **Error Handling**: Graceful handling of process exits and connection failures

## Development Notes

### Node.js Requirements
- Requires Node.js >= 18
- Codex CLI must be installed locally and accessible via command line

### Feishu Integration
- Requires Feishu enterprise account with bot permissions
- Application must be created in Feishu Open Platform with:
  - Robot capability enabled
  - `im.message.receive_v1` event subscription
  - Long connection mode configured

### Testing Considerations
- No automated tests currently implemented
- Manual testing requires active Feishu bot and Codex CLI installation
- Debug mode can be enabled via `debugLogs: true` in config

### Common Issues & Solutions
1. **"Application not establishing long connection"**: Verify `appId`/`appSecret` and ensure application is published
2. **"Output has garbled characters"**: Use `mode: "tui"` with `outputSource: "session"` for cleaner output
3. **"Missing config file"**: Copy `config.example.json` to `config.json` and fill required values

## File References

When working with this codebase:
- Configuration changes should be made in **[config.json](config.json)**
- Application logic is in **[bridge.js](bridge.js)**
- Dependencies are managed in **[package.json](package.json)**
- Chinese documentation is available in **[README.md](README.md)**