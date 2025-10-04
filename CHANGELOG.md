# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-10-04

### Added
- 🎉 Initial release of Persistent Terminal API
- 🖥️ Persistent terminal session management via REST API
- 🔄 Auto-execute commands (automatic newline addition)
- 📦 Smart circular output buffer with configurable size
- 📊 Terminal statistics and token estimation
- ⏰ Automatic cleanup of inactive sessions
- 🔒 Graceful shutdown handling
- 📂 Required `cwd` parameter for directory safety
- 👥 Multi-user isolation with permission checks
- 🆕 ANSI sequence cleaning (`clean=true` parameter) for token optimization
- 🎨 Web UI with xterm.js terminal emulator
- 🌓 Dark/Light theme support in Web UI
- 🎯 User filtering in Web UI
- 📝 Complete API documentation (English & Chinese)
- 🐍 Python client example
- 🔧 Environment variable configuration
- 📖 Comprehensive README and CONTRIBUTING guides

### API Endpoints
- `POST /api/terminals` - Create terminal session
- `POST /api/terminals/:id/input` - Send input to terminal
- `GET /api/terminals/:id/output` - Read terminal output
- `GET /api/terminals/:id/stats` - Get terminal statistics
- `GET /api/terminals` - List all terminals
- `DELETE /api/terminals/:id` - Terminate terminal
- `GET /api/health` - Health check

### Features
- Multiple output reading modes: `full`, `head`, `tail`, `head-tail`
- Incremental output reading with `since` parameter
- Token-optimized output with `clean=true` (30-90% reduction)
- Support for custom shells and environment variables
- Terminal size configuration (cols/rows)
- Auto-cleanup with configurable timeout
- CORS support

### Technical Details
- Built with TypeScript 5.9
- Express 5.x web framework
- node-pty for PTY management
- Circular buffer with smart truncation
- Multi-platform support (macOS, Linux, Windows)

### Documentation
- Complete API reference
- Usage examples (Bash, Python)
- AI assistant integration guide
- Troubleshooting guide
- Architecture documentation

### Security
- Permission-based terminal access
- User isolation
- Configurable CORS
- Input validation

## [Unreleased]

### Planned
- [ ] Authentication & authorization
- [ ] Rate limiting
- [ ] WebSocket support for real-time output
- [ ] Terminal session recording
- [ ] Command history
- [ ] Docker support
- [ ] Metrics & monitoring
- [ ] Additional client libraries (Node.js, Go, etc.)

---

## Release Notes

### v1.0.0 - First Stable Release

This is the first stable release of Persistent Terminal API, designed specifically for AI assistants to execute long-running commands without blocking.

**Key Highlights:**
- ✅ Production-ready REST API
- ✅ Token-optimized output for AI assistants
- ✅ Beautiful web UI included
- ✅ Multi-platform support
- ✅ Complete documentation

**Breaking Changes:** None (initial release)

**Migration Guide:** N/A (initial release)

**Known Issues:**
- No authentication (planned for v1.1.0)
- No rate limiting (planned for v1.1.0)

---

[1.0.0]: https://github.com/yourusername/persistent-terminal-api/releases/tag/v1.0.0
[Unreleased]: https://github.com/yourusername/persistent-terminal-api/compare/v1.0.0...HEAD
