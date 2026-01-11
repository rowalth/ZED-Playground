# Git Integration in Zed

Zed provides seamless Git integration for version control workflows.

## Git Status Indicators

### File Explorer Indicators
Files in the sidebar show their Git status:
- **Green (A)** - Added/New file
- **Yellow (M)** - Modified
- **Red (D)** - Deleted
- **Gray** - Ignored

### Gutter Indicators
The editor gutter shows line-level changes:
- **Green bar** - Added lines
- **Blue bar** - Modified lines
- **Red triangle** - Deleted lines

## Viewing Changes

### Inline Diff
Click on the gutter indicator to see inline diff of changes.

### Git Diff Panel
- View all changes in a dedicated diff view
- Compare working directory vs staged vs committed

## Branch Management

### Current Branch
The status bar shows your current branch name.

### Switching Branches
Use the command palette (`Cmd + Shift + P`):
- Type "git checkout" to switch branches
- Type "git branch" to create new branch

## Common Git Operations

### Via Command Palette (`Cmd + Shift + P`)

| Command | Action |
|---------|--------|
| `git status` | View repository status |
| `git stage` | Stage current file |
| `git unstage` | Unstage current file |
| `git commit` | Commit staged changes |
| `git push` | Push to remote |
| `git pull` | Pull from remote |
| `git stash` | Stash changes |
| `git blame` | Show blame annotations |

## Git Blame

View who changed each line and when:
1. Open command palette: `Cmd + Shift + P`
2. Type "git blame"
3. See author and commit info for each line

## Staging Changes

### Stage Entire File
- Right-click file in explorer > "Stage"
- Or use command palette: "Git: Stage File"

### Stage Hunks
Stage specific chunks of changes:
1. View the diff
2. Select the hunk you want to stage
3. Use "Stage Hunk" command

## Committing

### Quick Commit
1. Stage your changes
2. `Cmd + Shift + P` > "Git: Commit"
3. Enter commit message
4. Press Enter to confirm

### Commit Message Best Practices
```
type(scope): brief description

- Detailed bullet points
- Explaining the changes

Closes #123
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

## Merge Conflicts

When conflicts occur, Zed highlights them:

```
<<<<<<< HEAD
your changes
=======
incoming changes
>>>>>>> branch-name
```

Resolution options:
- **Accept Current** - Keep your changes
- **Accept Incoming** - Keep their changes
- **Accept Both** - Keep both
- **Manual edit** - Combine as needed

## Git Log

View commit history:
1. Command palette > "Git: Log"
2. Browse commits
3. Click to see commit details and diff

## Practical Workflows

### Feature Development
```
1. Create branch: git checkout -b feature/my-feature
2. Make changes and save
3. Stage files: Git: Stage All
4. Commit: Git: Commit
5. Push: Git: Push
6. Create PR on GitHub
```

### Quick Fix Workflow
```
1. Make the fix
2. Cmd + Shift + P > "Git: Stage File"
3. Cmd + Shift + P > "Git: Commit"
4. Type: "fix: description"
5. Cmd + Shift + P > "Git: Push"
```

### Reviewing Changes Before Commit
```
1. Cmd + Shift + P > "Git: Diff"
2. Review all changes
3. Stage what you want
4. Commit with clear message
```

## Integration with GitHub

### Opening on GitHub
- Command palette > "Open on GitHub"
- Opens current file/line in browser

### Creating Pull Requests
After pushing, use the GitHub link to create PR.

## Tips

1. **Commit often**: Small, focused commits are easier to review
2. **Write good messages**: Future you will thank present you
3. **Use branches**: Never commit directly to main
4. **Review before commit**: Always check the diff
5. **Stage selectively**: Don't commit unrelated changes together
