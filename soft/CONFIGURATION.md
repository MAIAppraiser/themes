# Soft Muted themes — configuration notes

**Status:** Resolved (2026-07-16)  
**Scope:** Local Soft Muted themes under `~/.warp/themes/soft/` and Warp `settings.toml`

## Issue

Warp reported:

```text
Invalid value for 'theme'
```

Root cause: `~/.warp/settings.toml` had a display-name string for a custom theme:

```toml
[appearance.themes]
theme = "Soft Muted Dark"  # invalid for ThemeKind
```

`appearance.themes.theme` accepts only:

1. Built-in theme IDs (`dark`, `dracula`, `marble`, …), or
2. A custom theme object with `name` + path relative to `~/.warp/themes/`.

A bare display name is rejected, and Warp logs:

```text
Failed to parse value for Theme comparing local value "Soft Muted Dark"
Failed to reload setting Theme: Failed to parse loaded value for setting Theme
```

## Fix

Use the custom-theme object form (matches system dark selection):

```toml
[appearance.themes]
theme = { custom = { name = "Soft Muted Dark", path = "soft/soft_muted_dark.yaml" } }
system_theme = true
selected_system_themes = {
  dark = { custom = { name = "Soft Muted Dark", path = "soft/soft_muted_dark.yaml" } },
  light = { custom = { name = "Ayu Light", path = "standard/ayu_light.yaml" } },
}
```

Theme files:

| Role | File |
|------|------|
| Dark | `soft/soft_muted_dark.yaml` |
| Light pair | `soft/soft_muted_light.yaml` |

## Verification

- Settings hot-reload accepted the custom object.
- Cloud preference updated to:
  `{"custom":{"name":"Soft Muted Dark","path":"soft/soft_muted_dark.yaml"}}`
- No further `Failed to parse value for Theme` / reload warnings after `2026-07-16T10:58:32Z`.

## Do not

- Set `theme = "Soft Muted Dark"` (display name only).
- Point `path` outside `~/.warp/themes/` without using a path Warp can resolve relative to that themes root.

## Optional light-mode pair

If OS light theme should use Soft Muted Light instead of Ayu Light:

```toml
selected_system_themes = {
  dark = { custom = { name = "Soft Muted Dark", path = "soft/soft_muted_dark.yaml" } },
  light = { custom = { name = "Soft Muted Light", path = "soft/soft_muted_light.yaml" } },
}
```
