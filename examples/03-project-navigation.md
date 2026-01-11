# Project Navigation in Zed

Efficiently navigate large codebases with Zed's powerful navigation features.

## Quick File Finder

### Opening Files Fast
Press `Cmd + P` to open the file finder.

Features:
- **Fuzzy matching**: Type `usrctl` to find `UserController.ts`
- **Path filtering**: Type `src/comp` to filter by path
- **Recent files**: Most recently opened files appear first

Tips:
- Use `/` to separate path segments: `api/user` finds files in api folder with "user"
- Use capital letters for camelCase: `UC` matches `UserController`

## Symbol Navigation

### Go to Symbol in File
Press `Cmd + Shift + O` to jump to any symbol in the current file.

Shows:
- Functions and methods
- Classes and interfaces
- Variables and constants
- Type definitions

### Go to Symbol in Project
Press `Cmd + T` to search symbols across the entire project.

Perfect for:
- Finding function definitions
- Locating class declarations
- Jumping to specific methods

## Code Navigation

### Go to Definition
- Press `F12` or `Cmd + Click` on any symbol
- Works for functions, variables, classes, imports

### Find All References
- Press `Shift + F12` to see everywhere a symbol is used
- Great for understanding impact before refactoring

### Go Back / Forward
- `Ctrl + -` - Go back to previous location
- `Ctrl + Shift + -` - Go forward

## File Explorer

### Sidebar Navigation
- `Cmd + B` - Toggle file explorer sidebar
- `Cmd + Shift + E` - Focus file explorer

### File Explorer Actions
- `Enter` - Open file
- `A` - New file (when explorer focused)
- `Shift + A` - New folder
- `R` - Rename
- `Delete` - Delete file

## Breadcrumbs

The breadcrumb bar at the top shows your current location:

```
src > components > Button > index.tsx > ButtonComponent > handleClick
```

- Click any segment to navigate
- See the full path from project root to current symbol

## Tabs and Splits

### Managing Tabs
- `Ctrl + Tab` - Cycle through open tabs
- `Cmd + W` - Close current tab
- `Cmd + Shift + T` - Reopen closed tab

### Split Editors
- `Cmd + \` - Split editor vertically
- `Cmd + K, Cmd + \` - Split editor horizontally
- `Cmd + 1/2/3` - Focus specific editor group

## Outline View

Access the outline panel to see document structure:
- All functions and methods
- Classes and their members
- Organized hierarchically

## Search Across Project

### Find in Files
Press `Cmd + Shift + F` for project-wide search.

Features:
- Regular expression support
- Include/exclude file patterns
- Replace across multiple files

### Search Filters
```
*.ts                 # Only TypeScript files
src/**/*.tsx         # React files in src
!node_modules        # Exclude node_modules
```

## Workspace Features

### Multiple Folders
Add multiple folders to a single workspace for monorepo setups.

### Recent Projects
`Cmd + Shift + O` (from welcome screen) shows recent projects.

## Navigation Workflow Example

Finding and understanding a function:

1. `Cmd + T` - Search for function name
2. `F12` - Jump to its definition
3. `Shift + F12` - See all usages
4. `Ctrl + -` - Go back to where you started

## Pro Tips

1. **Bookmark important locations**: Use `Cmd + Shift + B` to toggle bookmarks
2. **Use the command palette**: `Cmd + Shift + P` then type what you want
3. **Learn fuzzy matching**: Fewer keystrokes = faster navigation
4. **Split for comparison**: Open same file in two splits to compare sections
