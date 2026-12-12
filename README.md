<p align="center">
  <img src="assets/munin.png" alt="Munin raven" width="112">
</p>

<h1 align="center">MUNIN</h1>
<p align="center"><strong>Knowledge without boundaries.</strong></p>
<p align="center">A local-first Windows workspace for notes, ideas, and the connections between them.</p>
<p align="center"><a href="https://github.com/joshscoper/munin_public/releases">Download for Windows</a> · <a href="#a-workspace-that-fits-you">Explore the workspace</a> · <a href="https://github.com/joshscoper/munin_public/issues">Report an issue</a></p>

![Munin's visual editor, file explorer, and note outline](docs/media/workspace.png)

## Your notes, on your computer

Create a vault, open an existing folder, and start writing. Munin stores personal notes as ordinary Markdown files, with visual editing controls so you don't need to learn Markdown first. Personal vaults work offline and require no account.

- **Write visually.** Format headings, lists, checklists, quotes, and code with the toolbar. Switch between editing, Reading, and optional Source views.
- **Bring your notes along.** Open existing vaults with wikilinks, callouts, embeds, tables, math, Mermaid diagrams, and JSON Canvas files. Compatibility has documented limits; Obsidian plugins are not supported.
- **Keep files together.** Browse notes, images, PDFs, audio, video, and other documents. Supported attachments preview inside the workspace.
- **Find the next connection.** Use search, favorites, tags, outlines, backlinks, and linked-note navigation.

## A workspace that fits you

Resize the panels by dragging their dividers. Save layouts, choose a theme, add custom CSS, or open an editable note in another window. Graph and task views can also open in separate windows for use across displays.

![A short tour of panel resizing, Reading view, graphs, tasks, and canvas](docs/media/workspace-tour.gif)

*Captured from the actual Windows alpha using demo notes. The GIF is a sequence of app captures, with pauses shortened for the tour.*

| Connect your ideas | Turn notes into action |
| --- | --- |
| ![Knowledge graph showing linked notes](docs/media/graph.png) | ![Markdown-backed task board](docs/media/tasks.png) |
| Explore note links and heading mind maps. | Track tasks and due dates in your Markdown files. |

![Editable canvas with connected idea cards](docs/media/canvas.png)

Arrange text and file cards on an editable canvas. Code highlighting, math, and diagrams render using bundled components rather than runtime CDNs.

## Download and get started

1. Open [Releases](https://github.com/joshscoper/munin_public/releases) and download the Windows x64 installer or ZIP.
2. Run **Munin Workspace Setup … .exe**, or extract the **entire ZIP** and run **Munin Workspace.exe**.
3. Choose **Create vault** for a new workspace, or **Open local vault** for an existing folder.

The Windows package includes its runtime; Node, pnpm, and a database installation are not required. Each release includes SHA-256 checksums. Packages are currently **unsigned**, and Windows may show a publisher warning. Back up existing vaults before trying an alpha release.

| Shortcut | Action |
| --- | --- |
| Ctrl+P | Jump to a note |
| Ctrl+N | Create a note |
| Ctrl+Alt+N | Create a vault |
| Ctrl+F | Find in the current note |
| Ctrl+Shift+F | Search the vault |
| Ctrl+S | Save |
| Ctrl+Alt+0 | Reset application styling and zoom |

## Optional collaboration with Hugin

Hugin is the optional self-hosted collaboration server. Connected workspaces support shared Markdown editing and durable-save confirmation. Personal vaults remain independent. Shared offline disk caching and attachment transfer are not available in this alpha.

## Alpha status

Munin is under active development. This release includes vault creation, native File/Edit/View/Help menus, visual notes, themes and CSS, resizable panels, saved views, graphs, task boards, canvas, and editable detached windows.

Explorer drag-and-drop restructuring, drop-to-create references, tab colors, folder icons, configurable colored tag/category pills, and an in-app source browser are still in development. External sources currently open through a confirmation in the system browser. Physical second-monitor placement and clean-machine installation remain unverified.

This repository hosts public product information, demo media, issue reports, and Windows downloads. Development source and internal workspace documentation are maintained separately.
