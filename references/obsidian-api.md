# Obsidian Plugin API Reference

## Core Classes

### Plugin

Base class for all Obsidian plugins.

```typescript
export default class MyPlugin extends Plugin {
  async onload(): Promise<void> {
    // Called when plugin is loaded
  }

  async onunload(): Promise<void> {
    // Called when plugin is unloaded
  }
}
```

#### Plugin Methods

| Method | Description |
|--------|-------------|
| `loadData()` | Load saved plugin data |
| `saveData(data)` | Save plugin data |
| `addCommand(command)` | Register a command |
| `addSettingTab(tab)` | Add settings tab |
| `registerEvent(event)` | Register an event handler |
| `registerInterval(interval)` | Register an interval |
| `registerDomEvent(el, type, callback)` | Register DOM event |

### App

The main Obsidian application object.

```typescript
this.app.vault      // Vault operations
this.app.workspace  // Workspace/UI management
this.app.metadataCache  // File metadata cache
this.app.fileManager    // File management utilities
```

### Vault

File system operations within the vault.

```typescript
// Read file content
const content = await this.app.vault.read(file: TFile): Promise<string>;

// Read binary file
const buffer = await this.app.vault.readBinary(file: TFile): Promise<ArrayBuffer>;

// Modify file content
await this.app.vault.modify(file: TFile, data: string): Promise<void>;

// Create new file
await this.app.vault.create(path: string, data: string): Promise<TFile>;

// Create binary file
await this.app.vault.createBinary(path: string, data: ArrayBuffer): Promise<TFile>;

// Create folder
await this.app.vault.createFolder(path: string): Promise<void>;

// Delete file
await this.app.vault.delete(file: TAbstractFile): Promise<void>;

// Rename/move file
await this.app.vault.rename(file: TAbstractFile, newPath: string): Promise<void>;

// Get file by path
const file = this.app.vault.getAbstractFileByPath(path: string): TAbstractFile | null;

// Get all markdown files
const files = this.app.vault.getMarkdownFiles(): TFile[];
```

### Workspace

UI and layout management.

```typescript
// Get active file
const file = this.app.workspace.getActiveFile(): TFile | null;

// Get active editor
const view = this.app.workspace.getActiveViewOfType(MarkdownView);
const editor = view?.editor;

// Open file in new leaf
await this.app.workspace.openLinkText(path, sourcePath, newLeaf);

// Register event handlers
this.registerEvent(
  this.app.workspace.on('file-menu', (menu, file) => { })
);
this.registerEvent(
  this.app.workspace.on('editor-menu', (menu, editor, view) => { })
);
this.registerEvent(
  this.app.workspace.on('active-leaf-change', (leaf) => { })
);
this.registerEvent(
  this.app.workspace.on('file-open', (file) => { })
);
```

### TFile / TFolder

File and folder abstractions.

```typescript
interface TFile extends TAbstractFile {
  basename: string;    // filename without extension
  extension: string;   // file extension
  stat: FileStats;     // file statistics
}

interface TFolder extends TAbstractFile {
  children: TAbstractFile[];  // child files/folders
}

interface TAbstractFile {
  name: string;        // full filename
  path: string;        // path from vault root
  parent: TFolder;     // parent folder
  vault: Vault;        // vault reference
}
```

### Editor

Text editing operations.

```typescript
// Get/set content
editor.getValue(): string;
editor.setValue(content: string): void;

// Selection
editor.getSelection(): string;
editor.replaceSelection(replacement: string): void;
editor.setSelection(anchor: EditorPosition, head?: EditorPosition): void;

// Cursor
editor.getCursor(string?: 'from' | 'to' | 'head' | 'anchor'): EditorPosition;
editor.setCursor(pos: EditorPosition): void;

// Lines
editor.getLine(n: number): string;
editor.setLine(n: number, text: string): void;
editor.lineCount(): number;
editor.lastLine(): number;

// Range operations
editor.getRange(from: EditorPosition, to: EditorPosition): string;
editor.replaceRange(replacement: string, from: EditorPosition, to?: EditorPosition): void;
```

## UI Components

### Notice

Toast notifications.

```typescript
// Simple notice (auto-dismiss after 5s)
new Notice('Hello World');

// Custom timeout (milliseconds)
new Notice('Long notice', 10000);

// Notice with fragment
const fragment = createFragment();
fragment.createEl('strong', { text: 'Bold text' });
new Notice(fragment);
```

### Modal

Popup dialog windows.

```typescript
import { Modal, App } from 'obsidian';

class MyModal extends Modal {
  constructor(app: App) {
    super(app);
  }

  onOpen() {
    const { contentEl } = this;
    contentEl.createEl('h2', { text: 'Modal Title' });
    contentEl.createEl('p', { text: 'Modal content' });

    // Add buttons
    const buttonDiv = contentEl.createDiv({ cls: 'modal-button-container' });
    buttonDiv.createEl('button', { text: 'Cancel' }).onclick = () => this.close();
    buttonDiv.createEl('button', { text: 'Confirm', cls: 'mod-cta' }).onclick = () => {
      // Handle confirm
      this.close();
    };
  }

  onClose() {
    const { contentEl } = this;
    contentEl.empty();
  }
}

// Usage
new MyModal(this.app).open();
```

### Setting

Settings UI component.

```typescript
import { Setting, PluginSettingTab, App } from 'obsidian';

class MySettingTab extends PluginSettingTab {
  plugin: MyPlugin;

  constructor(app: App, plugin: MyPlugin) {
    super(app, plugin);
    this.plugin = plugin;
  }

  display(): void {
    const { containerEl } = this;
    containerEl.empty();

    // Text input
    new Setting(containerEl)
      .setName('Text Setting')
      .setDesc('Enter some text')
      .addText(text => text
        .setPlaceholder('placeholder')
        .setValue(this.plugin.settings.textValue)
        .onChange(async (value) => {
          this.plugin.settings.textValue = value;
          await this.plugin.saveSettings();
        }));

    // Toggle
    new Setting(containerEl)
      .setName('Toggle Setting')
      .setDesc('Enable or disable')
      .addToggle(toggle => toggle
        .setValue(this.plugin.settings.boolValue)
        .onChange(async (value) => {
          this.plugin.settings.boolValue = value;
          await this.plugin.saveSettings();
        }));

    // Dropdown
    new Setting(containerEl)
      .setName('Dropdown Setting')
      .setDesc('Select an option')
      .addDropdown(dropdown => {
        dropdown.addOption('opt1', 'Option 1');
        dropdown.addOption('opt2', 'Option 2');
        dropdown.setValue(this.plugin.settings.dropdownValue);
        dropdown.onChange(async (value) => {
          this.plugin.settings.dropdownValue = value;
          await this.plugin.saveSettings();
        });
      });

    // Text area
    new Setting(containerEl)
      .setName('Text Area')
      .setDesc('Enter multiple lines')
      .addTextArea(textArea => textArea
        .setValue(this.plugin.settings.textAreaValue)
        .onChange(async (value) => {
          this.plugin.settings.textAreaValue = value;
          await this.plugin.saveSettings();
        }));

    // Button
    new Setting(containerEl)
      .setName('Button')
      .setDesc('Click to do something')
      .addButton(button => button
        .setButtonText('Click Me')
        .setCta()
        .onClick(async () => {
          // Handle click
        }));

    // Extra button (icon)
    new Setting(containerEl)
      .setName('With Icon')
      .addExtraButton(button => button
        .setIcon('external-link')
        .setTooltip('Open link')
        .onClick(() => {
          window.open('https://example.com');
        }));
  }
}
```

## Commands

### Command Types

```typescript
// Simple command
this.addCommand({
  id: 'simple-command',
  name: 'Simple Command',
  callback: () => {
    // Execute action
  }
});

// Editor command (only available when editor is active)
this.addCommand({
  id: 'editor-command',
  name: 'Editor Command',
  editorCallback: (editor: Editor, view: MarkdownView) => {
    const selection = editor.getSelection();
    editor.replaceSelection(selection.toUpperCase());
  }
});

// Check command (conditionally available)
this.addCommand({
  id: 'conditional-command',
  name: 'Conditional Command',
  checkCallback: (checking: boolean) => {
    const activeFile = this.app.workspace.getActiveFile();
    if (activeFile) {
      if (!checking) {
        // Execute action
      }
      return true;  // Command is available
    }
    return false;  // Command is not available
  }
});

// With hotkey
this.addCommand({
  id: 'hotkey-command',
  name: 'Command with Hotkey',
  hotkeys: [{ modifiers: ['Mod', 'Shift'], key: 'h' }],
  callback: () => { }
});
```

## Events

### Workspace Events

```typescript
// File menu (right-click on file in file explorer)
this.registerEvent(
  this.app.workspace.on('file-menu', (menu: Menu, file: TAbstractFile) => {
    if (file instanceof TFile) {
      menu.addItem((item) => {
        item.setTitle('My Action')
            .setIcon('my-icon')
            .onClick(() => { /* action */ });
      });
    }
  })
);

// Editor menu (right-click in editor)
this.registerEvent(
  this.app.workspace.on('editor-menu', (menu: Menu, editor: Editor, view: MarkdownView) => {
    menu.addItem((item) => {
      item.setTitle('Editor Action')
          .onClick(() => {
            const selection = editor.getSelection();
          });
    });
  })
);

// Active leaf change
this.registerEvent(
  this.app.workspace.on('active-leaf-change', (leaf: WorkspaceLeaf | null) => {
    if (leaf) {
      // Handle leaf change
    }
  })
);

// File open
this.registerEvent(
  this.app.workspace.on('file-open', (file: TFile | null) => {
    if (file) {
      // Handle file open
    }
  })
);
```

### Vault Events

```typescript
// File created
this.registerEvent(
  this.app.vault.on('create', (file: TAbstractFile) => { })
);

// File modified
this.registerEvent(
  this.app.vault.on('modify', (file: TAbstractFile) => { })
);

// File deleted
this.registerEvent(
  this.app.vault.on('delete', (file: TAbstractFile) => { })
);

// File renamed
this.registerEvent(
  this.app.vault.on('rename', (file: TAbstractFile, oldPath: string) => { })
);
```

## HTTP Requests

Always use Obsidian's `requestUrl` instead of `fetch` for better CORS handling:

```typescript
import { requestUrl, RequestUrlParam, RequestUrlResponse } from 'obsidian';

// GET request
const response = await requestUrl({
  url: 'https://api.example.com/data'
});
const data = response.json;

// POST request with JSON body
const response = await requestUrl({
  url: 'https://api.example.com/data',
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer token'
  },
  body: JSON.stringify({ key: 'value' })
});

// Handle binary response (e.g., file download)
const response = await requestUrl({
  url: 'https://example.com/file.pdf'
});
const buffer = response.arrayBuffer;
await this.app.vault.createBinary('downloads/file.pdf', buffer);

// Error handling
try {
  const response = await requestUrl(params);
  if (response.status !== 200) {
    throw new Error(`HTTP ${response.status}: ${response.text}`);
  }
} catch (error) {
  new Notice(`Request failed: ${error.message}`);
}
```

## Metadata Cache

Access file metadata without reading file content:

```typescript
// Get cached metadata for a file
const cache = this.app.metadataCache.getFileCache(file);

if (cache) {
  // Frontmatter (YAML)
  const frontmatter = cache.frontmatter;
  const title = frontmatter?.title;

  // Links
  const links = cache.links;  // [[wikilinks]]
  const embeds = cache.embeds;  // ![[embeds]]

  // Headings
  const headings = cache.headings;
  headings?.forEach(h => {
    console.log(h.heading, h.level);  // heading text, level (1-6)
  });

  // Tags
  const tags = cache.tags;
  tags?.forEach(t => {
    console.log(t.tag);  // #tag
  });
}

// Listen for metadata changes
this.registerEvent(
  this.app.metadataCache.on('changed', (file: TFile) => {
    // Metadata for file was updated
  })
);

// Resolve link path
const resolvedPath = this.app.metadataCache.getFirstLinkpathDest(
  linkPath,
  sourceFilePath
);
```

## Common Icons

Available icons for use with `setIcon()`:

| Icon Name | Description |
|-----------|-------------|
| `file-text` | Document |
| `folder` | Folder |
| `search` | Magnifying glass |
| `settings` | Gear |
| `trash` | Trash can |
| `pencil` | Edit |
| `check` | Checkmark |
| `x` | Close/X |
| `plus` | Plus sign |
| `minus` | Minus sign |
| `external-link` | External link arrow |
| `copy` | Copy |
| `link` | Link chain |
| `image` | Image |
| `calendar` | Calendar |
| `clock` | Clock |
| `star` | Star |
| `heart` | Heart |
| `volume-2` | Speaker/Audio |
| `download` | Download arrow |
| `upload` | Upload arrow |
| `refresh-cw` | Refresh |

Full list: https://lucide.dev/icons/
