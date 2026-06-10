# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository contains the HAI (Hyperspace AI CLI) v1.1.4 executable, a command-line tool that provides a unified proxy interface for connecting to multiple AI models (OpenAI, Claude, Gemini) through SAP's Hyperspace Portal. The proxy enables compliant and secure access to AI providers for development tools like Claude Code and Cursor.

Documentation: https://url.sap/hxxqon

## Key Commands

### Authentication
```bash
hai auth login          # Authenticate with Hyperspace Portal
hai auth status         # Check authentication status
hai auth logout         # Clear stored tokens
```

### Proxy Server
```bash
hai proxy start                    # Start proxy with TUI (default port 6655)
hai proxy start --port 8080        # Start on custom port
hai proxy start --headless         # Run without TUI (for CI/CD)
hai proxy start --verbose          # Enable debug logging
```

### Configuration
```bash
hai configure claude-code          # Auto-configure Claude Code to use HAI proxy
hai diagnose                       # Check configuration and database status
hai diagnose --print-config-file   # Display current config
```

### Shell Completion
```bash
hai completion bash                # Generate bash autocompletion script
hai completion zsh                 # Generate zsh autocompletion script
hai completion fish                # Generate fish autocompletion script
hai completion powershell          # Generate powershell autocompletion script
```

### Global Flags
- `--config <path>`: Custom config file (default: `~/.config/hai/config.yaml`)
- `--database-path <path>`: SQLite database location (default: `~/.config/hai/database.db`)
- `--log-file <path>`: Write logs to file
- `--verbose`: Enable detailed logging (HTTP requests, token operations, keyring access)
- `--disable-background-refresh`: Disable automatic OIDC token refresh
- `--use-keyring`: Store tokens in system keyring (enabled by default)

## Architecture

### Core Components

1. **Authentication Layer**: Manages OIDC authentication with Hyperspace Portal
   - Automatic token refresh in background (can be disabled with `--disable-background-refresh`)
   - System keyring integration for secure credential storage (Keychain/Secret Service/Credential Manager)
   - Session persistence via SQLite database

2. **Proxy Server**: Local HTTP server that acts as a unified gateway
   - Default port: 6655 (configurable)
   - Supports multiple AI providers: OpenAI, Claude (Anthropic), Gemini
   - Two modes: TUI (interactive with real-time logs) and headless (CI/CD friendly)
   - Auto-generated UUID API keys per session (or fixed key with `--dangerous-api-key` for testing)

3. **Configuration Management**: 
   - Primary config: `~/.config/hai/config.yaml`
   - Database: `~/.config/hai/database.db` (session tracking and request logging)
   - Tool-specific configs updated via `hai configure` command

4. **Tool Integration**: Automated configuration for AI coding tools
   - Claude Code: Updates `~/.claude/settings.json` and `~/.claude.json`
   - Preserves existing settings, only modifies HAI-specific fields
   - Creates backups before modifying existing files

### Workspace Flow

The proxy uses a workspace concept where you select which AI provider workspace to use (determined during authentication and proxy start). The `--verbose` flag provides detailed logs about workspace selection.

### Request Logging

Optional request logging to database is enabled by setting `--database-path`. The database path must be specified for session history and detailed request tracking.

## Typical Workflows

### First-Time Setup
1. Authenticate: `hai auth login`
2. Start proxy: `hai proxy start`
3. Configure Claude Code: `hai configure claude-code`
4. Verify: `hai diagnose`
5. Optional: Set up shell completion (e.g., `hai completion bash > ~/.hai-completion.bash` and source it)

### Daily Development
1. Check auth status: `hai auth status`
2. Start proxy if not running: `hai proxy start`
3. Use Claude Code normally (automatically routes through HAI proxy)

### Troubleshooting
- Use `hai diagnose` to check configuration and database status
- Add `--verbose` flag to any command for detailed debugging
- Use `--log-file <path>` to persist logs for analysis
- Check authentication: `hai auth status`
- Verify proxy connectivity: ensure port 6655 (or custom port) is not blocked

## Important Notes

- The proxy must be running for AI tools configured with HAI to work
- Authentication tokens are automatically refreshed in the background by default
- Session state persists in SQLite database at `~/.config/hai/database.db`
- The `--dangerous-api-key` flag should NEVER be used in production or committed to version control
- TUI mode provides interactive workspace selector and real-time usage tracking
- Headless mode requires workspace to be pre-configured (suitable for automation)
