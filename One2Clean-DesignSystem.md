# One2Clean / Puhastid — Design System

Extracted from the **One2Clean-3** and **One2Clean-5** product sheets (Puhastid OÜ, GRAF wastewater treatment systems). The brand reads clean, technical, and eco/water-focused: a fresh green palette, generous white space, rounded cards, and the friendly **Nunito** typeface.

## Files
| File | Use |
|------|-----|
| `One2Clean-DesignSystem.json` | W3C design-tokens format — import into Tokens Studio, Style Dictionary, Figma token plugins, or feed to Claude as design context. |
| `one2clean-theme.css` | Ready-to-use CSS variables + components, plus a Tailwind v4 `@theme` block. |
| `One2Clean-DesignSystem.md` | This human-readable spec. |
| `one2clean-showcase.html` | Visual preview of the system. |

## Color
| Token | Hex | Role |
|-------|-----|------|
| Primary | `#24a45b` | Logo, primary buttons, key icons |
| Primary Hover | `#1b7d45` | Hover/active green |
| Primary Deep | `#126536` | Headings, emphasis |
| Primary Forest | `#096a4d` | Secondary headings |
| Accent (GRAF red) | `#e30613` | Alerts/badges — sparing |
| Highlight | `#fff482` | "Free / TASUTA" callouts |
| Surface Subtle | `#f7f9f8` | Panel background |
| Green Soft | `#eaf6ee` | Tinted cards |
| Green Softer | `#ddf1e3` | Stat/highlight cards |
| Text | `#1c2b23` | Body |
| Text Muted | `#5e6d65` | Captions |

## Typography
**Nunito** throughout — Light 300, Regular 400, Medium 500, SemiBold 600, Bold 700.
- Display 32 / Bold (hero titles, often in primary green)
- H1 24 / Bold · H2 18 / Bold · H3 15 / SemiBold (all in deep green)
- Body 13–15 / Regular · Caption 11 / Medium · Stat value 20 / Bold

## Layout & shape
- 4px spacing scale (4 / 8 / 12 / 16 / 24 / 32 / 48).
- Rounded corners: cards `12px`, controls `8px`, buttons & badges fully pill (`999px`).
- Soft green-tinted shadows: `0 2px 10px rgba(18,101,54,.10)`.
- Content sits on white with tinted-green cards for stats and checklists; green ✓ ticks for feature lists.

## Voice of the visuals
Stat blocks (people served, daily volume, maintenance interval), green checkmark feature lists, a yellow "free service" highlight, and a red GRAF badge for partner/alert emphasis.
