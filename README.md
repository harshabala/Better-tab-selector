# Legible Tabs

Readable tab titles in Zen's sidebar, a quiet hover, and a raised selected tab.

## What changes

- Tab titles take Zen's own toolbar colour and push it toward white on dark Spaces and toward black on light ones. They keep the Space's tint at full strength.
- Switch between light and dark, or move to a Space with another gradient, and the tabs re-tint at once.
- Hovering a tab shows a faint wash in the same tint. It appears quickly and fades out slowly.
- The selected tab sits on a brighter pane: a thin highlight on its top edge on dark Spaces, a fine edge and a small shadow on light ones. The title keeps its weight, so nothing shifts.
- Other tabs in a multi-selection get a flat, quieter wash.
- When another app is in front, Zen can grey out its window. The sidebar and the Library (Routing, Media, Downloads, Boosts, Spaces, History) then switch to text and icons picked for that grey, so they stay readable.
- Essentials keep Zen's own look. Keyboard focus rings are kept.

## Preferences

Settings, Zen Mods, Legible Tabs.

- Text contrast: Balanced (default), or High for full-strength titles with a soft halo. Use High if your Space is a bright, saturated colour such as orange or mid blue.
- Keep Space colours when Zen isn't the active window: skips the grey-out entirely. Off by default.
- Dim unloaded tabs: sleeping tabs recede so loaded ones stand out. Off by default.

## Compatibility

For Zen's vertical tabs. Mods that also restyle `.tab-background` or `.tab-label` may conflict.

## License

MIT
