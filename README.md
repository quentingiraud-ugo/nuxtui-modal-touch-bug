# Bug Repro: Modal closes unexpectedly on touch after external interaction

[![Nuxt UI](https://img.shields.io/badge/Nuxt%20UI-v4.2.1-00DC82?logo=nuxt&labelColor=020420)](https://ui.nuxt.com)

## Description

When using touch devices, the `UModal` component closes unexpectedly after interacting with an external overlay element (like a Toast).

## Steps to Reproduce

> ⚠️ **This bug only occurs on touch devices** (mobile, tablet, or touch-enabled browsers with touch simulation)

1. Open the modal by tapping the "Open Modal" button
2. Tap the "Show Toast" button inside the modal → A toast notification appears
3. Tap the toast to dismiss it (or wait for it to auto-close)
4. Tap the "Show Toast" button again
5. **Bug:** The modal closes unexpectedly

## Expected Behavior

The modal should remain open when tapping the "Show Toast" button multiple times.

## Actual Behavior

After dismissing a toast and tapping the button again, the modal closes as if the user tapped outside the modal overlay.

## Environment

| Package | Version |
|---------|---------|
| `nuxt` | `4.2.2` |
| `@nuxt/ui` | `4.2.1` |

## Setup

```bash
pnpm install
```

## Run the reproduction

```bash
pnpm dev
```

Then open `http://localhost:3000` on a touch device or use Chrome DevTools with touch simulation enabled.
