# Proppy Branding Assets

Official Proppy logo files. Always use these — never recreate or modify.

## Files

| File | Use case | Format |
|------|----------|--------|
| `proppy-icon.png` | App icon, favicon, header brand mark (square contexts) | 1254×1254 PNG (transparent) |
| `proppy-horizontal.png` | Splash screen, marketing, wide headers | 2061×763 PNG (transparent) |

## Brand colors

- **Orange gradient**: `#FF8A3D` → `#EF4256` (135° linear)
- **Brand RGB anchor**: `108, 15` / HEX `#EF4256`
- **Always pair logo with**: dark background (`#0a0a0c` to `#141416`) or pure white

## Usage rules

- ✅ Transparent PNG — place on any background
- ✅ Maintain aspect ratio at all times
- ❌ Do not change colors of the P+house mark
- ❌ Do not add boxes, frames, or backgrounds behind the icon
- ❌ Do not stretch, skew, or rotate

## In code

**React Native / Expo:**
```jsx
import LogoIcon from './assets/branding/proppy-icon.png';
import LogoHorizontal from './assets/branding/proppy-horizontal.png';

<Image source={LogoIcon} style={{ width: 44, height: 44 }} />
```

**Web / HTML:**
```html
<img src="/assets/branding/proppy-icon.png" alt="Proppy" width="44" height="44">
```

## Source of truth

These files were finalized 16 May 2026. Any changes must be approved by Glen (founder) and committed back to this folder in both repos: `themac-ops/proppy` and `themac-ops/proppy-public`.
