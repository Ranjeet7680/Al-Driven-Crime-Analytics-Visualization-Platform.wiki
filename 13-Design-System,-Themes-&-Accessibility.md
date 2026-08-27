# 🎨 Chapter 13: Design System, Themes & Accessibility

## 📌 1. The Obsidian & Pastel Design System

**CrimeScope AI 2.0** features a bespoke, military-grade tactical design system engineered for prolonged operational use in police control rooms and field environments.

```
Design System Color Palettes
┌──────────────────────────────┬──────────────────────────────┐
│  🌌 OBSIDIAN NIGHT (DARK)    │   ☀️ PASTEL DAY (LIGHT)      │
├──────────────────────────────┼──────────────────────────────┤
│ Background : #060913         │ Background : #f4f6fb         │
│ Panel BG   : #0d121f         │ Panel BG   : #ffffff         │
│ Card BG    : #111827         │ Card BG    : #ffffff         │
│ Border     : rgba(255,255..8)│ Border     : rgba(0,0,0,0.08)│
│ Primary    : #a855f7 (Purple)│ Primary    : #7c3aed (Purple)│
│ Cyan Glow  : #06b6d4         │ Blue Accent: #2563eb         │
│ Text       : #f8fafc         │ Text       : #0f172a         │
└──────────────────────────────┴──────────────────────────────┘
```

---

## 🛡️ 2. 3D Cyber Hologram Emblem & Brand Identity

The platform brand emblem is an animated 3D holographic SVG shield featuring:
- **Outer Orbital Ring (`.hologram-ring-outer`)**: Rotating dashed circular neon ring orbiting with continuous 18s velocity (`@keyframes orbitalRingRotate`).
- **Tactical Cyber Shield (`.hologram-shield`)**: Multi-vertex polygon shield filled with deep cybernetic purple-to-cyan gradient.
- **Laser Scanner Sweep (`.hologram-scanner-beam`)**: Vertical neon cyan scanner beam traversing up and down the shield (`@keyframes beamSweep`).
- **Metallic Brand Typography**: `CrimeScope` title with animated iridescent gradient shine (`@keyframes textShine`).
- **Futuristic AI 2.0 Badge**: Glowing royal purple badge with luminous drop-shadow.

---

## 🕶️ 3. Glassmorphism & Cybernetic HUD Tokens

The user interface uses modern CSS backdrop filters to create depth while maintaining readability:

```css
.glass-panel {
  background: rgba(13, 18, 31, 0.85);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.35);
}
```

---

## ♿ 4. Accessibility & Inclusive Design

* **High Contrast Mode**: Toggleable high-contrast color scheme via `#contrast-toggle`.
* **Reduced Motion**: Respects user motion sensitivity preferences (`#motion-toggle` and `prefers-reduced-motion`).
* **Dyslexia-Friendly Font**: Specialized high-readability typography toggle (`#dyslexia-font-toggle`).
* **Colorblind Modes**: Built-in adaptations for Protanopia, Deuteranopia, and Tritanopia.
* **Full Keyboard Navigation**: Complete application controllable via <kbd>Tab</kbd>, <kbd>Enter</kbd>, <kbd>Esc</kbd>, and <kbd>Ctrl+K</kbd>.
* **Multi-Language Speech Accessibility**: Spoken audio alternatives for visually impaired dispatchers across 8 Indian languages.
