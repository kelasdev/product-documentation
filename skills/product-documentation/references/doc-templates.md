# Template Dokumen (Kerangka Markdown)

Salin kerangka di bawah sesuai dokumen yang dibutuhkan. Isi hanya section wajib (lihat SKILL.md → Need-or-Not Matrix). Section opsional bisa dihapus untuk proyek kecil.

---

## PRD.md — Product Requirements Document
```markdown
# PRD — <Nama Produk/Fitur>

## 1. Latar Belakang & Masalah
- Masalah yang diselesaikan:
- Mengapa sekarang:

## 2. Tujuan & Success Metrics
- Tujuan:
- Metrik keberhasilan (KPI):

## 3. Target Pengguna (Personas)
- Persona 1:
- Persona 2:

## 4. Fitur & Fungsionalitas
- Fitur wajib (MVP):
- Fitur nice-to-have:

## 5. Batasan & Asumsi
- Batasan:
- Asumsi:

## 6. Out of Scope
- Tidak termasuk:

## 7. Dependensi
-
```

> **Contoh terisi (fiktif: TaskFlow — task manager untuk tim kecil)**
>
> <details>
> <summary>Klik untuk lihat</summary>
>
> ```markdown
> # PRD — TaskFlow
>
> ## 1. Latar Belakang & Masalah
> - **Masalah:** Tim kecil (3-10 orang) kesulitan tracking tugas karena tools existing (Jira/Asana) terlalu berat.
> - **Mengapa sekarang:** 2 missed deadline karena task terlewat. Tim butuh solusi MVP 2 minggu.
>
> ## 2. Tujuan & Success Metrics
> - **Tujuan:** Task tracker minimal yang bisa dipakai tim internal.
> - **Metrik:** 100% task tercatat dalam 1 minggu, 0 missed deadline karena error tracking.
>
> ## 3. Target Pengguna
> - **Persona 1 (Lead):** lihat status semua task sekilas.
> - **Persona 2 (Engineer):** update status dengan 2 klik.
>
> ## 4. Fitur & Fungsionalitas
> - **Wajib:** Create task, Assign, Update status (Todo/Doing/Done), List view.
> - **Nice-to-have:** Comments, Labels, Drag-and-drop reorder.
>
> ## 5. Batasan & Asumsi
> - **Batasan:** No real-time sync. Refresh manual.
> - **Asumsi:** Tim punya Slack untuk notifikasi.
>
> ## 6. Out of Scope
> - Email notification, calendar integration, mobile app.
>
> ## 7. Dependensi
> - Auth dari company SSO.
> ```
> </details>

---

## FSD.md — Functional Specification Document
```markdown
# FSD — <Nama Produk/Fitur>

## 1. Ringkasan
- Referensi PRD:

## 2. Deskripsi Fitur (per fitur)
### Fitur A
- Tujuan:
- Alur kerja (workflow):
- Aturan validasi & logika bisnis:
- Input → Proses → Output:

## 3. Skenario Penggunaan (Use Cases)
- UC-1:
- UC-2:

## 4. Non-Functional Requirements
- Performa / Keamanan / Skalabilitas:

## 5. Integrasi
- Sistem eksternal terkait:
```

---

## HLD.md — High-Level Design
```markdown
# HLD — <Nama Sistem>

## 1. Arsitektur Sistem
- Diagram blok (Mermaid/ASCII):

## 2. Komponen Utama
- Komponen 1 — tanggung jawab:
- Komponen 2 — tanggung jawab:

## 3. Tech Stack
- Backend / Frontend / Database / Infra:

## 4. Integrasi Eksternal
-

## 5. Strategi Deployment & Infrastruktur
-

## 6. Pertimbangan Lintas Batas (NFR)
- Skalabilitas / Keamanan / Ketersediaan:
```

---

## TRD.md / SDD.md — Technical Requirements / Design Document
> ⚠️ Lihat glossary: gunakan `TRD.md` untuk requirements, `SDD.md`/`LLD.md` untuk desain implementasi.
```markdown
# TRD / SDD — <Nama Sistem>

## 1. Scope & Asumsi
- In scope / Out of scope:
- Asumsi:

## 2. Functional Requirements (teknis)
- FR-1:
- FR-2:

## 3. Non-Functional Requirements
- Performa / Keamanan / Reliabilitas:

## 4. Technical Specifications & Constraints
- Tech stack, API, integrasi, platform:

## 5. Desain / Algoritma
- (untuk SDD/LLD) penjelasan modul, class, algoritma:

## 6. Validation & Acceptance Criteria
- Setiap requirement → metode verifikasi (traceability):
```

---

## ERD.md — Entity Relationship Diagram
```markdown
# ERD — <Nama Database>

## 1. Diagram (Mermaid ER)
\`\`\`mermaid
erDiagram
  USER ||--o{ ORDER : places
  ORDER ||--|{ ORDER_ITEM : contains
  ORDER_ITEM }o--|| PRODUCT : refers
\`\`\`

## 2. Entitas & Atribut
- USER (id PK, name, email, created_at)
- ORDER (id PK, user_id FK, total, status)

## 3. Cardinalitas & Constraint
- 1:N, M:N, PK/FK, index:
```

---

## OPENAPI.md — OpenAPI Specification
> Spesifikasi sesungguhnya tetap `openapi.yaml/json`. `OPENAPI.md` adalah penjelasan prosa + referensi.
```markdown
# OpenAPI — <Nama API>

## 1. Referensi Spesifikasi
- File: `openapi.yaml` (OpenAPI 3.1.0)
- Validator: Swagger UI / Redocly

## 2. Ringkasan Endpoint
| Method | Path | Deskripsi |
|--------|------|-----------|
| GET | /users | List user |
| POST | /users | Buat user |

## 3. Contoh (cuplikan openapi.yaml)
\`\`\`yaml
openapi: 3.1.0
info:
  title: <API>
  version: 1.0.0
paths:
  /users:
    get:
      responses:
        '200':
          description: OK
\`\`\`
```

---

## WIREFRAME.md — Wireframe
```markdown
# Wireframe — <Halaman/Fitur>

## 1. Layout (ASCII / deskripsi)
\`\`\`
+----------------------------+
| Header [Logo] [Nav]       |
+--------+-------------------+
| Sidebar| [Konten utama]   |
| - Menu | - Card A         |
| - Menu | - Card B         |
+--------+-------------------+
\`\`\`

## 2. Elemen UI & Posisi
- Tombol utama: kanan-atas
- Form login: tengah

## 3. Alur Navigasi
- Login → Dashboard → Detail

## 4. Placeholder Konten
- [Gambar produk], [Teks deskripsi]
```

---

## ROADMAP.md — Product Roadmap
```markdown
# Roadmap — <Nama Produk>

## 1. Visi Jangka Panjang
-

## 2. Timeline & Fase
| Fase | Periode | Fokus |
|------|---------|-------|
| Q1   | 2026    | MVP   |
| Q2   | 2026    | Growth|

## 3. Prioritas per Periode
- Q1: Fitur A, Fitur B

## 4. Milestone & Deliverables
- M1: Rilis beta

## 5. Ketergantungan Antar Fitur
-
```

---

## PRODUCT.md — Product Document (Impeccable model)
> Nama seragam `PRODUCT.md` — compatible dengan Impeccable. Lihat `references/product.md`.
```markdown
# PRODUCT — <Nama Produk>

## 1. Register (Brand | Product)
- Brand (marketing/landing/portfolio) | Product (app/dashboard/tool)
- Alasan & konsekuensi desain:

## 2. Platform
- web | ios | android | adaptive

## 3. Product Purpose (Why)
- Masalah & mengapa sekarang:

## 4. Target Users (Personas)
- Persona 1 (role, goal, frustrasi):

## 5. Brand Personality & Voice
- 3 kata fisik: mis. warm, mechanical, opinionated
- Nada bicara & batasan:

## 6. Fitur & Fungsionalitas Detail
- MVP → mapping ke PRD; nice-to-have:

## 7. Anti-References (eksplisit JANGAN)
- Jangan: font default training-data, card bersarang, gray-on-colored
- Jangan: bounce easing, modal sebagai first thought

## 8. Strategic Design Principles
- Mis. "consistency over surprise", "density for tools"

## 9. UX & Alur Pengguna
- Key flows, empty/error states, skeleton loading:

## 10. Spesifikasi Non-Fungsional
- Performa / Skalabilitas / Keamanan:

## 11. Strategi Monetisasi (bila ada)
-

## 12. Kompetitor & Diferensiasi
-

## 13. Design Contract
- DESIGN.md: <path> | WIREFRAME: <path>
```

---

## DESIGN.md — Design Document (Token Spec + Semantic Descriptions)
> Gabungan Google Labs token spec + Stitch semantic model + Impeccable anti-patterns.
> Lengkap di `references/design-md.md`.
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
  h1: { fontFamily: Public Sans, fontSize: 48px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.02em }
  body-md: { fontFamily: Public Sans, fontSize: 16px, fontWeight: 400, lineHeight: 1.6 }
  label-caps: { fontFamily: Space Grotesk, fontSize: 12px, fontWeight: 500, lineHeight: 1, letterSpacing: 0.1em }
spacing: { xs: 4px, sm: 8px, md: 16px, lg: 32px, xl: 64px }
rounded: { sm: 4px, md: 8px, lg: 12px, full: 9999px }
components:
  button-primary: { backgroundColor: "{colors.primary}", textColor: "{colors.neutral}", rounded: "{rounded.md}", padding: 12px }
---

# DESIGN — <Nama Produk>

## 1. Overview (Visual Theme & Atmosphere)
- Register: Product | Brand.
- Atmosphere: [evokatif — "Utilitarian refinement with gallery-like spacing"].
- Key characteristics:

## 2. Colors (Palette & Roles)
### Primary Foundation
- **Deep Muted Teal-Navy** (#294056) — Primary CTA, active states.
### Functional States
- **Success Moss** (#10B981) — Confirmation.
- **Alert Terracotta** (#EF4444) — Error.

## 3. Typography Rules
- **Primary:** Manrope — geometric sans-serif.
- **Headlines (H1):** Semi-bold 600, 2.75-3.5rem.
- **Body:** Regular 400, 1rem, line-height 1.7.
- **Labels:** Medium 500, 0.875rem, uppercase + spacing 0.06em.

## 4. Layout & Spacing
- 12-column grid, max-width 1440px.
- 8px base unit, 5-8rem section margins.

## 5. Elevation & Depth
- Default: flat. Hover: whisper-soft shadow.

## 6. Shapes
- Buttons: 8px radius. Cards: 12px radius. Inputs: 8px radius.

## 7. Components
### Buttons
- Primary: Deep Muted Teal-Navy bg, white text.
- States: default, hover (darken), focus (glow), disabled (50% opacity).
### Cards
- Background: alternates cream/gray. Shadow: flat → whisper on hover.

## 8. Do's and Don'ts
- Do: primary color for single action per screen, WCAG AA 4.5:1.
- Don't: nest cards, gray-on-colored, bounce easing, display fonts in labels.
```

---

## AGENT.md — Agent Specification
> ⚠️ Ini berbeda dari AGENTS.md (instruksi repo untuk coding agent). Lihat glossary.
```markdown
# Agent Spec — <Nama Agent>

## 1. Persona & Karakteristik
- Peran:
- Nada bicara (tone):

## 2. Batasan & Aturan Perilaku
- Tidak boleh:
- Harus:

## 3. Tools & Kemampuan
- Tool 1:
- Tool 2:

## 4. Prompt Engineering & Template
- System prompt:

## 5. Alur Percakapan (Conversation Flow)
- Onboarding → Task → Closing

## 6. Edge Cases & Error Handling
- Bila user ambigu:
- Bila tool gagal:
```
