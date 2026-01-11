# Terminal Usage in Zed

Zed includes a powerful integrated terminal for running commands without leaving the editor.

## Opening the Terminal

### Quick Toggle
- `Ctrl + `` ` - Toggle terminal panel (backtick)
- `Cmd + J` - Toggle bottom panel (includes terminal)

### New Terminal
- `Cmd + Shift + T` - Open new terminal tab
- Command palette: "Terminal: New"

## Terminal Panel Layout

### Panel Positions
The terminal appears in the bottom panel by default. You can:
- Resize by dragging the panel border
- Maximize with the expand button
- Move to different panel positions

### Multiple Terminals
- Open multiple terminal tabs
- Switch between them with clicks or keyboard
- Each terminal maintains its own session

## Basic Operations

### Running Commands
```bash
# Navigate directories
cd src/components

# Run development server
npm run dev

# Run tests
npm test

# Git operations
git status
git add .
git commit -m "message"
```

### Copy and Paste
- `Cmd + C` - Copy selected text
- `Cmd + V` - Paste
- Select text with mouse to copy automatically (if configured)

### Clear Terminal
- Type `clear` or `Cmd + K`
- Clears the terminal screen

## Working Directory

### Default Directory
Terminal opens in your project root by default.

### Opening in Specific Directory
Right-click a folder in explorer > "Open Terminal Here"

## Terminal Profiles

### Using Different Shells
Configure your preferred shell:
- bash
- zsh
- fish
- PowerShell (on Windows)

### Environment Variables
Terminal inherits your shell's environment variables.

## Useful Workflows

### Development Server + Coding

```
1. Open terminal: Ctrl + `
2. Start dev server: npm run dev
3. Open new terminal tab: Cmd + Shift + T
4. Use second tab for git/other commands
5. Keep coding while server runs
```

### Running Tests While Editing

```
1. Split terminal or use separate tab
2. Run tests in watch mode: npm test -- --watch
3. See test results update as you save files
```

### Quick Git Workflow

```bash
# In integrated terminal
git add -A
git commit -m "feat: add new feature"
git push origin main
```

## Terminal Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl + `` ` | Toggle terminal |
| `Cmd + Shift + T` | New terminal |
| `Cmd + W` | Close terminal tab |
| `Ctrl + C` | Cancel running command |
| `Ctrl + D` | Exit terminal session |
| `Ctrl + L` | Clear screen |
| `Ctrl + A` | Move to line start |
| `Ctrl + E` | Move to line end |
| `Up/Down` | Navigate command history |
| `Ctrl + R` | Reverse search history |

## Linking with Editor

### Opening Files from Terminal
```bash
# Open file in editor
zed filename.ts

# Open at specific line
zed filename.ts:42
```

### Clickable Paths
File paths in terminal output are often clickable:
- Error messages with file:line references
- `Cmd + Click` to open the file

## Split Terminal Views

Run multiple commands side by side:
1. Open terminal
2. Use split command to divide the terminal
3. Run different processes in each split

## Background Tasks

### Long-Running Processes
- Run development servers
- Watch mode for tests
- Build processes

Keep these running in terminal tabs while you code.

### Managing Processes
- `Ctrl + C` - Stop foreground process
- `Ctrl + Z` - Suspend process
- `bg` - Resume in background
- `fg` - Bring to foreground

## Tips and Best Practices

1. **Use terminal tabs**: Separate concerns (server, tests, git)
2. **Learn shell shortcuts**: `Ctrl + R` for history search is powerful
3. **Keep terminal visible**: Use split view for compile errors
4. **Customize your shell**: Add aliases for common commands
5. **Use the right tool**: Some tasks are faster in terminal, others in UI

## Common Commands Reference

```bash
# Package management
npm install           # Install dependencies
npm run build         # Build project
npm test             # Run tests

# Git
git status           # Check status
git diff             # See changes
git log --oneline    # View history

# Navigation
pwd                  # Print working directory
ls -la               # List files with details
cd ..                # Go up one directory

# File operations
touch file.txt       # Create file
mkdir folder         # Create directory
rm file.txt          # Delete file
```
