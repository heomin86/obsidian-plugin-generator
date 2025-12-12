---
name: obsidian-plugin-generator
description: "Generate complete Obsidian plugins with TypeScript, build configuration, and GitHub deployment. This skill should be used when users request to create, build, or deploy Obsidian plugins. Triggers: 'create obsidian plugin', 'build plugin for obsidian', 'make obsidian extension', 'deploy plugin to github'."
---

# Obsidian Plugin Generator

## Overview

This skill generates fully functional Obsidian plugins from user requirements, including complete TypeScript project setup, plugin architecture with settings/commands/UI, and GitHub repository creation with release deployment.

## Workflow

```
1. Gather Requirements → 2. Create Structure → 3. Generate Files → 4. Build → 5. Deploy to GitHub
```

### Step 1: Gather Requirements

Ask the user for essential information:

| Information | Description | Example |
|-------------|-------------|---------|
| Plugin name | kebab-case identifier | `my-awesome-plugin` |
| Description | Brief functionality description | "Generate audio from notes" |
| Core features | Main features list | Summarization, TTS, Settings |
| Settings needed | Configurable options | API keys, toggle options |
| Commands | Command palette actions | "Generate audio from note" |
| External APIs | Third-party services | ElevenLabs, OpenAI |

### Step 2: Create Project Structure

Generate in `{vault}/.obsidian/plugins/{plugin-name}/`:

```
{plugin-name}/
├── manifest.json          # Plugin metadata
├── main.ts                # Plugin entry point
├── styles.css             # Plugin styles
├── package.json           # NPM configuration
├── tsconfig.json          # TypeScript config
├── esbuild.config.mjs     # Build configuration
├── .gitignore             # Git ignore rules
├── versions.json          # Version compatibility
├── README.md              # Documentation
└── src/                   # Source code
    ├── types/             # TypeScript interfaces
    ├── services/          # Business logic
    ├── utils/             # Utility functions
    └── ui/                # Settings and modals
```

### Step 3: Generate Core Files

Use templates from `assets/templates/` directory:

1. **manifest.json** - Plugin metadata with proper id, name, version
2. **package.json** - Dependencies: obsidian, typescript, esbuild, tslib
3. **tsconfig.json** - TypeScript configuration for ES2018/ESNext
4. **esbuild.config.mjs** - Build script with Obsidian externals
5. **main.ts** - Plugin class with settings, commands, events
6. **styles.css** - Base styles for plugin UI

Set `isDesktopOnly: true` in manifest.json if plugin:
- Requires file system access beyond vault
- Uses Node.js APIs
- Integrates with external desktop services

### Step 4: Build and Test

Execute:
```bash
cd "{vault}/.obsidian/plugins/{plugin-name}"
npm install
npm run build
```

Verify:
- `main.js` generated successfully
- No TypeScript compilation errors
- Plugin loads in Obsidian

### Step 5: GitHub Deployment

```bash
# Initialize and commit
git init && git branch -m main
git add -A
git commit -m "Initial release: {Plugin Name} v1.0.0"

# Create repo and push
gh repo create {plugin-name} --public --description "{description}" --source=. --push

# Create release with assets
gh release create v1.0.0 main.js manifest.json styles.css \
  --title "v1.0.0 - Initial Release" \
  --notes "## Features\n{feature list}\n\n## Installation\n..."
```

## Obsidian API Quick Reference

### Core Classes

| Class | Purpose | Common Methods |
|-------|---------|----------------|
| `Plugin` | Base plugin class | `onload()`, `addCommand()`, `addSettingTab()` |
| `PluginSettingTab` | Settings UI | `display()`, `containerEl` |
| `Modal` | Popup dialogs | `open()`, `close()`, `contentEl` |
| `Notice` | Toast notifications | `new Notice(message, timeout)` |
| `Vault` | File operations | `read()`, `modify()`, `create()`, `delete()` |

### HTTP Requests

Use `requestUrl` instead of `fetch`:
```typescript
import { requestUrl, RequestUrlParam } from 'obsidian';

const response = await requestUrl({
  url: 'https://api.example.com',
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(data)
});
```

### File Operations
```typescript
const content = await this.app.vault.read(file);           // Read
await this.app.vault.modify(file, newContent);             // Write
await this.app.vault.create(path, content);                // Create text
await this.app.vault.createBinary(path, arrayBuffer);      // Create binary
await this.app.vault.delete(file);                         // Delete
```

### Commands
```typescript
// Simple command
this.addCommand({
  id: 'my-command',
  name: 'My Command',
  callback: () => { /* action */ }
});

// Editor command
this.addCommand({
  id: 'editor-command',
  name: 'Editor Command',
  editorCallback: (editor, view) => {
    const selection = editor.getSelection();
  }
});
```

### Events
```typescript
// File menu (right-click on file)
this.registerEvent(
  this.app.workspace.on('file-menu', (menu, file) => {
    menu.addItem((item) => {
      item.setTitle('My Action').setIcon('icon').onClick(() => {});
    });
  })
);

// Editor menu
this.registerEvent(
  this.app.workspace.on('editor-menu', (menu, editor, view) => {
    menu.addItem((item) => item.setTitle('Action').onClick(() => {}));
  })
);
```

### Settings Tab Pattern
```typescript
class MySettingTab extends PluginSettingTab {
  plugin: MyPlugin;

  constructor(app: App, plugin: MyPlugin) {
    super(app, plugin);
    this.plugin = plugin;
  }

  display(): void {
    const { containerEl } = this;
    containerEl.empty();

    new Setting(containerEl)
      .setName('Setting Name')
      .setDesc('Description')
      .addText(text => text
        .setValue(this.plugin.settings.value)
        .onChange(async (value) => {
          this.plugin.settings.value = value;
          await this.plugin.saveSettings();
        }));
  }
}
```

## Best Practices

1. **Code Organization**: Keep `main.ts` lean, delegate to service classes
2. **Error Handling**: Always catch errors and show user-friendly `Notice`
3. **Settings**: Provide `DEFAULT_SETTINGS`, use `Object.assign()` for loading
4. **UX**: Use meaningful command names, provide sensible defaults

## Output Checklist

- [ ] `manifest.json` has correct metadata
- [ ] `package.json` has all dependencies
- [ ] `npm run build` succeeds without errors
- [ ] Plugin loads in Obsidian
- [ ] Settings tab displays correctly
- [ ] Commands appear in command palette
- [ ] GitHub repository created
- [ ] Release includes `main.js`, `manifest.json`, `styles.css`
- [ ] README.md documents installation and usage

## Resources

This skill includes templates and references in the following directories:

### assets/templates/
Boilerplate files for new plugins: manifest.json, package.json, tsconfig.json, esbuild.config.mjs, main.ts templates.

### references/
Detailed Obsidian API documentation and common patterns reference.
