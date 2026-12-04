# Legible Tabs

Readable tab titles in Zen's sidebar, a quiet hover, and a raised selected tab.

## What changes

- Tab titles take Zen's own toolbar colour and push it toward white on dark Spaces and toward black on light ones. They keep the Space's tint at full strength.
- Switch between light and dark, or move to a Space with another gradient, and the tabs re-tint at once.
- Hovering a tab shows a faint wash in the same tint. It appears quickly and fades out slowly.
- The selected tab sits on a brighter pane: a thin highlight on its top edge on dark Spaces, a fine edge and a small shadow on light ones. The title keeps its weight, so nothing shifts.
- Other tabs in a multi-selection get a flat, quieter wash.
- Essentials keep Zen's own look. Keyboard focus rings are kept.

## Preferences

Settings, Zen Mods, Legible Tabs.

- Text contrast: Balanced (default), or High for full-strength titles with a soft halo. Use High if your Space is a bright, saturated colour such as orange or mid blue.
- Dim unloaded tabs: sleeping tabs recede so loaded ones stand out. Off by default.

## Compatibility

For Zen's vertical tabs. Mods that also restyle `.tab-background` or `.tab-label` may conflict.

## Install

From Zen: Settings, Zen Mods, Visit Store, search for Legible Tabs.

From this repo, before the store listing is live:

1. In `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. Open `about:support` and click Open Profile Folder. Create a `chrome` folder there if there isn't one.
3. Copy this repo's `chrome.css` into `chrome/legible-tabs/`.
4. Add `@import url("legible-tabs/chrome.css");` to `chrome/userChrome.css`, then restart Zen.

The preferences only appear when the mod is installed from the store.

## License

MIT
