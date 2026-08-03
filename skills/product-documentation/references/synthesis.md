# Sintesis Struktur Komprehensif — Product Documentation

Panduan ini menyatukan seluruh pengetahuan yang terakumulasi: verifikasi istilah (11 dokumen), upgrade dari 3 sumber industri (Impeccable, Stitch, Google Labs), framework keputusan, dan anti-patterns lintas dokumen.

Baca panduan ini sebagai titik awal. Setelah memahami gambaran besar, telusuri file spesifik yang ditunjuk untuk detail.

---

## 1. Arsitektur Dokumentasi — The Complete Map

### 1.1 Tier System

Setiap dokumen masuk ke salah satu dari 4 tier. Tiap tier menjawab pertanyaan berbeda:

```
TIER 1 — PRODUK (Strategi: WHO / WHAT / WHY / WHEN)
  PRODUCT.md ← source of truth strategis (Impeccable model)
  PRD.md     ← apa yang dibangun & mengapa
  ROADMAP.md ← kapan & urutan

TIER 2 — FUNGSIONAL (Desain: HOW fungsional)
  FSD.md       ← bagaimana sistem berfungsi
  WIREFRAME.md ← seperti apa tampilannya

TIER 3 — TEKNIS (Implementasi: HOW teknis)
  HLD.md       ← arsitektur sistem
  TRD/SDD.md   ← detail desain implementasi
  ERD.md       ← struktur database
  OPENAPI.md   ← kontrak API

TIER 4 — DESAIN & AI (Visual & Perilaku)
  DESIGN.md  ← design system (token spec + semantic)
  AGENT.md   ← perilaku AI agent
```

### 1.2 Alur Informasi (Information Flow)

```mermaid
flowchart TD
    PRODUCT["PRODUCT.md<br/><i>(strategic anchor)</i>"] --> PRD["PRD.md"]
    PRODUCT --> ROADMAP["ROADMAP.md"]
    PRODUCT --> WIREFRAME["WIREFRAME.md"]
    PRD --> FSD["FSD.md"]
    FSD --> DESIGN["DESIGN.md (paralel)"]
    FSD --> HLD["HLD.md"]
    HLD --> TRD["TRD/SDD.md"]
    TRD --> ERD["ERD.md"]
    TRD --> OPENAPI["OPENAPI.md"]
```

**Aturan dependensi:** setiap dokumen tingkat bawah MEMBUTUHKAN dokumen tingkat atas sebagai input. Jangan menulis ERD tanpa HLD, jangan menulis FSD tanpa PRD.

### 1.3 Siapa yang Membaca

| Tier | Pembaca utama | Pembaca sekunder |
|------|---------------|------------------|
| Produk | PM, Stakeholder, Exec | Semua tim |
| Fungsional | Designer, QA, Dev | PM, Tech Lead |
| Teknis | Engineer, Architect | QA, DevOps |
| Desain/AI | Designer, AI Engineer | PM, Frontend Dev |

---

## 2. Konsensus Industri — Verified Terminology

### 2.1 Status Semua Istilah

| # | Istilah | Status | Sumber verifikasi |
|---|---------|--------|-------------------|
| 1 | PRD | ✅ Terverifikasi | #1, #2 |
| 2 | FSD/FRD | ✅ Terverifikasi | #1 |
| 3 | HLD/LLD | ✅ Terverifikasi | #7 |
| 4 | TRD | ⚠️ Ambigu | #3, #4, #5, #6 |
| 5 | ERD | ✅ Terverifikasi | (Peter Chen 1976) |
| 6 | OpenAPI | ✅ Terverifikasi | #8, #9, #10 |
| 7 | Wireframe | ✅ Terverifikasi | (UX standard) |
| 8 | Roadmap | ✅ Terverifikasi | (Product standard) |
| 9 | PRODUCT.md | 🔧 Impeccable | #15 |
| 10 | DESIGN.md | 🔧 Multi-source | #15, #16, #17 |
| 11 | AGENT.md | ⚠️ Bentrok nama | #11, #12, #13, #14 |

### 2.2 Resolusi Ambiguitas

**TRD — dua makna, pilih yang benar:**
- Makna A (paling umum): *Technical Requirements Document* → requirements diterjemahkan ke spesifikasi teknis. Tulis: `TRD.md`.
- Makna B: *Technical Design Document* → desain implementasi (DB, API, algoritma). Tulis: `SDD.md` atau `LLD.md` (bukan TRD, karena TDD bentrok dengan Test-Driven Development).
- Aturan: jika isi dokumen berisi "desain database, API endpoints, algoritma" → itu SDD/LLD, bukan TRD.

**AGENT.md — dua konsep, jangan campur:**
- `AGENT.md` (skill ini) = definisi perilaku agent percakapan (persona, tools, prompt, flow).
- `AGENTS.md` (open standard, 60k+ proyek) = instruksi proyek untuk coding agent (build commands, conventions, boundaries).
- `CLAUDE.md` = varian Claude Code dari AGENTS.md.
- Aturan: gunakan AGENT.md untuk agent produk Anda, AGENTS.md untuk instruksi repo.

---

## 3. Sumber yang Dipelajari — Source Synthesis

### 3.1 Impeccable (pbakaus/impeccable, 46k+ ⭐)
**Kontribusi:** Model PRODUCT.md sebagai strategic source of truth.
- Field kunci: Register (Brand vs Product), Platform, target users, product purpose, brand personality, anti-references, strategic design principles.
- Ide terkuat: **anti-references** — batasan negatif eksplisit ("JANGAN lakukan X") lebih efektif dari daftar "do's".
- Penamaan: `PRODUCT.md` (bukan PRODUCT_SPEC.md).
- Anti-patterns: card bersarang, gray-on-colored, bounce easing, modal sebagai first thought.

### 3.2 Stitch design-md (Google Labs)
**Kontribusi:** Semantic design system — bahasa evokatif untuk AI prompt.
- Pola: **Deskriptif nama (#hex) — peran fungsional.** ("Deep Muted Teal-Navy (#294056) — Used exclusively for primary CTAs").
- Struktur: Atmosphere → Colors → Typography → Components → Layout → Design Notes.
- Setiap token punya "why" di baliknya, bukan sekadar nilai.

### 3.3 Google Labs DESIGN.md Spec (google-labs-code/design.md)
**Kontribusi:** Token spec normatif yang bisa diparsing mesin.
- YAML frontmatter: colors, typography, spacing, rounded, components.
- Token references: `{colors.primary}`, `{rounded.md}` — bisa dikonversi ke `tokens.json`/Figma/Tailwind.
- Section wajib: Overview, Colors, Typography, Layout, Elevation, Shapes, Components, Do's/Don'ts.

### 3.4 Saling Melengkapi

```mermaid
flowchart LR
    A["Impeccable<br/>Strategic context (WHO/WHY + anti-patterns)"] <--> B["Stitch<br/>Semantic layer (descriptive names + functional roles)"]
    B <--> C["Google Labs spec<br/>Machine-readable tokens (YAML + references)"]
```

DESIGN.md kini punya 3 layer yang bekerja bersama:
1. **YAML tokens** — untuk tools (Figma, Tailwind, CI/CD validator)
2. **Prose evokatif** — untuk AI agents & manusia
3. **Do's/Don'ts** — anti-patterns dari Impeccable

---

## 4. Framework Keputusan — When to Create What

### 4.1 Scale Matrix

| Skala | Tim | Dokumen wajib | Dokumen opsional |
|-------|-----|---------------|------------------|
| **MVP** | 1-3 dev | PRD, ROADMAP, WIREFRAME (sketsa), HLD (1 hlm) | PRODUCT.md |
| **Menengah** | 4-15 | + FSD, ERD, OPENAPI, DESIGN, PRODUCT.md | TRD/SDD |
| **Enterprise** | 15+ | + TRD/SDD/LLD, AGENT.md, traceability matrix | Semua |

### 4.2 Anti-Matrix — Kapan JANGAN Membuat

| Dokumen | Jangan buat bila... |
|---------|---------------------|
| PRD | Tidak ada stakeholder yang akan membacanya |
| FSD | Tim sudah punya kontrak fungsional yang jelas |
| HLD | Proyek sudah punya arsitektur yang terdokumentasi |
| TRD/SDD | Tim kecil (<4) sudah sepakat approach secara lisan |
| ERD | Tidak ada database relasional |
| OPENAPI | API tidak di-expose ke konsumen eksternal |
| WIREFRAME | UI sudah terdokumentasi di tool desain |
| ROADMAP | Timeline tidak perlu dikomunikasikan ke stakeholder |
| PRODUCT.md | Proyek sudah punya product context yang hidup di tool lain |
| DESIGN.md | Tidak ada UI yang dibangun |
| AGENT.md | Tidak ada AI/chatbot dalam produk |

### 4.3 Aturan Emas

> Setiap dokumen harus punya **pembaca nyata** dan **keputusan yang ditunda**.
> Jika tidak ada yang akan membacanya DAN tidak ada keputusan yang bergantung padanya → jangan buat.

---

## 5. Alur Produksi — Production Pipeline

### 5.1 Urutan Wajib (Dependencies)

```
1. PRODUCT.md  → anchor strategis (WHO/WHY)
2. PRD         → apa yang dibangun (WHAT)
3. ROADMAP     → kapan (WHEN)
4. FSD         → bagaimana fungsional (HOW-functional)
5. WIREFRAME   → seperti apa tampilannya (paralel dengan FSD)
6. DESIGN.md   → design system (paralel dengan FSD)
7. HLD         → arsitektur (depends on FSD)
8. TRD/SDD     → detail teknis (depends on HLD)
9. ERD         → struktur data (depends on HLD)
10. OPENAPI    → kontrak API (depends on HLD + ERD)
11. AGENT.md   → perilaku AI (bila ada komponen AI)
```

### 5.2 RACI per Dokumen

| Dokumen | Responsible | Accountable | Consulted | Informed |
|---------|-------------|-------------|-----------|----------|
| PRODUCT.md | PM | CPO | Design, Eng | Semua |
| PRD | PM | CPO | Design, Eng, QA | Semua |
| ROADMAP | PM | CPO | Eng, Design | Semua |
| FSD | Designer + PM | Tech Lead | Eng, QA | PM |
| WIREFRAME | Designer | Design Lead | PM, Eng | QA |
| HLD | Architect | Tech Lead | Eng, PM | QA |
| TRD/SDD | Tech Lead | Architect | Eng | PM, QA |
| ERD | Backend Dev | Tech Lead | Architect | Frontend, QA |
| OPENAPI | Backend Dev | Tech Lead | Frontend | QA, PM |
| DESIGN.md | Designer | Design Lead | PM | Eng |
| AGENT.md | AI Engineer | Tech Lead | PM, Design | Eng |

### 5.3 Quality Gates per Step

| Step | Gate | Ceklis |
|------|------|--------|
| PRODUCT.md selesai | Register dipilih, anti-references terisi | Semua 13 section terisi |
| PRD selesai | Success metrics ditulis, scope jelas | Tidak ada "TBD" di section wajib |
| FSD selesai | Setiap fitur punya workflow + validasi | Bisa di-review oleh QA |
| HLD selesai | Diagram blok lengkap, tech stack final | Bisa dievaluasi untuk NFR |
| TRD/SDD selesai | Traceability: requirement → desain → test | Semua API + DB terdokumentasi |
| DESIGN.md selesai | Tokens + prose + Do's/Don'ts | Bisa diparse oleh AI tool |
| Semua selesai | Index di repo, terhubung dari README/AGENTS.md | Bisa ditemukan dalam <30 detik |

---

## 6. Anti-Patterns Lintas Dokumen

### 6.1 Naming Pitfalls

| # | Salah | Benar | Mengapa |
|---|-------|-------|---------|
| 1 | PRODUCT_SPEC.md | PRODUCT.md | Nama Impeccable bawaan, compatible dengan tooling |
| 2 | TRD.md untuk desain | SDD.md atau LLD.md | TRD = Requirements, bukan Design |
| 3 | AGENTS.md untuk agent spec | AGENT.md | AGENTS.md = repo instructions, bukan agent behavior |
| 4 | OPENAPI.md berisi JSON | openapi.yaml (file terpisah) | .md = prose, .yaml = spesifikasi |
| 5 | DESIGN.md tanpa tokens | DESIGN.md dengan YAML frontmatter | Tanpa tokens, AI tools tidak bisa parse |

### 6.2 Content Pitfalls

| # | Pitfall | Solusi |
|---|---------|--------|
| 1 | PRD berisi "how" (implementasi) | PRD harus "what/why"; "how" ke FSD/TRD |
| 2 | ERD tanpa cardinalitas | Selalu cantumkan 1:1, 1:N, M:N + constraint |
| 3 | OpenAPI ditulis manual, tidak divalidasi | Gunakan Swagger/Redocly validator |
| 4 | DESIGN.md tanpa functional states | Setiap komponen punya: default, hover, focus, active, disabled, loading, error |
| 5 | PRODUCT.md tanpa anti-references | Anti-references = guardrail paling kuat (Impeccable) |
| 6 | Dokumen "floating" (tidak terhubung) | Selalu tautkan ke README/AGENTS.md |
| 7 | Wireframe tanpa empty/error states | Wireframe harus cover: normal, empty, error, loading |

### 6.3 Process Pitfalls

| # | Pitfall | Solusi |
|---|---------|--------|
| 1 | Membuat semua 11 doc untuk MVP | Gunakan scale matrix — MVP hanya butuh 4 doc |
| 2 | Menulis doc tanpa pembaca | Aturan emas: pembaca nyata + keputusan yang ditunda |
| 3 | Review hanya oleh penulis | Review lintas fungsi (PM, eng, design, QA) |
| 4 | Doc usang tidak diupdate | Tandai versi & tanggal review; matikan jika tidak dipakai |
| 5 | Tidak ada traceability | Enterprise: requirement (PRD) → design (TRD) → test case |

---

## 7. Playbook — Quick Start by Project Type

### 7.1 MVP / Side Project (1-3 dev, 1-2 minggu)

```
LANGKAH 1: Buat PRD.md (30 menit)
  → Tulis: masalah, tujuan, 3-5 fitur wajib, target user, out-of-scope.

LANGKAH 2: Buat WIREFRAME.md (15 menit)
  → Sketsa layout 2-3 halaman utama. ASCII art sudah cukup.

LANGKAH 3: Buat HLD.md (20 menit)
  → 1 diagram blok, tech stack, 1 paragraf deployment strategy.

LANGKAH 4: Buat ROADMAP.md (10 menit)
  → Timeline 2-3 minggu, 3 milestone.
```

**Total: ~75 menit. 4 dokumen. Cukup.**

### 7.2 Produk Menengah (4-15 tim, 1-3 bulan)

```
LANGKAH 1-4: Sama seperti MVP (di atas).

LANGKAH 5: Buat PRODUCT.md (45 menit)
  → Register: Product. Platform: web. 3 personas. 5 anti-references.

LANGKAH 6: Buat FSD.md (2-3 jam)
  → Detail workflow per fitur, use cases, validasi rules.

LANGKAH 7: Buat ERD.md (1 jam)
  → Diagram Mermaid, cardinalitas, index.

LANGKAH 8: Buat OPENAPI.md (2 jam)
  → OpenAPI 3.1 YAML + validasi via Swagger UI.

LANGKAH 9: Buat DESIGN.md (2 jam)
  → YAML tokens + prose evokatif. Ikuti struktur Stitch/Google Labs.

LANGKAH 10: Review lintas fungsi (1 jam)
  → PM, eng, design, QA review bersama.
```

**Total: ~10-12 jam. 9 dokumen. Terstruktur.**

### 7.3 Enterprise / Teregulasi (15+ tim, 3+ bulan)

```
LANGKAH 1-10: Sama seperti Menengah (di atas).

LANGKAH 11: Buat TRD.md atau SDD.md (4-6 jam)
  → Pilih nama yang benar (lihat glossary). Traceability matrix wajib.

LANGKAH 12: Buat AGENT.md (jika ada AI component) (2 jam)
  → Persona, tools, conversation flow, edge cases, error handling.

LANGKAH 13: Validasi semua dokumen (2 jam)
  → Checker: semua link aktif, semua "TBD" terisi, semua token valid.

LANGKAH 14: Index & publish (30 menit)
  → README.md punya daftar semua doc. AGENTS.md punya pointer ke docs/.
```

**Total: ~18-24 jam. 11 dokumen. Compliance-ready.**

---

## 8. Verification Gates — Quality Checklist per Dokumen

### 8.1 Universal (semua dokumen)

- [ ] Nama file sesuai katalog (PRODUCT.md, bukan PRODUCT_SPEC.md)
- [ ] Setiap section wajib terisi (tidak ada "TBD" di section kritis)
- [ ] Ada setidaknya 1 pembaca yang akan menggunakan dokumen ini
- [ ] Dokumen terindex di repo (README/AGENTS.md punya pointer)
- [ ] Tanggal & versi tercatat (untuk tracking usang)

### 8.2 Per Dokumen

**PRD.md:**
- [ ] Success metrics spesifik & terukur (bukan " meningkatkan UX")
- [ ] Out-of-scope ditulis eksplisit
- [ ] Persona punya frustrasi, bukan hanya demografi

**PRODUCT.md:**
- [ ] Register dipilih (Brand | Product) dengan alasan
- [ ] Platform ditentukan (web | ios | android | adaptive)
- [ ] Anti-references minimal 5 item
- [ ] 3 kata brand personality (bukan "modern/elegant")

**FSD.md:**
- [ ] Setiap fitur punya: input → proses → output
- [ ] Validasi rules tertulis per field
- [ ] Use cases mencakup happy path + error path

**HLD.md:**
- [ ] Diagram blok menunjukkan semua komponen utama
- [ ] Tech stack final (bukan "akan diputuskan")
- [ ] Integrasi eksternal terdokumentasi

**TRD/SDD.md:**
- [ ] Traceability matrix: requirement → desain → test
- [ ] NFR spesifik (bukan " harus cepat")
- [ ] Semua API endpoints terdokumentasi

**ERD.md:**
- [ ] Cardinalitas (1:1, 1:N, M:N) ditunjukkan
- [ ] Primary key & foreign key ditandai
- [ ] Index & constraint tercatat

**OPENAPI.md:**
- [ ] File .yaml valid (lulus validator Swagger/Redocly)
- [ ] Semua endpoint punya request/response schema
- [ ] Authentication scheme terdefinisi

**DESIGN.md:**
- [ ] YAML frontmatter punya minimal: colors, typography, spacing
- [ ] Setiap warna punya nama deskriptif + hex + peran fungsional
- [ ] Setiap komponen punya minimal 3 states
- [ ] Do's/Don'ts section terisi (bukan kosong)

**WIREFRAME.md:**
- [ ] Minimal 3 states: normal, empty, error
- [ ] Breakpoint utama terdokumentasi (mobile/desktop)
- [ ] Alur navigasi antar halaman terlihat

**AGENT.md:**
- [ ] Persona & tone ditulis (bukan "default assistant")
- [ ] Tools & batasan terdefinisi
- [ ] Edge cases minimal 5 skenario

---

## 9. Referensi Cepat — File Map

| Butuh... | Baca file |
|----------|-----------|
| Gambaran besar arsitektur | Dokumen ini (Sintesis) |
| Verifikasi istilah | `references/glossary.md` |
| Template kosong per dokumen | `references/doc-templates.md` |
| Detail PRODUCT.md (Impeccable) | `references/product.md` |
| Detail DESIGN.md (token + semantic) | `references/design-md.md` |
| Urutan produksi & RACI | `references/workflow.md` |
| Sumber otoritatif & URL | `sources/bibliography.md` |
