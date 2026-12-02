# Nitro Hub Themes

Community & official theme catalog for **Nitro Hub**. Themes here appear in **Nitro Hub -> Settings -> UI Themes -> Browse** and are stored locally for offline use once downloaded.

## Repository Layout

```text
nitro-hub-themes/
├── catalog.json
└── themes/
    ├── emerald-matrix/
    │   ├── theme.json
    │   └── theme.css        (optional)
    └── solar-flare/
        ├── theme.json
        └── theme.css        (optional)
```

---

## Submitting a Theme (Pull Request Guide)

1. **Fork this repository** and create a new branch (e.g. `add-my-theme`).
2. **Pick a unique theme ID** using only lowercase letters, numbers, `-`, or `_` (for example: `arctic-frost`).
   - Do not use `default` or `cyberpunk` (reserved for built-in themes).
3. **Create your theme folder** at `themes/<your-theme-id>/`:
   - Add `themes/<your-theme-id>/theme.json` with your theme metadata and tokens.
   - *(Optional)* Add `themes/<your-theme-id>/theme.css` for full CSS customization.
4. **Register your theme in `catalog.json`**:
   - Add your theme object to the `"themes"` array in `catalog.json` (keep `"downloads": 0`).
   - Ensure both `catalog.json` and `theme.json` are valid JSON and match each other.
5. **Open a Pull Request** targeting `main` with your theme name, a short description, and screenshots if possible.

### Contribution Rules

- **CSS only — no JavaScript:** Only `theme.json` and `theme.css` are supported.
- **Scope all CSS rules:** Every selector in `theme.css` must be scoped under `[data-theme="<your-theme-id>"]` so it does not affect other themes.
- **Offline-friendly:** Do not use external URLs, remote fonts, or tracking pixels inside `theme.css`.
- **Updating an existing theme:** Bump `"version"` (semver, e.g. `1.0.0` -> `1.0.1`) and update `"updatedAt"` in both `theme.json` and `catalog.json`.

---

## Full Theme Customization Structure

A Nitro Hub theme has two parts:
1. **`theme.json`** — defines metadata, palette presets, startup animation style, font, and corner radius.
2. **`theme.css`** *(optional)* — lets you style any part of the app using Nitro Hub's CSS variables and layout/component hooks.

### 1. `theme.json` Reference

| Field | Values / Example | Description |
| --- | --- | --- |
| `id` | `"emerald-matrix"` | Lowercase URL-safe ID (`a-z`, `0-9`, `-`, `_`) |
| `name` | `"Emerald Matrix"` | Display name shown in Nitro Hub |
| `tag` | `"Matrix HUD"` | Short badge shown on the preview card |
| `desc` | `"..."` | Short theme description |
| `author` | `"your-github-handle"` | Contributor name |
| `version` | `"1.0.0"` | Semver version for update detection |
| `createdAt` | `"2026-12-02T12:00:00Z"` | ISO-8601 date (used by **Newest**) |
| `updatedAt` | `"2026-12-02T12:00:00Z"` | ISO-8601 date (used by **Last Updated**) |
| `downloads` | `0` | Download counter (leave `0` for new PRs) |
| `accent` | `"#00ff88"` | Default accent hex color |
| `secondaryAccent` | `"#00cc66"` | Secondary accent / glitch / gradient color |
| `bg` | `"#030a06"` | App & splash background color |
| `surface` | `"rgba(4, 14, 9, 0.92)"` | Card surface color (used when `radius` is `"square"`) |
| `radius` | `"square"` \| `"rounded"` | Corner style for cards & buttons |
| `font` | `"mono"` \| `"sans"` | Typography style |
| `logoEffect` | `"glitch"` \| `"breathe"` | Startup & preview logo animation |
| `logoMode` | `"Quiet"` \| `"Balanced"` \| `"Performance"` \| `"Turbo"` | Optional fixed logo palette override (omit to match active system mode) |
| `subtitle` | `"// MATRIX_CONTROL"` | Text under `NITROHUB` on startup & preview |
| `palettes` | `[{ "name": "...", "hex": "#..." }]` | Quick accent color swatches |
| `allowCustomColor` | `true` \| `false` | Show/hide the custom color picker |

---

### 2. CSS Variables Available in `theme.css`

Nitro Hub exposes these CSS custom properties on `[data-theme="<id>"]`:

| Variable | Description |
| --- | --- |
| `var(--accent)` | Currently selected accent hex color (e.g. `#00ff88`) |
| `var(--accent-rgb)` | RGB tuple of the accent color (e.g. `0, 255, 136`) for `rgba(var(--accent-rgb), 0.2)` |

---

### 3. App Layout & Component Selectors (`theme.css`)

Always prefix every selector with `[data-theme="<your-theme-id>"]`:

#### Layout & Chrome
- `[data-theme="<id>"]` — Root app container (background, base text color, font family)
- `[data-theme="<id>"] .nitro-header` — Top navigation & window title bar
- `[data-theme="<id>"] .nitro-header nav button` — Top navigation tabs (`Home`, `Scenario`, `Games Profile`, `Lighting`, `Power & boot`, `Monitoring`, `Settings`)
- `[data-theme="<id>"] .nitro-window-controls button` — Minimize, Maximize, Close window buttons
- `[data-theme="<id>"] .nitro-main` — Main workspace area below the header
- `[data-theme="<id>"] .nitro-sidebar` — Right-hand quick control sidebar (`Mode`, `Fan Control`, `System`, `Monitoring`, status)
- `[data-theme="<id>"] .nitro-gauges` — Right-hand thermal gauges column on the Home screen

#### Cards & Surfaces
- `[data-theme="<id>"] .rounded-2xl` — Primary section cards and panels
- `[data-theme="<id>"] .rounded-xl` — Inner cards, modal panels, and list containers
- `[data-theme="<id>"] .rounded-lg` — Buttons, badges, and small controls

#### Interactive Controls
- `[data-theme="<id>"] button:not(:disabled):hover` — Button hover animations / glow
- `[data-theme="<id>"] input[type="range"].nitro-slider` — Fan & brightness slider track
- `[data-theme="<id>"] input[type="range"].nitro-slider::-webkit-slider-thumb` — Slider thumb
- `[data-theme="<id>"] .cyber-toggle-track` — Toggle switch track
- `[data-theme="<id>"] .cyber-toggle-thumb` — Toggle switch knob

#### Ambient Background & Scrollbar
- `[data-theme="<id>"] .bg-grid` — Subtle background grid overlay
- `[data-theme="<id>"] .orb-float-1`, `.orb-float-2`, `.orb-float-3` — Ambient background glow orbs
- `[data-theme="<id>"] ::-webkit-scrollbar-track` — Scrollbar track
- `[data-theme="<id>"] ::-webkit-scrollbar-thumb` — Scrollbar thumb
- `[data-theme="<id>"] ::-webkit-scrollbar-thumb:hover` — Scrollbar thumb hover

#### Startup Splash Screen & Animations
- `[data-theme="<id>"] .nitro-splash` — Fullscreen startup splash overlay
- `[data-theme="<id>"] .splash-reveal` — Startup logo + title container
- `[data-theme="<id>"] .splash-bar` — Startup loading progress bar
- `[data-theme="<id>"] .nitro-logo-breathe` — Breathing logo animation (`logoEffect: "breathe"`)
- `[data-theme="<id>"] .cyber-disintegrate-base`, `.cyber-glitch-slice-red`, `.cyber-glitch-slice-yellow`, `.cyber-shard` — Glitch logo layers & shards (`logoEffect: "glitch"`)

---

### 4. Starter `theme.css` Template

```css
/* Replace "my-theme" with your theme's exact id from theme.json */

[data-theme="my-theme"] {
  background-color: #05070d !important;
}

[data-theme="my-theme"] .nitro-header {
  background-color: rgba(6, 10, 18, 0.94) !important;
  border-bottom-color: rgba(var(--accent-rgb), 0.25) !important;
}

[data-theme="my-theme"] .nitro-sidebar,
[data-theme="my-theme"] .nitro-gauges {
  background-color: rgba(6, 10, 18, 0.88) !important;
  border-left-color: rgba(var(--accent-rgb), 0.22) !important;
}

[data-theme="my-theme"] .rounded-2xl {
  background-color: rgba(10, 14, 24, 0.9) !important;
  border-color: rgba(var(--accent-rgb), 0.22) !important;
}

[data-theme="my-theme"] button:not(:disabled):hover {
  box-shadow: 0 0 14px rgba(var(--accent-rgb), 0.25);
}

[data-theme="my-theme"] ::-webkit-scrollbar-thumb {
  background: rgba(var(--accent-rgb), 0.35);
}

[data-theme="my-theme"] ::-webkit-scrollbar-thumb:hover {
  background: var(--accent);
}
```
