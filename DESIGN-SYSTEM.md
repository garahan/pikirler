# Pikirler Design Notes

Quick reference for the colors, type scale, motion tokens, and UI components used in Pikirler.

## Colors

Defined in `tailwind.config.js` and CSS variables in `globals.css`:

| Token | Value | Use |
| :--- | :--- | :--- |
| `midnight` | `#0A0C12` | App background |
| `surface` / `card` | `#11151D` / `#161C24` | Raised cards and panels |
| `glow` (cyan) | `#00E5FF` | Primary actions, likes, focus states |
| `accent` (violet) | `#A78BFA` | Brand gradient and highlights |
| `rose` | `#FF4D8D` | Errors and secondary accents |
| `amber` | `#FFB800` | Bookmarks and warnings |
| `ink` / `muted` | `#F1F5F9` / `#8896AB` | Primary and secondary text |
| `edge` | `rgba(120,180,255,0.10)` | Subtle 1px dividers |

Action colors: like = cyan, repost = emerald, share = violet, save = amber.

## Typography & Motion

- Font: **Inter** (400-800) with system fallback; 14px body text, 17-18px page titles, tight heading tracking (`-0.04em`).
- Tap feedback uses `.press` (`scale(0.9)`) with optimistic UI updates across likes, replies, reposts, and saves.
- Animations in `globals.css` respect `prefers-reduced-motion`.

## Core Components

`PostCard`, `Composer`, `Feed`, `PostList`, `SideNav`, `AppShell`, `PageHeader`, `TrendingTopics`, `UserRow`, `EditProfile`, `AvatarPicker`, `TypedLogo`, and custom 24px icons.
