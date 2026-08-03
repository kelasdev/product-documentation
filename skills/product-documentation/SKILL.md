---
name: product-documentation
description: "Use when a team needs to plan, author, or standardize product/software documentation (PRD, FSD, HLD, TRD, ERD, OpenAPI, Wireframe, Roadmap, PRODUCT.md, DESIGN.md, AGENT.md). Provides terminology verification, ready-to-use templates, and a scale-based 'need-or-not' decision matrix so the right documents are produced without over-documenting."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [documentation, product, prd, sdd, openapi, templates, knowledge-base]
    related_skills: [plan, hermes-agent-skill-authoring, requesting-code-review]
---

# Product Documentation — Knowledge Base & Authoring Guide

## Overview
Skill ini adalah basis pengetahuan (knowledge base) dokumentasi produk & perangkat lunak skala industri. Berisi 11 jenis dokumen yang umum, **verifikasi istilah** (apakah nama & kegunaannya sesuai standar industri), **template siap pakai**, dan **matriks keputusan "perlu atau tidak"** berdasarkan skala proyek.

Tujuan utama: tim tidak *over-dokumentasi* (membuat ke-11 dokumen untuk proyek kecil) dan tidak *under-dokumentasi* (menghilangkan dokumen kritis di proyek enterprise).

Folder pendukung (progresif — hanya dibaca bila perlu):
- **`references/synthesis.md`** — **Sintesis Struktur Komprehensif**: gambaran besar, verified terminology, source synthesis, decision framework, playbook, anti-patterns, quality gates. **Mulai dari sini.**
- `references/glossary.md` — verifikasi istilah & kegunaan tiap dokumen (status: ✅ terverifikasi / ⚠️ perlu perhatian / 🔧 hasil upgrade).
- `references/doc-templates.md` — kerangka Markdown untuk ke-11 dokumen (PRODUCT.md & DESIGN.md sudah di-upgrade).
- `references/product.md` — **PRODUCT.md** berbasis Impeccable (Register, Anti-References, Platform).
- `references/design-md.md` — **DESIGN.md** gabungan token spec (Google Labs) + semantic descriptions (Stitch) + anti-patterns (Impeccable).
- `references/workflow.md` — alur produksi & kapan tiap dokumen dibuat.
- `sources/bibliography.md` — daftar sumber otoritatif (URL + apa yang diverifikasi).

## When to Use
- Memulai proyek baru & perlu menentukan dokumentasi apa yang wajib dibuat.
- Menyusun/mereview PRD, FSD, HLD, TRD, ERD, OpenAPI, Wireframe, Roadmap, PRODUCT.md, DESIGN.md, atau AGENT.md.
- Memvalidasi penamaan dokumen sudah sesuai konvensi industri (TRD & AGENT.md sering ambigu).
- Ingin template yang konsisten antar dokumen.
- **Jangan gunakan untuk:** menulis kode implementasi (pakai skill coding); spesifikasi API teknis mendalam yang sudah ditangani tooling OpenAPI.

## Document Catalog (ringkasan)
| Doc | File | Menjawab | Tier | Status istilah |
|-----|------|----------|------|----------------|
| PRD | PRD.md | Apa & mengapa | Produk | ✅ Terverifikasi |
| ROADMAP | ROADMAP.md | Kapan | Produk | ✅ Terverifikasi |
| PRODUCT | PRODUCT.md | Strategic source of truth | Produk | 🔧 Impeccable model |
| FSD | FSD.md | Bagaimana fungsionalnya | Fungsional | ✅ Terverifikasi |
| WIREFRAME | WIREFRAME.md | Seperti apa tampilannya | Fungsional | ✅ Terverifikasi (UX) |
| HLD | HLD.md | Arsitektur sistem | Teknis | ✅ Terverifikasi |
| TRD | TRD.md | Detail teknis | Teknis | ⚠️ Perlu perhatian |
| ERD | ERD.md | Struktur database | Teknis | ✅ Terverifikasi |
| OPENAPI | OPENAPI.md | Kontrak API | Teknis | ✅ Terverifikasi |
| DESIGN | DESIGN.md | Visual & design system | Desain | 🔧 Token spec + semantic (Stitch) |
| AGENT | AGENT.md | Perilaku AI agent | Desain/AI | ⚠️ Perlu perhatian |

Penjelasan status "perlu perhatian" ada di `references/glossary.md`.

## Document Relationships

```mermaid
flowchart LR
    PRD[PRD.md] --> ROADMAP[ROADMAP.md]
    PRD --> PRODUCT[PRODUCT.md]
    PRD --> FSD[FSD.md]
    FSD --> HLD[HLD.md]
    HLD --> TRD[TRD/SDD.md]
    TRD --> ERD[ERD.md]
    TRD --> OPENAPI[OPENAPI.md]
    FSD --> WIREFRAME[WIREFRAME.md]
    WIREFRAME --> DESIGN[DESIGN.md]
    AGENT[AGENT.md]


    PRD -.->|"Tier: Product"| PT[🟢]
    FSD -.->|"Tier: Functional"| FT[🔵]
    HLD -.->|"Tier: Technical"| TT[🟠]
    DESIGN -.->|"Tier: Design/AI"| DT[🟣]
```
Alur produksi: **PRD** (why/what) → **FSD** (how functional) → **HLD** (arsitektur) → **TRD/SDD** (detail desain) → **ERD + OPENAPI** (data & API). WIREFRAME & DESIGN berjalan paralel di sisi UX. ROADMAP mengatur urutan waktu. AGENT dibuat bila ada komponen AI.

## Need-or-Not Decision Matrix
Gunakan untuk memutuskan dokumen mana yang wajib (detail dan matriks lengkap di `references/synthesis.md`):

- **MVP / Proyek kecil (1–3 dev):** PRD, WIREFRAME (sketsa), HLD (1 halaman), ROADMAP. Sisanya opsional.
- **Menengah (tim 4–15):** + FSD, ERD, OPENAPI, DESIGN, PRODUCT.md.
- **Enterprise / teregulasi:** + TRD (atau SDD/LLD), Agent spec (bila ada AI), traceability matrix (requirement → design → test).
- **Aturan emas:** setiap dokumen harus punya pembaca nyata dan keputusan yang ditunda. Bila tidak, jangan buat.

## Authoring Workflow
1. Tentukan skala proyek → pilih dokumen dari matriks di atas. *(Selesai bila daftar dokumen disepakati stakeholder.)*
2. Untuk tiap dokumen, salin kerangka dari `references/doc-templates.md`. *(Selesai bila section wajib terisi.)*
3. Verifikasi penamaan & kegunaan via `references/glossary.md` — khususnya **TRD** & **AGENT.md**. *(Selesai bila tidak ada flag "perlu perhatian" yang mengubah keputusan.)*
4. Tulis draf, lalu review lintas fungsi (PM, eng, design, QA). *(Selesai bila ada sign-off.)*
5. Simpan di repo (mis. `docs/`) & tautkan dari README/AGENTS.md. *(Selesai bila terindex & terjangkau.)*

## Terminology Verification (summary)
Dua istilah perlu perhatian khusus (detail di `references/glossary.md`, sumber di `sources/bibliography.md`):
- **TRD.md** — di industri, "TRD" paling sering = *Technical Requirements Document* (requirements → spesifikasi teknis). Namun isi yang Anda definisikan (DB design, API, algoritma, perf/security) lebih cocok disebut *Technical Design Document* (TDD — tapi TDD bentrok dengan Test-Driven Development) atau **SDD/LLD**. Rekomendasi: sebut TRD bila maksudnya *requirements*; sebut **SDD/LLD** bila maksudnya *desain implementasi*.
- **AGENT.md** — Anda mendefinisikan sebagai spesifikasi perilaku AI agent/chatbot. Namun file standar untuk instruksi *coding-agent* di repo adalah **AGENTS.md** (open standard, 60k+ proyek) / **CLAUDE.md** / `.github/copilot-instructions.md`. Keduanya berbeda: AGENTS.md = instruksi proyek untuk coding agent; AGENT.md (konteks skill ini) = definisi perilaku sebuah agent percakapan. Gunakan keduanya dengan pemahaman berbeda.

## Common Pitfalls
1. Membuat ke-11 dokumen untuk proyek kecil → over-dokumentasi, doc jadi usang.
2. Menyebut dokumen "Technical Design" tapi memakai singkatan TRD (biasanya = Requirements) → membingungkan pembaca. Gunakan SDD/LLD untuk desain.
3. Menyamakan AGENT.md (perilaku agent) dengan AGENTS.md (instruksi repo untuk coding agent) → tabrakan konvensi.
4. PRD berisi "how" (implementasi) → PRD harus "what/why"; implementasi ke FSD/TRD.
5. OpenAPI ditulis manual tapi tidak divalidasi → gunakan validator resmi (Swagger/Redocly).
6. ERD tanpa cardinalitas (1:1, 1:N, M:N) → relasi ambigu.

## Verification Checklist
- [ ] Skala proyek sudah ditentukan & dokumen dipilih via matriks.
- [ ] Setiap dokumen punya pembaca & keputusan nyata (bukan sekadar formalitas).
- [ ] Penamaan file sesuai katalog; tidak ada flag "perlu perhatian" yang mengubah makna.
- [ ] TRD / AGENT.md sudah dikonfirmasi maknanya (requirements vs design; agent-spec vs repo-instructions).
- [ ] Template terisi section wajib (lihat `references/doc-templates.md`).
- [ ] PRODUCT.md pakai nama bawaan Impeccable (bukan PRODUCT_SPEC.md).
- [ ] DESIGN.md punya YAML frontmatter tokens + prose evokatif.
- [ ] Dokumen terindex di repo & terhubung dari README/AGENTS.md.
- [ ] (Jika enterprise) ada traceability: requirement → design → test.
