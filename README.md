# WiliExplorer v7.0 — Runtime Scene Inspector & Universal Asset Viewer

An in-engine runtime explorer, multi-type asset previewer, and live telemetry console for **Roblox** experiences, engineered in modular **Luau** with automated `luaparse` + `fengari` syntax/AST verification and full desktop/mobile responsiveness.

> **Documentation:** English (below) · [User Guide (EN)](docs/README_EN.md) · [الدليل بالعربية (AR)](docs/README_AR.md) · [المعمارية الكاملة (Architecture AR)](docs/ARCHITECTURE_AR.md) · [Security Policy](SECURITY.md)

---

## Highlights & Capabilities

- **Universal Viewer v7 (`src/UI/FileViewer.lua`):** Renders dedicated, interactive previews across **120+ Roblox instance classes** rather than static metadata tables:
  - **3D Models & BaseParts:** Live auto-rotating 3D preview inside an isolated `ViewportFrame` with dynamic camera framing.
  - **Scripts:** Full Lua/Luau syntax highlighting (`src/Utils/Highlighter.lua`) with inline view/edit workflows.
  - **Audio, Images & Video:** Embedded sound transport controls (play/pause, loop, volume, playback speed) and high-res media inspection with instant asset-ID copy.
  - **GUI, Lighting, Effects & Animations:** Scaled miniature GUI canvas with zoom, live light/particle controls, and animation playback inspection.
  - **Live Property & Attribute Editor:** Type-aware inline editing for primitives, booleans, tags, and attributes (`src/Core/PropertyEditor.lua`).
- **Cancellable Incremental Scene Scanner (`src/Core/FileScanner.lua`):** Batched traversal with configurable memory/object caps, 13 category filters, and chunked full-path search that avoids frame drops on dense hierarchies.
- **Built-in Developer Telemetry Console (`DEV`):** Self-contained workspace reporting real-time FPS, memory footprint, network latency, session uptime, and experience diagnostics—strictly read-only for remote endpoints (never fires `RemoteEvent`s or installs invasive metatable hooks).
- **Responsive Desktop & Mobile UX + RTL Layout Engine:** Touch-safe `≥44px` hit targets, automatic `UIListLayout` top-bar clustering, power-saver throttling, and bidirectional `EN` / `AR` localization (`src/Utils/Language.lua`) with decoupled icon rendering (`src/Utils/Icons.lua`).

---

## System Architecture

```mermaid
flowchart TD
    L["src/Loader.lua<br/>Ordered Module Loader & Fault Isolation"] --> C["src/Config.lua<br/>Manifest & Runtime Flags"]
    L --> CORE["Core Engine (src/Core/)<br/>FileScanner · TreeBuilder · GameAnalyzer · PropertyEditor"]
    L --> UI["UI Layer (src/UI/)<br/>MainFrame · TreeView · FileViewer v7 · AnalyzerUI · DeepAnalysis"]
    L --> UTILS["Design & Localization (src/Theme/ & src/Utils/)<br/>DesignSystem · Animations · Highlighter · Icons · EN/AR RTL"]
```

### Key Modules

| Path | Responsibility |
| :--- | :--- |
| `src/Loader.lua` | Deterministic dependency loader with module caching and graceful optional-capability fallback |
| `src/Config.lua` | Version manifest, runtime limits, and ordered module registry |
| `src/Core/FileScanner.lua` | Classifies 120+ Roblox types, extracts rich metadata, and executes chunked non-blocking searches |
| `src/Core/TreeBuilder.lua` | Incremental hierarchy builder backing the filterable 13-category `TreeView` |
| `src/Core/PropertyEditor.lua` | Validated inline property, tag, and attribute mutation layer |
| `src/UI/FileViewer.lua` | Universal Viewer v7 (`ViewportFrame` 3D preview, code viewer, audio player, GUI/effect inspectors) |
| `src/UI/AnalyzerUI.lua` | Built-in `DEV` console (cancellable scan control, FPS/memory/latency telemetry, power-saver mode) |
| `src/Utils/Highlighter.lua` | Lexical Lua/Luau tokenizer and syntax colorizer |
| `src/Utils/DesignSystem.lua` | Responsive layout tokens adapting across mobile, tablet, and desktop viewports |

---

## Local Verification & Build Tooling

The repository ships with static verification scripts powered by **Node.js** (`luaparse` + `fengari` real Lua VM parser) and a Python SHA-256 manifest builder:

```bash
# Install dev dependencies (luaparse, fengari)
npm install

# Run static policy checks + strict Lua syntax/AST validation across all modules
npm run check

# Generate release manifest with SHA-256 integrity digests
npm run build
```

### Runtime Entry Point

In a Luau runtime environment supporting `HttpGet` and `loadstring`:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/ilyesguers/WiliExplorer/main/src/Loader.lua"))()
```

---

## Repository Structure

```text
.
├── src/
│   ├── Loader.lua            # Bootstrapper & fault-tolerant module loader
│   ├── Config.lua            # Configuration & module load order
│   ├── Core/                 # FileScanner, TreeBuilder, PropertyEditor, GameAnalyzer, ErrorHandler
│   ├── Security/             # Configurable endpoint auth & session helpers (see SECURITY.md)
│   ├── Theme/                # Color tokens, typography, animations, visual assets
│   ├── UI/                   # MainFrame, TreeView, FileViewer, ContextMenu, AnalyzerUI
│   └── Utils/                # DesignSystem, Lua Highlighter, 120+ class Icons, EN/AR Language
├── tools/                    # check-lua.js, check-lua-strict.js, build_manifest.py
├── docs/                     # README_EN.md, README_AR.md, ARCHITECTURE_AR.md
├── CHANGELOG.md
└── SECURITY.md
```
