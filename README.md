# Simplistic-Bounce

A compact, performance-conscious LiquidBounce theme inspired by the clean, dense ClickGUI presentation of Vape V4.

## Current direction

- Dark charcoal surfaces with a restrained emerald accent.
- Compact floating category panels with persistent position and resize state.
- Module rows with native LiquidBounce keybind capture and settings controls.
- Lazy loading of module settings when a category feature is expanded.
- Recursive LiquidBounce setting components remain intact.
- Optional rainbow accent mode, disabled by default.
- Minimal transitions, no blur, no glow and no decorative background animation.

This project is a visual theme for LiquidBounce. It does not include game injection, hooks or client-side gameplay code.

## Development

Requires Node.js 22 or another version supported by the upstream Vite/Svelte toolchain.

```bash
npm ci
npm run dev   # optional live preview
npm run check
npm run build
```

The production build is generated in `dist/`. GitHub Actions runs the Svelte/TypeScript check and production build on branch pushes. To use the theme, copy the build output into LiquidBounce's themes directory and select it with the client's theme command.

## Upstream baseline

The working branch is based on the upstream [CCBlueX/LiquidBounce-Theme](https://github.com/CCBlueX/LiquidBounce-Theme) source. The upstream project structure and LiquidBounce integration are retained; custom styling and targeted UI optimisations are layered on top.
