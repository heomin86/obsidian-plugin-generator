# Obsidian Plugin Generator

A Claude Code skill that generates fully functional Obsidian plugins from user requirements, including complete TypeScript project setup, plugin architecture with settings/commands/UI, and GitHub repository creation with release deployment.

## Features

- Complete TypeScript project scaffolding
- Plugin architecture with settings, commands, and UI components
- esbuild configuration for bundling
- GitHub repository creation and release deployment
- Template-based code generation
- Obsidian API reference documentation

## Installation

### As a Claude Code Skill

1. Clone this repository to your Claude Code skills directory:
   ```bash
   git clone https://github.com/heomin/obsidian-plugin-generator.git ~/.claude/skills/obsidian-plugin-generator
   ```

2. The skill will be automatically available in Claude Code.

## Usage

When using Claude Code, trigger this skill with phrases like:
- "create obsidian plugin"
- "build plugin for obsidian"
- "make obsidian extension"
- "deploy plugin to github"

## Workflow

```
1. Gather Requirements → 2. Create Structure → 3. Generate Files → 4. Build → 5. Deploy to GitHub
```

### Generated Project Structure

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
└── src/                   # Source code (optional)
    ├── types/             # TypeScript interfaces
    ├── services/          # Business logic
    ├── utils/             # Utility functions
    └── ui/                # Settings and modals
```

## Included Templates

- `manifest.json.template` - Plugin metadata
- `package.json.template` - NPM configuration
- `tsconfig.json.template` - TypeScript configuration
- `esbuild.config.mjs.template` - Build script
- `main.ts.template` - Plugin entry point with settings tab
- `styles.css.template` - Base plugin styles
- `README.md.template` - Plugin documentation
- `gitignore.template` - Git ignore rules
- `versions.json.template` - Version compatibility

## API Reference

The `references/obsidian-api.md` file contains comprehensive documentation for:

- Core Classes (Plugin, App, Vault, Workspace)
- File Operations (TFile, TFolder)
- Editor API
- UI Components (Notice, Modal, Setting)
- Commands and Events
- HTTP Requests with `requestUrl`
- Metadata Cache
- Common Icons

## License

MIT License
