# Extensions and Customization in Zed

Personalize Zed to match your workflow with extensions, themes, and settings.

## Accessing Settings

### Open Settings
- `Cmd + ,` - Open settings
- Command palette > "Open Settings"

### Settings File Location
Settings are stored in JSON format at:
```
~/.config/zed/settings.json
```

## Settings Structure

```json
{
  "theme": "One Dark",
  "ui_font_size": 16,
  "buffer_font_size": 14,
  "buffer_font_family": "JetBrains Mono",
  "format_on_save": "on",
  "tab_size": 2,
  "soft_wrap": "editor_width"
}
```

## Common Settings

### Appearance
```json
{
  "theme": "One Dark",
  "ui_font_size": 16,
  "buffer_font_size": 14,
  "buffer_font_family": "JetBrains Mono",
  "buffer_line_height": "comfortable"
}
```

### Editor Behavior
```json
{
  "tab_size": 2,
  "hard_tabs": false,
  "soft_wrap": "editor_width",
  "show_whitespaces": "selection",
  "cursor_blink": true,
  "vim_mode": false
}
```

### Formatting
```json
{
  "format_on_save": "on",
  "formatter": "language_server",
  "remove_trailing_whitespace_on_save": true,
  "ensure_final_newline_on_save": true
}
```

### File Handling
```json
{
  "autosave": {
    "after_delay": {
      "milliseconds": 1000
    }
  },
  "file_scan_exclusions": [
    "**/.git",
    "**/node_modules",
    "**/target"
  ]
}
```

## Extensions

### Finding Extensions
1. Command palette > "Extensions: Install Extension"
2. Browse available extensions
3. Click to install

### Popular Extensions

| Extension | Purpose |
|-----------|---------|
| `html` | HTML language support |
| `python` | Python language support |
| `rust-analyzer` | Rust IDE features |
| `eslint` | JavaScript linting |
| `prettier` | Code formatting |

### Managing Extensions
- View installed: "Extensions: Installed"
- Uninstall: Click uninstall in extension list
- Update: Extensions update automatically

## Themes

### Changing Theme
1. `Cmd + K, Cmd + T` - Open theme selector
2. Or: Command palette > "Theme Selector: Toggle"
3. Preview themes by arrowing through list
4. Press Enter to select

### Popular Themes
- One Dark
- Gruvbox
- Catppuccin
- Dracula
- Nord
- Solarized

### Theme in Settings
```json
{
  "theme": "Catppuccin Mocha"
}
```

## Keymap Customization

### Open Keymap
- Command palette > "Open Keymap"
- File location: `~/.config/zed/keymap.json`

### Keymap Structure
```json
[
  {
    "context": "Editor",
    "bindings": {
      "ctrl-s": "workspace::Save",
      "ctrl-shift-s": "workspace::SaveAll"
    }
  }
]
```

### Example Customizations

**Add custom save binding:**
```json
{
  "context": "Editor",
  "bindings": {
    "ctrl-shift-s": "workspace::SaveAll"
  }
}
```

**Vim-style navigation:**
```json
{
  "context": "Editor && !VimWaiting",
  "bindings": {
    "ctrl-h": "pane::ActivatePrevItem",
    "ctrl-l": "pane::ActivateNextItem"
  }
}
```

## Vim Mode

### Enabling Vim Mode
```json
{
  "vim_mode": true
}
```

### Vim Features Supported
- Normal, Insert, Visual modes
- Text objects (`ciw`, `di"`, etc.)
- Motions (`w`, `b`, `e`, `$`, `0`)
- Operators (`d`, `c`, `y`, `p`)
- Search with `/` and `?`

## Language-Specific Settings

Override settings per language:
```json
{
  "languages": {
    "Python": {
      "tab_size": 4,
      "formatter": "language_server"
    },
    "JavaScript": {
      "tab_size": 2,
      "formatter": {
        "external": {
          "command": "prettier",
          "arguments": ["--stdin-filepath", "{buffer_path}"]
        }
      }
    },
    "Markdown": {
      "soft_wrap": "editor_width"
    }
  }
}
```

## LSP Configuration

### Language Server Settings
```json
{
  "lsp": {
    "rust-analyzer": {
      "initialization_options": {
        "checkOnSave": {
          "command": "clippy"
        }
      }
    }
  }
}
```

## Project-Specific Settings

Create `.zed/settings.json` in your project root for project-specific overrides:

```json
{
  "tab_size": 4,
  "formatter": {
    "external": {
      "command": "black",
      "arguments": ["-"]
    }
  }
}
```

## Workspace Customization

### Panel Layout
```json
{
  "default_dock_anchor": "bottom",
  "terminal": {
    "dock": "bottom"
  }
}
```

### Sidebar Settings
```json
{
  "project_panel": {
    "dock": "left",
    "default_width": 240
  }
}
```

## Recommended Setup for Different Workflows

### Web Development
```json
{
  "tab_size": 2,
  "format_on_save": "on",
  "languages": {
    "JavaScript": { "formatter": "prettier" },
    "TypeScript": { "formatter": "prettier" },
    "CSS": { "formatter": "prettier" }
  }
}
```

### Python Development
```json
{
  "languages": {
    "Python": {
      "tab_size": 4,
      "formatter": {
        "external": {
          "command": "black",
          "arguments": ["-"]
        }
      }
    }
  }
}
```

### Writing/Documentation
```json
{
  "soft_wrap": "editor_width",
  "buffer_font_size": 16,
  "languages": {
    "Markdown": {
      "soft_wrap": "editor_width",
      "show_wrap_guides": false
    }
  }
}
```

## Tips

1. **Start simple**: Add customizations gradually
2. **Backup settings**: Keep your settings in version control
3. **Use project settings**: Override for specific projects
4. **Explore extensions**: New ones are added frequently
5. **Try vim mode**: Even basic vim knowledge speeds up editing
