# ui-design-plugin

AI-driven iterative UI design workflow for Claude Code and OpenClaw.

## What it does

1. 🎯 **Requirements** — Gathers what screen/feature you want to design
2. 🔍 **Research** — Searches the web for UI reference images (Dribbble, Behance, etc.)
3. 👀 **Review** — Shows references, you pick the direction
4. 🎨 **Mockup** — Generates HTML + Tailwind CSS prototype
5. 🖥️ **Preview** — Renders in browser for visual review
6. 🔄 **Iterate** — Feedback → refine → re-preview until you're happy
7. 📦 **Export** — Final HTML, design spec, or framework-specific code (Compose, Vue, React, SwiftUI)

## Install (Claude Code)

```bash
claude plugin add m1zyuk1/ui-design-plugin
```

## Install (OpenClaw)

Symlink or copy the `skills/ui-design` directory into your OpenClaw skills folder.

## Usage

### Claude Code

```
/ui-design イベント一覧ページ、モバイルファースト、ミニマルなデザイン
/ui-design dashboard for tracking entries, dark theme
```

### OpenClaw

Just ask naturally:
> UIデザインして — イベント詳細画面、Material Design風

## Structure

```
ui-design-plugin/
├── .claude-plugin/
│   └── plugin.json          # Claude Code plugin manifest
├── skills/
│   └── ui-design/
│       └── SKILL.md         # Skill definition (works in both platforms)
├── commands/
│   └── ui-design.md         # /ui-design slash command
└── assets/
    └── template.html        # Base HTML template with Tailwind CDN
```

## License

MIT
