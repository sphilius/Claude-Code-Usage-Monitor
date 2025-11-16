# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Claude Code Usage Monitor is a production-ready Python terminal application that provides real-time monitoring of Claude AI token usage. The project tracks token consumption, calculates burn rates, and predicts when tokens will be depleted across different Claude subscription plans.

**Current Status**: v1.0.15 - Production/Stable, published on PyPI as `claude-monitor`

## Core Architecture

### Project Structure
This is a single-file Python application (551 lines) with modern packaging:
- **claude_monitor.py**: Main application containing all monitoring logic at claude_monitor.py:1
- **check_dependency.py**: Dependency verification module for Node.js and npm at check_dependency.py:1
- **pyproject.toml**: Modern Python packaging configuration with hatchling build backend
- **ccusage CLI integration**: External dependency on `ccusage` npm package for data fetching

### Key Components
- **Data Collection**: Uses `ccusage blocks --json` to fetch Claude usage data via run_ccusage() at claude_monitor.py:20
- **Session Management**: Tracks 5-hour rolling session windows with automatic detection
- **Plan Detection**: Supports Pro (~7K), Max5 (~35K), Max20 (~140K), and custom_max (auto-detected) plans
- **Real-time Display**: Terminal UI with Rich library for progress bars and burn rate calculations
- **Console Scripts**: Single entry point (`claude-monitor`) calling main() at claude_monitor.py:249

### Key Functions
- `run_ccusage()`: Executes ccusage CLI and parses JSON output at claude_monitor.py:20
- `calculate_hourly_burn_rate()`: Analyzes token consumption patterns from the last hour at claude_monitor.py:101
- `create_token_progress_bar()`: Creates visual progress bars with color coding at claude_monitor.py:61
- `create_time_progress_bar()`: Shows time remaining until session reset at claude_monitor.py:75
- `main()`: Entry point function for console script integration at claude_monitor.py:249
- Session tracking logic handles overlapping 5-hour windows and automatic plan switching

## Installation and Usage

### Installation Methods

#### Method 1: uv (Recommended - Easiest)
```bash
# Install from PyPI with uv
uv tool install claude-monitor

# Run from anywhere
claude-monitor
```

#### Method 2: pip (Traditional)
```bash
# Install from PyPI
pip install claude-monitor

# If command not found, add to PATH
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Run from anywhere
claude-monitor
```

#### Method 3: Development Mode
```bash
# Clone repository
git clone https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor.git
cd Claude-Code-Usage-Monitor

# Option A: Install with uv for development
uv sync
uv run claude_monitor.py

# Option B: Traditional virtual environment
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
pip install -e .
claude-monitor
```

### Running the Monitor

#### Standard Usage
```bash
# Default mode (Pro plan, auto-detection enabled)
claude-monitor

# Different plans
claude-monitor --plan max5
claude-monitor --plan max20
claude-monitor --plan custom_max

# Custom configuration
claude-monitor --reset-hour 9 --timezone US/Eastern
```

#### Development Mode
```bash
# Direct script execution
python claude_monitor.py
./claude_monitor.py  # If made executable

# With uv in development
uv run claude_monitor.py --plan max5
```

## Development Commands

### Code Quality Tools

#### Ruff (Linting and Formatting)
```bash
# Install development dependencies
pip install -e .[dev]

# Lint code
ruff check .

# Format code
ruff format .

# Auto-fix issues
ruff check --fix .
```

#### Pre-commit Hooks
```bash
# Install pre-commit
uv tool install pre-commit --with pre-commit-uv

# Install hooks
pre-commit install

# Run manually on all files
pre-commit run --all-files
```

### Building and Testing

#### Package Building
```bash
# Build package with uv
uv build

# Verify build artifacts
ls dist/  # Should show .whl and .tar.gz files
```

#### Testing Installation Locally
```bash
# Test local installation
uv tool install --editable .

# Verify command works
claude-monitor --help

# Test uninstall
uv tool uninstall claude-monitor
```

#### Manual Testing (No Automated Tests Yet)
Currently no automated test suite. Manual testing involves:
- Running on different platforms (Linux, macOS, Windows)
- Testing with different Python versions (3.7+)
- Verifying plan detection and session tracking
- Testing console script entry points
- Checking dependency auto-installation

**TODO**: Implement pytest test suite with:
- Unit tests for core functions
- Integration tests for ccusage interaction
- Cross-platform CI/CD pipeline
- Coverage reporting

## Dependencies

### Python Dependencies (Managed by pip/uv)
- **pytz**: Python timezone handling library
- **rich>=13.0.0**: Terminal UI library for progress bars and formatting

### External Dependencies (Auto-checked)
- **Node.js**: Required for npm/npx (checked via check_dependency.py)
- **npm/npx**: Package manager for installing ccusage (checked via check_dependency.py)
- **ccusage**: npm package for Claude token usage data (installed via npx if needed)

### Standard Library Usage
- subprocess: For executing ccusage CLI commands
- json: For parsing ccusage output
- datetime/timedelta: For session time calculations
- argparse: For command-line interface
- threading: For concurrent operations
- termios: For terminal handling on Unix-like systems

## Development Notes

### Session Logic
The monitor operates on Claude's 5-hour rolling session system:
- Sessions start with first message and last exactly 5 hours
- Multiple sessions can be active simultaneously
- Token limits apply per 5-hour session window
- Burn rate calculated from all sessions in the last hour
- Auto-detection switches to custom_max when Pro limit exceeded

### Plan Detection
- Starts with Pro plan (7K tokens) by default
- Automatically switches to custom_max when Pro limit exceeded
- custom_max scans previous sessions to find actual token limits
- Supports manual plan specification via command line
- Smart detection notifies user when switching occurs

### Terminal Handling
- Uses Rich library for modern terminal UI
- Cross-platform support with termios for Unix-like systems
- Proper cursor management and cleanup on exit
- Color-coded progress bars (green/red for tokens, blue for time)
- 3-second refresh rate without screen flicker

## Package Structure

### PyPI Package Configuration
The `pyproject.toml` defines:
```toml
[project]
name = "claude-monitor"
version = "1.0.15"
requires-python = ">=3.8"
dependencies = ["pytz", "rich>=13.0.0"]

[project.scripts]
claude-monitor = "claude_monitor:main"
```

### Build Configuration
- **Build backend**: hatchling (modern Python build system)
- **Python requirement**: >=3.8 for compatibility
- **Package includes**: Main script, dependency checker, documentation files
- **Console script**: `claude-monitor` command calls main() function

### File Organization
```
Claude-Code-Usage-Monitor/
├── claude_monitor.py          # Main application (551 lines)
├── check_dependency.py        # Dependency verification module
├── pyproject.toml            # Modern Python package configuration
├── README.md                 # User documentation
├── CLAUDE.md                 # This file - Claude Code guidance
├── DEVELOPMENT.md            # Development roadmap
├── CONTRIBUTING.md           # Contribution guidelines
├── TROUBLESHOOTING.md        # Common issues and solutions
├── CHANGELOG.md              # Version history
├── LICENSE                   # MIT License
├── .ruff.toml               # Ruff configuration
├── .pre-commit-config.yaml  # Pre-commit hooks
├── .vscode/                 # VS Code settings
└── .github/                 # GitHub workflows and templates
```

## Current Development Status

### ✅ Completed Features
- ✅ PyPI package distribution
- ✅ uv tool installation support
- ✅ Real-time monitoring with 3-second refresh
- ✅ Multi-plan support (Pro, Max5, Max20, custom_max)
- ✅ Auto-detection and plan switching
- ✅ Visual progress bars with Rich library
- ✅ Burn rate calculations
- ✅ Token depletion predictions
- ✅ Customizable reset times and timezones
- ✅ Comprehensive documentation
- ✅ Code quality tools (Ruff, pre-commit)
- ✅ GitHub Actions workflow

### 🚧 In Development
- 🔶 **ML-Powered Auto Mode**: DuckDB integration for pattern learning
- 🔶 **Testing Framework**: Pytest suite with cross-platform CI/CD
- 🔶 **Enhanced Analytics**: Historical data tracking and visualization

### 📋 Planned Features
- 📦 **Web Dashboard**: React-based real-time visualization with REST API
- 🐳 **Docker Image**: Containerization with optional web mode
- 📊 **Advanced Analytics**: Usage reports and trend forecasting
- 📱 **Mobile App**: iOS/Android remote monitoring (long-term)
- 🧩 **Plugin System**: Custom integrations and extensions (long-term)

## Contributing

### Quick Start for Contributors
```bash
# Fork and clone the repository
git clone https://github.com/YOUR-USERNAME/Claude-Code-Usage-Monitor.git
cd Claude-Code-Usage-Monitor

# Set up development environment
uv sync
uv tool install pre-commit --with pre-commit-uv
pre-commit install

# Make changes and test
uv run claude_monitor.py

# Code will be auto-formatted by pre-commit hooks
git add .
git commit -m "Add: Your feature description"
```

### Priority Contribution Areas
1. **Testing Framework**: Create pytest test suite and CI/CD pipeline
2. **ML Features**: Implement DuckDB integration and pattern recognition
3. **Documentation**: Improve examples, tutorials, and API docs
4. **Cross-Platform**: Test and fix issues on Windows, macOS, Linux
5. **Web Dashboard**: Design and implement React-based UI

See CONTRIBUTING.md for detailed guidelines.

## Troubleshooting

### Common Issues
- **Command not found**: Add `~/.local/bin` to PATH or use `python3 -m claude_monitor`
- **externally-managed-environment**: Use `uv tool install` or pipx instead of pip
- **No active session**: Start a Claude Code session first and send messages
- **ccusage not found**: Should auto-install via npx, or run `npm install -g ccusage`

See TROUBLESHOOTING.md for comprehensive solutions.

## Project Links

- **GitHub**: https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor
- **PyPI**: https://pypi.org/project/claude-monitor/
- **Issues**: https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor/issues
- **Documentation**: See README.md, DEVELOPMENT.md, CONTRIBUTING.md, TROUBLESHOOTING.md
- **Contact**: maciek@roboblog.eu

## Notes for Claude Code

### When Making Changes
1. **Read the code first**: Always review claude_monitor.py before making changes
2. **Follow existing patterns**: Use the established code style and structure
3. **Test locally**: Run the monitor to verify changes work correctly
4. **Use Ruff**: Code will be auto-formatted by pre-commit hooks
5. **Update docs**: If changing functionality, update relevant documentation files

### Key Architectural Decisions
- **Single-file design**: Keeps the project simple and easy to understand
- **Rich library**: Provides modern terminal UI without complex dependencies
- **npx ccusage**: Avoids requiring global npm installation
- **Auto-detection**: Reduces user configuration burden
- **Console script**: Enables global command access after pip/uv installation

### Development Philosophy
- **Simplicity**: Keep the codebase accessible to contributors
- **User-friendly**: Prioritize ease of installation and use
- **Documentation**: Maintain comprehensive, up-to-date docs
- **Quality**: Use automated tools to maintain code quality
- **Community**: Welcome and support all contributors

---

*Last updated: 2025-11-16 (v1.0.15)*
