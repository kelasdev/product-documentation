# DESIGN.md — Comprehensive Guide
Sumber: Google Labs spec (#16), Stitch design-md skill (#17), Impeccable anti-patterns (#15).

## Filosofi
DESIGN.md bukan sekadar style guide — ia adalah **source of truth AI-first** yang bisa diparsing
oleh mesin (YAML tokens) dan dibaca oleh manusia (prose evokatif).

## Pendekatan Ganda: Token + Prose

### Token (normatif — untuk mesin)
YAML frontmatter berisi nilai pasti yang bisa dikonversi ke `tokens.json`, Figma variables, Tailwind config.
Gunakan `path.to.token` syntax untuk referensi silang.

### Prose (deskriptif — untuk manusia & AI prompt)
Bahasa evokatif + nama warna deskriptif (mis. "Deep Muted Teal-Navy (#294056)")
membantu AI menghasilkan output visual yang konsisten. Ikuti pola Stitch:
**Deskriptif nama (#hex) — peran fungsional.**

---

## Struktur Lengkap (gabungan spec)

```yaml
---
version: alpha
name: <Nama Design System>
colors:
  primary: "#1A1C1E"
  secondary: "#6C7278"
  tertiary: "#B8422E"
  neutral: "#F7F5F2"
typography:
  h1:
    fontFamily: Public Sans
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.02em
  body-md:
    fontFamily: Public Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  label-caps:
    fontFamily: Space Grotesk
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0.1em
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 64px
rounded:
  sm: 4px
  md: 8px
  lg: 12px
  full: 9999px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.md}"
    padding: 12px
  button-primary-hover:
    backgroundColor: "{colors.secondary}"
---
```

## Sections (wajib, urutan dari Google Labs spec)

### 1. Overview (Visual Theme & Atmosphere)
Hybrid format: register-aware + atmosfer evokatif.
```markdown
## Overview
- **Register:** Product (task UI) | Brand (marketing).
- **Atmosphere:** [evokatif — mis. "Utilitarian refinement with gallery-like spacing"].
- **Key characteristics:** bullet points deskriptif.
```

### 2. Colors (Color Palette & Roles)
Token + prose evokatif (Stitch model).
```markdown
## Colors
### Primary Foundation
- **Deep Muted Teal-Navy** (#294056) — Used exclusively for primary CTAs and active states.
### Accent
- ...
### Functional States
- **Success Moss** (#10B981) — Confirmation states.
- **Alert Terracotta** (#EF4444) — Error states.
```
Token: `colors:` di frontmatter.

### 3. Typography Rules
Token + deskriptif.
```markdown
## Typography
**Primary:** Manrope — Modern, geometric sans-serif.
- **Headlines (H1):** Semi-bold 600, 2.75-3.5rem, letter-spacing 0.02em.
- **Body:** Regular 400, 1rem, line-height 1.7.
- **Labels:** Medium 500, 0.875rem, uppercase + letter-spacing 0.06em.
```
Token: `typography:` di frontmatter.

### 4. Layout & Spacing
```markdown
## Layout & Spacing
- **Grid:** 12-column, max-width 1440px, fluid gutters (24px mobile / 32px desktop).
- **Base unit:** 8px micro / 16px component.
- **Section margins:** 5-8rem breathing room.
```
Token: `spacing:` di frontmatter.

### 5. Elevation & Depth
```markdown
## Elevation & Depth
- Default: flat. Hover: whisper-soft shadow (0 2px 8px rgba(0,0,0,0.06)).
```

### 6. Shapes
```markdown
## Shapes
- Buttons: 8px/0.5rem radius — approachable, modern.
- Cards: 12px/0.75rem radius — soft, refined.
- Inputs: 8px/0.5rem radius (consistent with buttons).
```
Token: `rounded:` di frontmatter.

### 7. Component Stylings
Deskriptif per komponen + state.
```markdown
## Components
### Buttons
- **Primary:** Deep Muted Teal-Navy bg, white text, 8px radius.
- **States:** default, hover (darken), focus (soft glow), disabled (50% opacity).
### Cards
- **Background:** alternates Warm Cream / Light Gray.
- **Shadow:** flat default → whisper on hover.
```
Token: `components:` di frontmatter.

### 8. Do's and Don'ts
Hybrid: Impeccable anti-patterns + a11y rules.
```markdown
## Do's and Don'ts
### Do
- Use primary color for single most important action per screen.
- Maintain WCAG AA contrast (4.5:1).
- Use 8px grid consistently.
### Don't
- Nest cards inside cards.
- Use gray text on colored backgrounds.
- Use bounce/elastic easing (feels dated).
- Reinvent standard affordances for flavor.
- Use display fonts in UI labels/data.
```

---

## Pitfalls
1. Prose tanpa token → AI tool tidak bisa parse → konsistensi berkurang.
2. Token tanpa prose → tidak ada konteks "mengapa" → dev membuat keputusan salah.
3. Warna "blue" generik → harus deskriptif (mis. "Ocean Deep Cerulean") + hex.
4. Lupa functional states → error/success tidak konsisten di seluruh UI.
5. Section Do's/Don'ts kosong → anti-patterns tidak dieksekusi.
---

## Template
Kerangka Markdown siap salin ada di `references/doc-templates.md` — cari **DESIGN.md** section.

## Validasi & Tooling

DESIGN.md dapat divalidasi dan dikonversi ke format lain:

| Tool | Fungsi |
|------|--------|
| **YAML Lint** (`yamllint`) | Validasi struktur YAML frontmatter. Jalankan: `yamllint DESIGN.md` |
| **Stitch** `create_design_system_from_design_md` | Generate design system dari DESIGN.md ke Stitch project |
| **`design.md` parser** | Ekstrak token → `tokens.json`, Figma variables, atau Tailwind `theme.extend` |
| **CI/CD** | Tambah step di pipeline: validasi DESIGN.md YAML + cek semua hex code valid + pastikan section wajib ada |

> **Rekomendasi:** Simpan DESIGN.md di repo dan tambahkan hook CI untuk menjalankan `yamllint` tiap commit. Jika ada perubahan token warna, notifikasi tim design.
