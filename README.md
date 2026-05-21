# VSGRAVITY

VS Code settings that give it the look and feel of Google's Antigravity IDE — minimal chrome, modern mono font, smooth cursor, compact UI.

Made because Antigravity overhauled its pricing and pushed users toward expensive LLM tiers. Antigravity was a VS Code fork anyway, so most of the look ports straight back to vanilla VS Code with a settings tweak.

## What you get

- Dark Modern theme with Material file icons
- JetBrains Mono (with ligatures) for editor and terminal
- Custom title bar with command center
- Hidden minimap, sticky scroll, smooth cursor animation
- Compact menu bar, top-aligned activity bar
- Shrunk tabs, short labels, indented file tree

## How to apply

1. **Install two things first** (otherwise the theme/icons silently fall back to defaults):
   - **Material Icon Theme** extension — search `PKief.material-icon-theme` in the VS Code Extensions panel and install
   - **JetBrains Mono font** — download from [jetbrains.com/lp/mono](https://www.jetbrains.com/lp/mono/) and install the `.ttf` files on your system (double-click each → Install)

2. **Open your VS Code user settings:**
   - Press `Ctrl + Shift + P` (Windows/Linux) or `Cmd + Shift + P` (macOS)
   - Type `Preferences: Open User Settings (JSON)` and press Enter

3. **Merge the contents of [`settings.json`](./settings.json) into your file.**
   - If your `settings.json` is empty (just `{}`), replace it entirely.
   - If you already have settings, copy each key from VSGRAVITY's `settings.json` into yours — don't duplicate keys; later definitions silently override earlier ones.

4. **Save the file**, then reload the window:
   - `Ctrl + Shift + P` → `Developer: Reload Window`

That's it.

## Want a different theme?

Swap the value of `workbench.colorTheme` for any of these:

| Theme | Install |
|---|---|
| `Default Dark Modern` | built in |
| `Default Dark+` | built in |
| `GitHub Dark Default` | built in |
| `One Dark Pro` | install extension `zhuangtongfa.material-theme` |
| `Tokyo Night` | install extension `enkia.tokyo-night` |

## Want it even more minimal (closer to the Antigravity AI panel look)?

Add these on top:

```json
{
  "workbench.activityBar.location": "hidden",
  "workbench.editor.showTabs": "single",
  "workbench.layoutControl.enabled": false,
  "editor.glyphMargin": false
}
```

For **rounded corners** and **custom UI fonts** (sidebar, menus), VS Code can't do that natively. You'll need an extension that patches the VS Code install files — `drcika.apc-extension` (Apc Customize UI++) is the usual pick. Note that it modifies your VS Code installation; toggling the extension off reverses it.

## License

Do whatever you want with these settings.
