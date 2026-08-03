# Workflow Produksi Dokumentasi

Panduan kapan & bagaimana tiap dokumen dibuat, berdasarkan skala proyek.

## 1. Tentukan Skala Proyek
| Skala | Ciri | Dokumen wajib |
|-------|------|---------------|
| MVP / Kecil | 1–3 dev, 1 produk | PRD, WIREFRAME (sketsa), HLD (1 hlm), ROADMAP |
| Menengah | 4–15 orang | + FSD, ERD, OPENAPI, DESIGN, PRODUCT.md |
| Enterprise / Teregulasi | tim besar, compliance | + TRD/SDD/LLD, AGENT (bila ada AI), traceability matrix |

> Matriks lengkap dengan opsi opsional & anti-matrix ada di `references/synthesis.md` → **4.1 Scale Matrix**.

Aturan emas: tiap dokumen harus punya **pembaca nyata** dan **keputusan yang ditunda**. Bila tidak, jangan buat.

## 2. Urutan Produksi (dependencies)
1. **PRD** dulu — jangkar "why/what". Tanpa PRD, dokumen lain melayang.
2. **ROADMAP** — atur urutan waktu dari PRD.
3. **FSD** — terjemahkan PRD ke "how functional".
4. **WIREFRAME + DESIGN** — paralel, dari FSD & brand.
5. **HLD** — arsitektur dari FSD.
6. **TRD/SDD + ERD + OPENAPI** — detail teknis dari HLD & FSD.
7. **PRODUCT.md** — kompilasi strategis (bila dipakai).
8. **AGENT** — bila ada komponen AI agent.

## 3. Siapa Penulis (RACI)

| Dokumen | Responsible (pembuat) | Accountable (penyetuju) | Consulted (kontributor) | Informed (diberi tahu) |
|---------|----------------------|------------------------|------------------------|----------------------|
| PRD, ROADMAP, PRODUCT.md | Product Manager | CPO / Product Director | Engineering Lead | All team |
| FSD | Product Designer + PM | Product Manager | Engineers | QA |
| WIREFRAME, DESIGN | Product Designer | Product Manager | Engineers | — |
| HLD, ERD | Architect / Tech Lead | CTO / Lead Architect | Engineers | PM |
| TRD/SDD, OPENAPI | Engineers | Tech Lead | Architect | PM |
| AGENT | AI Engineer + PM | Tech Lead | Security / Privacy | PM |

> Catatan: untuk tim kecil (MVP), role Accountable dan Responsible bisa dipegang orang yang sama. Pastikan tetap ada orang yang *explicitly* menyetujui.

## 4. Review & Sign-off
- Review lintas fungsi (PM, eng, design, QA) sebelum "final".
- Untuk enterprise: ada traceability matrix — setiap requirement (PRD) → desain (TRD/SDD) → test case.

## 5. Penyimpanan & Penemuan
- Simpan di `docs/` (atau root repo per konvensi).
- Tautkan dari `README.md` dan `AGENTS.md` agar agent/coding tool menjangkau.
- Jangan commit credential/secret ke dalam doc.

## 6. Maintenance
- Doc usang lebih berbahaya dari tanpa doc. Tandai versi & tanggal review.
- Untuk proyek agile: PRD/FSD bisa hidup sebagai issue/epic di tracker, bukan file statis.

## 7. Versioning & Governance

Setiap dokumen adalah *living artifact* — perlu dirawat agar tidak usang.

| Praktik | Detail |
|---------|--------|
| **Version field** | Tambah `version: x.y.z` di frontmatter YAML tiap dokumen. Increment major untuk perubahan struktural, minor untuk konten baru. |
| **Changelog** | Simpan changelog di `docs/CHANGELOG.md` atau di section Appendix tiap dokumen. Catat: tanggal, apa yang berubah, siapa. |
| **Review cadence** | Setiap quarter: review semua dokumen aktif. Update yang outdated, archive yang tidak relevan. |
| **Sync PRODUCT.md ↔ DESIGN.md** | Jika salah satu berubah, yang lain harus direview. Token colors/typography di DESIGN.md harus konsisten dengan panduan brand di PRODUCT.md. |
| **Deprecation** | Dokumen usang → pindahkan ke `docs/archived/`, tambah banner "⚠️ Dokumen ini sudah tidak aktif sejak YYYY-MM-DD." |
| **Traceability** | Untuk enterprise: setiap requirement (PRD) → desain (TRD/SDD) → test case harus punya ID unik yang bisa dilacak. |
