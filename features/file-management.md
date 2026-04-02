# File Management

**Browse, edit, and organize files without leaving your browser.**

---

![File Browser](../images/file-browser-full.png)
_Screenshot: File management interface_

---

## What Is It?

Genie's file manager lets you browse your server's filesystem visually. No need to `ls` and `cd` around—just click to navigate. Plus, there's a built-in code editor for editing files directly.

## Opening Files

**Two ways:**

1. **Sidebar** - Click "Files" in the left sidebar
2. **Home screen** - Click the "Files" quick action button

The file browser opens in the main area.

---

## Interface Tour

![File Browser Layout](../images/file-browser-layout.png)
_Screenshot: File Browser Layout_

### Top Bar
- **Server selector** - Switch servers (if you have multiple)
- **Navigation buttons** - Back/Forward through folders
- **Action buttons:**
  - 📁 **Folder** - Create new folder
  - 📄 **File** - Create new file

### Search Bar
- Type to search for files
- Searches current directory and subdirectories

### File List
- **Name** - File/folder name (click to open)
- **Size** - File size  
- **Modified** - Last modified date
- **Actions** - Three-dot menu for each item

### Sorting
Click column headers to sort by name, size, or date.

---

## Basic Operations

### Creating Files

1. Click the "File" button in the top bar
2. Type a filename (include extension: `app.js`, `README.md`)
3. Press Enter
4. File is created and opens in the editor

### Creating Folders

1. Click the "Folder" button
2. Type a folder name
3. Press Enter
4. Folder appears in the list

### Uploading Files

**Method 1: Drag & Drop**
- Drag files from your computer
- Drop them into the file list
- Upload starts automatically

**Method 2: Upload Button**
- Click the upload icon (if visible)
- Select files from your computer
- Upload begins

**For large files:** You'll see a progress indicator.

### Downloading Files

1. Click the three-dot menu next to a file
2. Select "Download"
3. File downloads to your computer

**Or:** Right-click a file and select Download.

### Deleting Files/Folders

1. Click the three-dot menu
2. Select "Delete"
3. Confirm the deletion

**Warning:** Deleted files aren't sent to trash—they're gone for good.

---

## The Code Editor

Double-click any file to open it in the built-in editor.

![Code Editor](../images/code-editor.png)
_Screenshot: Code Editor_

### Features

**Syntax Highlighting**
Automatically detects file type:
- JavaScript/TypeScript
- Python
- HTML/CSS
- Markdown
- JSON, YAML, XML
- And many more

**Line Numbers**
Always visible on the left.

**Auto-Save**
Changes save automatically as you type. No save button needed!

**Find & Replace**
- `⌘F` (or `Ctrl+F`) - Find
- `⌘G` - Find next
- `⌘⇧F` - Find & replace

**Code Folding**
Click the arrows next to code blocks to collapse/expand them.

### Keyboard Shortcuts (in Editor)

**Navigation:**
- `⌘D` - Duplicate line
- `⌘/` - Toggle comment
- `Tab` - Indent
- `Shift+Tab` - Outdent

**Selection:**
- `⌘A` - Select all
- `⌘L` - Select line

**Editing:**
- `⌘Z` - Undo
- `⌘⇧Z` - Redo
- `⌘X` - Cut
- `⌘C` - Copy
- `⌘V` - Paste

### Closing the Editor
Click the X button or navigate away. Changes are already saved.

---

## Working with Folders

### Navigating
- Click a folder to enter it
- Click ".." at the top to go up one level
- Use the breadcrumb trail (if available)

### Moving Files
Currently requires terminal commands:
```bash
mv oldfile.txt newfolder/
```

### Renaming Files
1. Click the three-dot menu
2. Select "Rename"
3. Type the new name
4. Press Enter

**Or:** Use terminal:
```bash
mv oldname.txt newname.txt
```

---

## Advanced Features

### Viewing Hidden Files

Hidden files (starting with `.`) are shown by default. Look for:
- `.git` folder
- `.env` files
- `.gitignore`
- etc.

### File Permissions

To change permissions, use the terminal:
```bash
chmod 755 script.sh
chmod 644 config.yml
```

### Large Files

The editor works best with files under 1MB. For larger files:
- Use the terminal (`cat`, `less`, `tail`)
- Download and edit locally
- Stream data instead of loading all at once

---

## Common Tasks

### Editing a Config File

1. Navigate to the config file
2. Double-click to open
3. Make your changes
4. It auto-saves!
5. Restart the service (via terminal if needed)

### Creating a New Project

1. Create a new folder for your project
2. Click into it
3. Create files: `index.html`, `app.js`, `style.css`
4. Upload any assets (images, etc.)
5. Edit files directly in the browser

### Uploading a Codebase

1. Zip your project on your computer
2. Upload the .zip file
3. Use terminal to unzip:
   ```bash
   unzip project.zip
   ```

**Or:** Use git:
```bash
git clone https://github.com/user/project.git
```

### Quick File Peek

Want to see a file without opening the editor?
```bash
# In terminal
cat filename.txt
head -20 longfile.log
```

---

## Mobile Usage

The file browser adapts to mobile screens:
- Files show in a compact list
- Tap to open files/folders
- Long-press for action menu
- Editor works but keyboard recommended

**Tip:** Use landscape mode for editing files on mobile.

---

## File Browser + Terminal = Power

Combine them for maximum efficiency:

**Example workflow:**
1. Browse files to find what you need (visual)
2. Open terminal in the same directory
3. Run `npm install` or other commands
4. Edit files in the browser
5. Test with terminal commands

Both views show the same files in real-time. Create a file in one, it appears in the other instantly.

---

## Troubleshooting

### Can't Upload Files
- Check file size (very large files may time out)
- Try uploading in smaller batches
- Check your internet connection
- Use terminal for large uploads: `scp`, `rsync`, or `wget`

### File Changes Not Showing
- Refresh the file browser
- Check if you're in the right directory
- Make sure auto-save completed (look for save indicator)

### Can't Edit File
Some files are read-only. Check permissions:
```bash
ls -l filename
```

To make editable:
```bash
chmod 644 filename
```

### Deleted File by Accident
No undo unfortunately. Check if you have:
- Backups enabled (Settings → Backups)
- Git history (if it's in a git repo)
- Another copy somewhere

---

## Pro Tips

### Use Git for Version Control
Instead of manually backing up files, use git:
```bash
git init
git add .
git commit -m "Save point"
```

Now you can always go back if something breaks.

### Keyboard Shortcuts Save Time
Learn the editor shortcuts. They work the same as in VS Code and other modern editors.

### Terminal for Bulk Operations
Moving 100 files? Use the terminal:
```bash
mv *.txt text-files/
```

Faster than doing it one by one in the GUI.

### .gitignore Matters
If you're using git, create a `.gitignore` to avoid committing junk:
```
node_modules/
.env
*.log
```

---

## Next Steps

- [Terminal Guide](terminal.md) - Combine file browser with terminal
- [Code Editor Shortcuts](../reference/shortcuts.md) - Master the editor
- [Deploy a Project](../guides/deploy-project.md) - Use files for real work

---

**Need help?** [Troubleshooting file issues](../troubleshooting/file-upload.md)
