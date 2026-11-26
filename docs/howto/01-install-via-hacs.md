# Howto — Install via HACS

The recommended path. HACS handles resource registration, updates, and uninstall.

## Prerequisites

- HACS installed (https://hacs.xyz/docs/use/download/download).
- HA `2024.6` or newer.

## Steps

The card is in the HACS Default store. No custom repository needed.

1. Open the repository directly in HACS: [![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=f17mkx&repository=everyday-light-card&category=plugin)
   Or: HACS → search "Everyday" → "Everyday Light Card".
2. Click "Download" (bottom-right) and pick the latest tagged release.
3. Hard-refresh the browser (Ctrl/Cmd+Shift+R). HA caches custom-card JS aggressively.
4. Edit a dashboard → "+" → search "Everyday Slider" → done.

## Verify install

1. Console (DevTools → Console) should show:
   ```
   EVERYDAY-LIGHT-CARD v0.9.0
   ```
2. The card preview-tile in the card-picker shows "Everyday Slider".
3. Adding it to a dashboard with a real `light.*` entity renders without errors.

## Updates

When a new release is tagged, HACS shows an update notification. Click → Update → hard-refresh.

If you want to force-update before HACS notices: HACS → Everyday Light Card → ⋮ → Redownload.

## Uninstall

HACS → Everyday Light Card → ⋮ → Remove.

Then remove every `type: custom:everyday-light-card` block from your dashboard YAMLs — otherwise those cards show "Custom element not found" until you do.

## Manual install fallback

If HACS isn't an option, see [`INSTALLATION.md`](../INSTALLATION.md) for the manual path.
