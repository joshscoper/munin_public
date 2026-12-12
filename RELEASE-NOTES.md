Munin Workspace Windows x64 alpha prerelease.

- Local vault creation from the welcome screen and File menu.
- Themed File, Edit, View and Help menus with native clipboard commands, find/replace, zoom and offline help.
- Editable detached note windows and independent graph/task windows. View → Multi-monitor provides display placement and always-on-top controls.
- Cross-window updates refresh clean notes and preserve conflicting edits. Vault access and recovery drafts remain scoped to each window.
- Visual Markdown editing, Obsidian-compatible callouts, embeds, math and Mermaid, offline code highlighting and attachment previews.
- Custom application/vault CSS, themes, resizable panels, saved layouts, favorites, tags, outlines, task boards, graphs and editable JSON Canvas.
- Optional self-hosted Hugin collaboration with durable saves and local recovery tools.

Download the **Setup .exe** for installation, or extract the entire **win.zip** and run **Munin Workspace.exe**. Node and pnpm are not required on the target computer. SHA256SUMS covers the attached Windows files.

The packages are unsigned. Clean-machine installation and physical second-monitor placement remain unverified. This is an alpha, with no full Obsidian/plugin parity claim. Back up vaults before evaluation.

Still pending: explorer drag-and-drop restructuring, drop-to-create smart references, tab colors, folder icons, configurable colored tag/category pills and an in-application source browser. External links currently use a native confirmation and the system browser. Existing move controls do not rewrite document links.

See README.md, BUILD-STATUS.md and docs/WORKSPACE.md for actual checks and limits. GitHub Actions verifies the committed source and extracted Windows ZIP before publishing these downloads.
