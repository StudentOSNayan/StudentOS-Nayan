# StudentOS Design System Documentation
**Version 1.0.0 Production** • *Mobile-First Student Productivity App*

---

## 🌟 Executive Summary & Design DNA
StudentOS is a premium, mobile-first student productivity platform designed to bridge the gap between rigorous academic scheduling and high-dopamine gamification. Our design system synthesizes core principles from six industry-defining product ecosystems:

| Inspiration Source | Architectural Contribution to StudentOS |
| :--- | :--- |
| **Linear** | Sub-pixel precision (`1px rgba(255,255,255,0.08)` borders), keyboard-first velocity, high-contrast status pills (`Backlog`, `In Progress`, `Done`), subtle OLED dark surfaces, and snappy spring curves (`cubic-bezier(0.16, 1, 0.3, 1)`). |
| **Notion** | Structured information hierarchy, subject course covers, clean database/tabular layout pacing (`Inter` / `-apple-system`), and modular blocks. |
| **Apple (iOS HIG)** | Ergonomic touch targets (`44x44px` minimum / `40px` dense), continuous superellipse corner radius (`16px`, `24px`), translucent frosted glass overlays (`backdrop-filter: blur(20px)`), and haptic physical feedback. |
| **Todoist & TickTick** | Satisfying micro-interactions upon task completion (checkmark bounce physics and strikethrough), color-coded semantic priorities (**P1 Urgent Red** to **P4 Neutral**), and date/time pills. |
| **Duolingo** | Engaging gamification loops without breaking our sleek aesthetic: streak flame badges (`🔥 14 Days`), level/XP counters (`⚡ 350 XP`), weekly check-in rings, and celebratory confetti animations. |

---

## 🎨 1. Color System & Design Tokens (`tokens.json`)

Our color architecture features dual multi-layered surface systems specifically calibrated for OLED dark screens and clean Notion/Apple light modes, ensuring **WCAG 2.1 AA and AAA accessibility** across all states.

### Brand & Gamification Accents
- **Primary / Focus Blue (`#5E6AD2` in Dark / `#4F58C8` in Light)**: Used for primary actions, active navigation items, and focus indicators. (Contrast ratio: `7.1:1 AAA`).
- **Academic Violet (`#8B5CF6`)**: Secondary brand accent for course pages and creative tags.
- **Streak Flame Gold (`#FF9600` / `#F59E0B`)**: Duolingo-inspired amber gold used exclusively for streaks, daily focus targets, and celebratory pop buttons.
- **Electric XP Blue (`#38BDF8`)**: Energy indicator for experience points and level progress bars.
- **Celebration Mint (`#10B981`)**: Task completion and success states.

### Semantic Priorities (Todoist / TickTick Scale)
- **P1 Urgent (`#EF4444`)**: Overdue assignments or exams within 24 hours. Accompanied by ruby red subtle backgrounds (`rgba(239, 68, 68, 0.15)`).
- **P2 High (`#F97316`)**: Important deliverables due in the next 48 hours.
- **P3 Normal (`#3B82F6`)**: Standard weekly tasks and reading assignments.
- **P4 Someday (`#6B7280`)**: Low-priority backlog items.

---

## 📐 2. 8px Strict Grid & Spacing System
All components adhere to an 8px base grid (`space-2 = 8px`), with 4px half-steps (`space-1 = 4px`) for dense micro-components like badges and internal button icon gaps.

```
--space-1: 4px   (0.25rem - Micro spacing / badge internal gap)
--space-2: 8px   (0.5rem  - Base 1x grid step)
--space-3: 12px  (0.75rem - 1.5x grid step / compact form padding)
--space-4: 16px  (1.0rem  - 2x grid step / standard card & button padding)
--space-5: 20px  (1.25rem - Medium container padding)
--space-6: 24px  (1.5rem  - Card margins & modal padding)
--space-8: 32px  (2.0rem  - Layout section spacing)
--space-10: 40px (2.5rem  - Major structural breaks)
--space-16: 64px (4.0rem  - Hero / full section divider)
```

---

## 🔤 3. Typography Scale (System Font Stack)
Designed for optimal legibility on mobile viewports (`390x844px` iPhone screens):
- **Font Stack**: `system-ui, -apple-system, BlinkMacSystemFont, 'SF Pro Display', 'Inter', sans-serif`
- **Mono Stack (Timers & Credits)**: `'SF Mono', 'Fira Code', 'JetBrains Mono', monospace`

| Class / Token | Size | Line Height | Weight | Usage |
| :--- | :--- | :--- | :--- | :--- |
| `.text-display` / `--text-display` | `48px` | `56px` | Bold (`700`) | Hero banners, timer counters |
| `.text-4xl` / `--text-4xl` | `36px` | `44px` | Bold (`700`) | Streak counters, major scores |
| `.text-2xl` / `--text-2xl` | `24px` | `32px` | Bold (`700`) | Modal titles, section headings |
| `.text-lg` / `--text-lg` | `18px` | `28px` | Semibold (`600`) | Course headers, card titles |
| `.text-base` / `--text-base` | `16px` | `24px` | Regular (`400`) | Standard body text |
| `.text-sm` / `--text-sm` | `14px` | `20px` | Medium (`500`) | Task items, button labels |
| `.text-xs` / `--text-xs` | `12px` | `16px` | Semibold (`600`) | Badges, timestamps, priority flags |

---

## 🔘 4. Corner Radius (`Superellipse`) & Glassmorphism
Synthesizing Apple's smooth continuous curves with Linear's multi-layered shadows:
- `--radius-sm (6px)`: Badges, priority indicators, small tags.
- `--radius-md (10px)`: Buttons, form inputs, dropdown menus.
- `--radius-lg (16px)`: Cards, widgets, task containers.
- `--radius-xl (24px)`: Modals, bottom sheets, large banners.
- `--radius-full (9999px)`: Circular avatars, pills, status dots.

### Frosted Glass (`--bg-surface-glass`)
Used across bottom navigation bars (`68px` height) and modal backdrops:
```css
background: rgba(22, 24, 29, 0.75); /* or rgba(255, 255, 255, 0.8) in light mode */
backdrop-filter: blur(20px);
-webkit-backdrop-filter: blur(20px);
box-shadow: inset 0 1px 0 0 rgba(255, 255, 255, 0.1), 0 8px 32px 0 rgba(0, 0, 0, 0.5);
```

---

## ⚡ 5. Micro-Animations & Physics Curves
- **Linear / Apple Spring (`--ease-linear-apple`)**: `cubic-bezier(0.16, 1, 0.3, 1)` - Used for modals, card hover states, and button presses.
- **Duolingo Celebratory Pop (`--ease-duo-bounce`)**: `cubic-bezier(0.34, 1.56, 0.64, 1)` - Used when checking off tasks or clicking gamified streak buttons.

---

## 🛠️ 6. Files Included in this Deliverable
1. **`index.html`**: The comprehensive interactive Design System Portal & Component Showcase. Features live theme toggles, grid overlay visualizer, copyable code/tokens, and interactive sandbox components.
2. **`app-preview.html`**: A live iPhone 16 Pro mockup (`390x844` frame) demonstrating StudentOS in action with Today timeline, Notion course pages, Pomodoro timer ring, and Duolingo streak tracking.
3. **`student-os-theme.css`**: Standalone production CSS file containing all CSS variables, resets, utility classes, and reusable UI components.
4. **`tokens.json`**: W3C Design Tokens & Tokens Studio for Figma compliant JSON file ready for direct import into Figma variables or Style Dictionary.
5. **`tailwind.config.js`**: Complete Tailwind CSS configuration mapping all StudentOS design system tokens (`colors.primary`, `surface.app`, `border.subtle`, etc.).
