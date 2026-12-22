# BRODYN website (brodynhq.com)

Baca [PROGRESS.md](PROGRESS.md) dulu sebelum mula kerja, dan update dia lepas keputusan/pembetulan penting.

## Apa projek ni

Website personal/business untuk BRODYN — Business Intelligence & Digital Solutions.
Static HTML/CSS, takde build step, takde JS framework, takde dependency luar.
Host kat GitHub Pages, repo `brodyn-dev/brodyn-dev.github.io`, custom domain `brodynhq.com` (fail `CNAME`).
GitHub Pages serve terus dari branch `main` (takde GitHub Actions workflow) — commit/merge ke `main` = live terus.

## Struktur fail

- `index.html` — homepage (hero, services, portfolio/work, skills, about, credentials, contact)
- `malaysia-labour-market.html`, `financial-tracker.html`, `business-financial-review.html` — case study page (kongsi stylesheet + nav dengan index)
- `assets/media/` — video demo Financial Tracker + poster. **Data rekaan sahaja**; jangan letak video/screenshot dengan data kewangan sebenar
- `assets/tokens.css` + `assets/base.css` — design tokens & reset
- `assets/site.css` — shared stylesheet (sistem "drafting sheet" v2: hero & contact gelap, badan terang, margin berhatch, radius 0, keyline, label mono, tajuk dua-tona; skip link, reduced-motion). Tekstur titik = CSS gradient sebab CSP `img-src 'self'`
- `assets/theme-monochrome.css` — **tak di-link lagi** (di-unlink semasa redesign PR #11), fail dikekalkan je. Jangan link balik tanpa sebab.
- `assets/credentials/*.pdf` — sijil yang privacy-edited (surname redacted) — jangan upload sijil asli/belum redacted
- `LICENSE` — all rights reserved (keputusan user; jangan tukar ke MIT/open tanpa diminta)
- `CNAME`, `robots.txt`, `sitemap.xml` — jangan tukar melainkan diminta
- `README.md` — muka depan repo (public): tech, struktur, cara run lokal, workflow PR. Kekalkan profesional.
- `.claude/` — config preview lokal, di-gitignore (tak ditrack).
- `_old-drafts/` — arkib draf/export lama (zip & folder extract versi sebelum ni), **tak ditrack git** (.gitignore). Boleh padam bila dah confirm tak perlu.

## Peraturan kerja

- Ni live production website — jangan push terus ke `main` untuk perubahan besar. Guna branch + PR macam workflow sedia ada (lihat git log untuk contoh nama branch & commit message).
- Jangan ubah `CNAME` kecuali diminta — ubah ni boleh rosakkan domain brodynhq.com.
- Sijil dalam `assets/credentials/` mesti kekal privacy-edited (surname redacted, metadata dibuang). Jangan replace dengan versi asal.
- Commit message boleh guna Bahasa Melayu (ikut history sedia ada) atau English — tengok konteks.
- Perubahan visual besar (tema, layout) **mesti** branch + PR — push direct ke `main` pernah di-block classifier.
- Lepas fix visual, check grid di beberapa lebar (mobile, 2-lajur, 3-lajur desktop) — isu slot kosong hanya nampak di desktop lebar.
- Jangan sebut nama laman rujukan visual dalam commit, PR atau dokumentasi.
- Jangan invent fakta/testimoni/logo klien. Card projek mesti jujur (contoh: fork = declare "customized open-source").
- Contrast min 4.5:1 (WCAG AA); ukur betul, bukan agak.
- Projek perniagaan persendirian/keluarga: jangan sebut nama syarikat, kaitan keluarga atau jenis produk khusus dalam copy atau dokumentasi. Guna perihalan generik.
