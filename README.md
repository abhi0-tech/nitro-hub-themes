# Nitro Hub Themes

Official theme catalog repository for **Nitro Hub** (`abhi0-tech/nitro-hub-themes`, branch `main`).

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

## How to Upload This to GitHub

1. Create a public GitHub repository named `nitro-hub-themes` under `abhi0-tech` with default branch `main`.
2. Upload all files inside this folder (`catalog.json`, `themes/`, `README.md`) to the root of that repository.
3. Open **Nitro Hub -> Settings -> UI Themes -> Browse** to fetch and download themes directly. Once downloaded, they are saved locally in `%AppData%\Nitro Hub\themes\` and work completely offline.

## Adding a New Theme

1. Create `themes/<your-theme-id>/theme.json` (and optional `theme.css` scoped under `[data-theme="<your-theme-id>"]`).
2. Add an entry for `<your-theme-id>` to `catalog.json`.
3. Update `version`, `updatedAt`, and `downloads` in `catalog.json` whenever you publish updates.

### `theme.json` Fields

| Field | Values / Example | Description |
| --- | --- | --- |
| `id` | `"emerald-matrix"` | Lowercase URL-safe ID (`a-z`, `0-9`, `-`, `_`) |
| `name` | `"Emerald Matrix"` | Display name |
| `tag` | `"Matrix HUD"` | Short badge shown on the preview card |
| `desc` | `"..."` | Short theme description |
| `author` | `"abhi0-tech"` | Author name |
| `version` | `"1.0.0"` | Semver version for update detection |
| `createdAt` | ISO-8601 date | Used by the **Newest** filter |
| `updatedAt` | ISO-8601 date | Used by the **Last Updated** filter |
| `downloads` | `0` | Used by the **Most Downloaded** filter |
| `accent` | `"#00ff88"` | Default accent hex color |
| `secondaryAccent` | `"#00cc66"` | Secondary accent / glitch / gradient color |
| `bg` | `"#030a06"` | App & splash background color |
| `surface` | `"rgba(4, 14, 9, 0.92)"` | Card surface color (used when `radius` is `"square"`) |
| `radius` | `"square"` \| `"rounded"` | Corner style for cards & buttons |
| `font` | `"mono"` \| `"sans"` | Typography style |
| `logoEffect` | `"glitch"` \| `"breathe"` | Startup & preview logo animation |
| `subtitle` | `"// MATRIX_CONTROL"` | Text under `NITROHUB` on startup & preview |
| `palettes` | `[{ "name": "...", "hex": "#..." }]` | Quick accent color swatches |
| `allowCustomColor` | `true` \| `false` | Show/hide the custom color picker |
