# PRODUCT.md — Upgrade Berdasarkan Impeccable & DESIGN.md Spec

PRODUCT.md yang lama (flat feature list) diperbarui agar setara dengan standar praktik terkini.
Dua sumber yang dipelajari:
- **Impeccable** (`pbakaus/impeccable`, Apache-2.0, 46k+ ⭐): konsep `PRODUCT.md` sebagai *strategic source of truth* yang menjawab "who/what/why" via **Register, Platform, target users, product purpose, brand personality, anti-references, strategic design principles**. Ide kunci: **anti-references** (eksplisit "apa yang TIDAK boleh") dan pemisahan **Brand vs Product register**.
- **DESIGN.md Format** (Google Labs `google-labs-code/design.md`): open format terstandar dengan **YAML design tokens** (colors, typography, spacing, rounded, components) + prose. Dipakai sebagai pasangan visual dari PRODUCT.md.

## Perubahan dari versi lama → baru
| Aspek | Lama | Baru (upgrade) |
|-------|------|----------------|
| Fokus | Daftar fitur datar | Strategi + persona + batasan negatif |
| Desain | Generik | Terhubung ke DESIGN.md token spec |
| Anti-pattern | Tidak ada | **Anti-references** eksplisit (Impeccable) |
| Register | — | Brand vs Product lane (Impeccable) |
| Platform | — | web / ios / android / adaptive |

---

## Struktur PRODUCT.md (recommended)

```markdown
# PRODUCT.md — <Nama Produk>

## 1. Register (Brand vs Product)
- Pilih SATU: Brand (marketing/landing/portfolio) | Product (app/dashboard/tool)
- Alasan pemilihan & konsekuensi desain:

## 2. Platform
- web | ios | android | adaptive
- Catatan: mobile web tetap "web".

## 3. Product Purpose (Why)
- Masalah yang diselesaikan & mengapa sekarang:

## 4. Target Users (Personas)
- Persona 1 (role, goal, frustrasi):
- Persona 2:

## 5. Brand Personality & Voice
- 3 kata fisik (bukan "modern/elegan"): mis. "warm, mechanical, opinionated"
- Nada bicara (tone) & batasan ekspresi:

## 6. Fitur & Fungsionalitas Detail
- Fitur wajib (MVP) → mapping ke PRD:
- Fitur nice-to-have:

## 7. Anti-References (eksplisit "JANGAN")
- Jangan: font default training-data (Inter/DM Sans/Playfair) tanpa alasan brand
- Jangan: card bersarang, gray-on-colored, bounce easing
- Jangan: reinvent affordance standar
> Ini guardrail — diambil dari model Impeccable. Lebih kuat dari "do's" saja.

## 8. Strategic Design Principles
- Prinsip 1 (mis. "consistency over surprise" untuk product register)
- Prinsip 2:

## 9. User Experience (UX) & Alur Pengguna
- Key flows & empty/error states:

## 10. Spesifikasi Non-Fungsional
- Performa / Skalabilitas / Keamanan:

## 11. Strategi Monetisasi (bila ada)
-

## 12. Kompetitor & Diferensiasi
- Kompetitor & apa yang membuat beda:

## 13. Design Contract (link)
- DESIGN.md (token spec): <path>
- Wireframe: <path>
```

> **Contoh terisi (fiktif: TaskFlow — task manager untuk tim kecil)**
>
> ```markdown
> # PRODUCT.md — TaskFlow
>
> ## 1. Register
> **Product** — aplikasi web tool, bukan marketing landing page. Konsekuensi: fokus pada efisiensi, kecepatan, utility.
>
> ## 2. Platform
> web (desktop-first, responsive untuk tablet).
>
> ## 3. Product Purpose
> Tim kecil kehilangan visibilitas tugas karena tools existing terlalu berat. TaskFlow adalah task tracker minimal yang bisa dipakai dalam 2 klik.
>
> ## 4. Target Users
> - **Lead (Project Manager):** butuh dashboard status semua task dalam 1 layar.
> - **Engineer:** butuh create/update task tanpa loading lama.
>
> ## 5. Brand Personality & Voice
> *fast, no-nonsense, humble* — tidak ada animasi, tidak ada onboarding wizard. Cuma form + list.
>
> ## 6. Fitur & Fungsionalitas
> - Wajib (MVP): Create task, Assign, Update status, List view → PRD.
> - Nice-to-have: Comments, Labels.
>
> ## 7. Anti-References
> - Jangan: drag-and-drop (butuh waktu dev terlalu besar untuk MVP).
> - Jangan: real-time sync (cukup refresh manual).
> - Jangan: notifikasi email (tim pakai Slack).
>
> ## 8. Strategic Design Principles
> *Consistency over surprise* — semua action pakai pattern yang sama (create/edit/delete).
>
> ## 13. Design Contract
> - DESIGN.md: `docs/DESIGN.md`
> - Wireframe: `docs/WIREFRAME.md`
> ```

---

## Struktur DESIGN.md (token spec — Google Labs)

DESIGN.md bukan sekadar prose; gunakan YAML frontmatter + body agar AI tool bisa
parsing. Token di-convert ke `tokens.json`, Figma variables, Tailwind theme.

```markdown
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
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 32px
rounded:
  sm: 4px
  md: 8px
  full: 9999px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.md}"
    padding: 12px
---

# DESIGN — <Nama Produk>

## Overview
- Brand personality, target audience, respons emosional yang diharapkan.

## Colors
- Primary / Secondary / Tertiary / Neutral + peran semantik.

## Typography
- Strategi font (2 family bila perlu), scale, line length.

## Layout & Spacing
- Grid model, spacing scale (mis. 8px base).

## Elevation & Depth
- Shadow vs tonal layers (flat design).

## Shapes
- Corner radius language.

## Components
- Buttons, inputs, lists, tooltips: variants + states.

## Do's and Don'ts
- Guardrails konkret (WCAG AA 4.5:1, max 2 font weight/screen, dll).
```

Referensi token lengkap: `google-labs-code/design.md` (lihat `sources/bibliography.md` #15).
