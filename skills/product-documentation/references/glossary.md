# Glosarium & Verifikasi Istilah

Setiap entri berisi makna industri, alias, kegunaan, status verifikasi, dan catatan.
Status:
- ✅ **Terverifikasi** — sesuai standar/isi umum industri.
- ⚠️ **Perlu perhatian** — ambiguitas atau nama bentrok dengan istilah lain.
- 🔧 **Terstandar/Upgraded** — template terstandar hasil upgrade berbasis sumber industri (Impeccable, Google Labs, Stitch).

Sumber per entri ada di `../sources/bibliography.md`.

---

## 1. PRD — Product Requirements Document ✅
- **Makna:** dokumen yang mendefinisikan *apa* yang dibangun & *mengapa*, dari sudut pandang user & bisnis.
- **Alias:** MRD (Market Requirements Document) untuk level pasar.
- **Kegunaan:** sumber kebenaran (single source of truth) untuk dokumen berikutnya (FSD, HLD, TRD).
- **Sumber:** #1, #2 (bibliography).

## 2. FSD — Functional Specification Document ✅
- **Makna:** menjelaskan *bagaimana* sistem berfungsi secara detail (workflow, aturan validasi, use cases).
- **Alias:** FRD (Functional Requirements Document); juga dipakai sebagai Functional Design Specification.
- **Kegunaan:** jembatan PRD → implementasi; untuk dev, QA, tech lead.
- **Sumber:** #1.

## 3. HLD — High-Level Design ✅
- **Makna:** gambaran arsitektur sistem secara keseluruhan (komponen utama, tech stack, integrasi, strategi deployment).
- **Pasangan:** LLD (Low-Level Design) — desain level komponen/modul.
- **Sumber:** #7.

## 4. TRD — Technical Requirements Document / Technical Design Document ⚠️
- **Ambiguitas:**
  - Paling umum = **Technical Requirements Document**: menerjemahkan business intent → spesifikasi teknis (scope, functional req, NFR, technical specs, validation). Penulis: tech writer / lead engineer.
  - **Technical Design Document** (TDD) juga dipakai, tapi "TDD" bentrok dengan *Test-Driven Development* → banyak yang menyarankan **SDD** (Software Design Document) atau **LLD** sebagai gantinya.
- **Kegunaan (konteks skill ini):** detail teknis implementasi (DB design, API endpoints, algoritma, performance/security, caching).
- **Catatan penting:** isi yang Anda sebutkan (desain database, endpoint API, algoritma) sebenarnya lebih tepat disebut **SDD / LLD / Technical Design Document**, bukan "Requirements Document".
- **Rekomendasi:**
  - Bila maksud = *requirements* teknis → pertahankan **TRD** (Technical Requirements Document).
  - Bila maksud = *desain implementasi* → gunakan **SDD.md** atau **LLD.md** agar tidak ambigu. Atau biarkan `TRD.md` tapi sadari ia memadukan requirements + design.
- **Sumber:** #3, #4, #5, #6.

## 5. ERD — Entity Relationship Diagram ✅
- **Makna:** diagram hubungan entitas (tabel, atribut, relasi, PK/FK, cardinalitas).
- **Asal:** Peter Chen (1976), standar pemodelan data relasional.
- **Catatan:** selalu cantumkan cardinalitas (1:1, 1:N, M:N) dan constraint/index.

## 6. OPENAPI — OpenAPI Specification ✅
- **Makna:** standar terbuka (Linux Foundation / OpenAPI Initiative) untuk mendeskripsikan HTTP/REST API.
- **Alias:** dulu bernama **Swagger** (berganti nama 2016).
- **File standar:** `openapi.yaml` / `openapi.json` (bukan `.md`). `OPENAPI.md` = penjelasan prosa; spesifikasi sesungguhnya tetap YAML/JSON.
- **Sumber:** #8, #9, #10.

## 7. WIREFRAME — Wireframe ✅
- **Makna:** representasi low-fidelity tata letak UI (layout, posisi elemen, hierarki informasi, alur navigasi).
- **Catatan:** bedakan wireframe (low-fi) vs mockup (mid-fi) vs prototype (interaktif).
- **Status:** ✅ istilah UX standar (bukan singkatan).

## 8. ROADMAP — Product Roadmap ✅
- **Makna:** rencana strategis pengembangan dari waktu ke waktu (visi, timeline, prioritas per quarter/sprint, milestone, dependensi).
- **Status:** ✅ istilah produk standar.

## 9. PRODUCT — Product Document (Impeccable) 🔧
- **Nama file:** `PRODUCT.md` (seragam dengan Impeccable `pbakaus/impeccable`).
- **Makna:** dokumen strategis *single source of truth* produk yang menjawab "who/what/why". Bukan lagi "Product Specification" generik.
- **Field (dari Impeccable init):** `Register` (Brand vs Product), `Platform` (web/ios/android/adaptive), `target users`, `product purpose`, `brand personality & voice`, **`anti-references`** (eksplisit "JANGAN"), `strategic design principles`.
- **Kompilasi:** fitur/UX/NFR/monetisasi/kompetitor tetap ada sebagai section bawah.
- **Catatan penting:** Nama PRODUCT.md bukan PRODUCT_SPEC.md — ini penting agar compatible dengan Impeccable yang secara eksplisit membaca `PRODUCT.md` di root repo.
- **Lihat:** `references/product.md` (struktur lengkap), `references/doc-templates.md` (template).
- **Sumber:** #15 (Impeccable).

## 10. DESIGN — Design Document 🔧 (Token Spec + Semantic Descriptions)
- **Nama file:** `DESIGN.md`.
- **Makna:** source of truth desain UI/UX yang bisa diparsing mesin DAN dibaca manusia.
- **Ganda:** (1) **YAML tokens** — nilai normatif (`colors`, `typography`, `spacing`, `rounded`, `components`) dari Google Labs spec yang bisa dikonversi ke `tokens.json`/Figma/Tailwind. (2) **Prose evokatif** — deskripsi berbasis bahasa desainer dari Stitch (mis. "Deep Muted Teal-Navy (#294056) — Used exclusively for primary CTAs").
- **Section wajib:** Overview (atmosphere + register), Colors (palette + roles + states), Typography (rules + weights), Layout & Spacing, Elevation & Depth, Shapes, Components (per komponen + states), Do's and Don'ts (anti-patterns Impeccable).
- **Status:** 🔧 terstandar berbasis 3 sumber: Google Labs token spec (#16), Stitch semantic (#17), Impeccable anti-patterns (#15).
- **Lihat:** `references/design-md.md` (guide lengkap), `references/doc-templates.md` (template).
- **Sumber:** #15, #16, #17.

## 11. AGENT — Agent Specification ⚠️
- **Makna (konteks skill ini):** spesifikasi perilaku & kemampuan AI agent/chatbot (persona, batasan, tools, prompt engineering, conversation flow, edge cases).
- **⚠️ Bedakan dengan AGENTS.md:** file standar (open standard, 60k+ proyek open-source) untuk instruksi *coding-agent* di repo — berisi konvensi, build/test commands, arsitektur, batasan. Juga **CLAUDE.md** (Claude Code) & `.github/copilot-instructions.md` (Copilot).
- **Perbedaan kunci:**
  - `AGENTS.md` = "bagaimana cara kerja di codebase ini" (untuk coding agent, vendor-neutral).
  - `AGENT.md` (konteks skill ini) = "bagaimana sebuah agent percakapan seharusnya berperilaku" (definisi agent / system-prompt contract).
- **Rekomendasi:** gunakan **AGENTS.md** untuk instruksi repo; gunakan **AGENT.md** untuk mendokumentasikan agent produk Anda. Jangan campur.
- **Sumber:** #11, #12, #13, #14.
