# Multi-Cursor Editing in Zed

Master multi-cursor editing to dramatically speed up repetitive edits.

## Adding Multiple Cursors

### Method 1: Click to Add
Hold `Cmd` and click anywhere to add additional cursors.

### Method 2: Keyboard Selection
- `Cmd + Alt + Up` - Add cursor above
- `Cmd + Alt + Down` - Add cursor below

### Method 3: Select Occurrences
- `Cmd + D` - Select word under cursor, then add next occurrence
- `Cmd + Shift + L` - Select ALL occurrences at once

## Practical Examples

### Example 1: Renaming Variables

Before:
```javascript
const name = "John";
console.log(name);
const greeting = "Hello, " + name;
return name;
```

Steps:
1. Double-click `name` to select it
2. Press `Cmd + D` repeatedly to select each occurrence
3. Type the new variable name - all instances update simultaneously

### Example 2: Adding Quotes to Multiple Lines

Before:
```text
apple
banana
cherry
grape
```

Steps:
1. Place cursor at start of first line
2. Press `Cmd + Alt + Down` three times to add cursors
3. Type `"` to add opening quote
4. Press `End` to go to end of each line
5. Type `"` to add closing quote

Result:
```text
"apple"
"banana"
"cherry"
"grape"
```

### Example 3: Converting Object Keys

Before:
```javascript
{
  firstName: "John",
  lastName: "Doe",
  emailAddress: "john@example.com"
}
```

To wrap all keys in quotes:
1. Use `Cmd + Shift + F` to find `: "`
2. Select the first key manually
3. Use `Cmd + D` to add each key
4. Add quotes around them

### Example 4: Bulk Imports

Transform:
```javascript
Button
Input
Card
Modal
```

Into:
```javascript
import { Button } from './Button';
import { Input } from './Input';
import { Card } from './Card';
import { Modal } from './Modal';
```

Steps:
1. Select all component names with multi-cursor
2. Press `Home` to go to start
3. Type `import { `
4. Press `End` to go to end
5. Type ` } from './` then the component name, then `';`

## Column Selection (Box Selection)

Hold `Alt + Shift` and drag to create a rectangular selection. Perfect for:
- Editing aligned data
- Modifying table-like structures
- Adding prefixes/suffixes to aligned text

## Tips for Effective Multi-Cursor Use

1. **Start small**: Practice with 2-3 cursors before scaling up
2. **Use Escape**: Press `Esc` to return to single cursor
3. **Combine with find**: Use `Cmd + D` after `Cmd + F` for precise control
4. **Undo works**: `Cmd + Z` undoes changes across all cursors

## Common Use Cases

- Renaming variables across a file
- Adding/removing prefixes or suffixes
- Converting data formats (CSV to JSON, etc.)
- Updating multiple function signatures
- Batch editing configuration files
