# TUI Mode (Alpha)

> **Note:** The TUI (Text User Interface) mode is currently in **Alpha**. Features may change, and bugs might be present. Please report any issues on [GitHub](https://github.com/estran-studio/logviewer/issues).

LogViewer includes an interactive TUI for exploring logs without leaving your terminal. It allows you to browse, filter, and switch between contexts efficiently using keyboard shortcuts.

## Launching the TUI

To start the TUI, use the `tui` command:

```bash
logviewer tui
```

You can also pre-load a context:

```bash
logviewer tui -i my-context
```

## Key Bindings

| Key | Action |
| --- | --- |
| `Ctrl+t` | **New Tab**: Open a new context in a new tab |
| `Ctrl+w` / `q` | **Close Tab**: Close the current tab (or quit if only one tab is open) |
| `Tab` / `l` | **Next Tab**: Switch to the next tab |
| `Shift+Tab` / `h` | **Previous Tab**: Switch to the previous tab |
| `/` | **Search**: Focus the search bar to filter logs |
| `Enter` | **Select**: Select a log entry to view details in the sidebar |
| `d` | **Toggle Details**: Show/hide the details sidebar |
| `F` | **Toggle Sidebar Mode**: Switch sidebar between Entry Details, JSON, and Global Fields |
| `w` | **Toggle Wrap**: Toggle line wrapping for log messages |
| `r` / `Ctrl+r` | **Refresh**: Reload logs |
| `c` / `y` | **Copy**: Copy the selected log entry (JSON) to clipboard |
| `?` | **Help**: Show/hide the help menu |
| `Ctrl+c` | **Quit**: Exit the application immediately |

## Search Bar

The search bar at the bottom supports structured filtering using chips:

- **Filters**: Type `field=value`, `level=ERROR`, `status!=200`
- **Time Range**: `last:1h`, `from:now-1d`, `to:now`
- **Size**: `size:100`
- **Native Query**: `query:index=main ...` (passed directly to backend)
- **Options**: `index:main`, `namespace:prod` (backend-specific options)

Press `Tab` in the search bar for autocomplete suggestions based on your current context and available fields.

## Context Management

- **Multiple Tabs**: You can open multiple contexts simultaneously in different tabs.
- **Context Options**: When opening a new tab, the search bar is pre-filled with the context's configuration, which you can modify on the fly.
