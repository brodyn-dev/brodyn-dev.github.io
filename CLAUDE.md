# BRODYN website (brodynhq.com)

Baca bahagian atas [PROGRESS.md](PROGRESS.md) (Status semasa + Isu terbuka) dulu sebelum mula kerja, dan update dia lepas keputusan/pembetulan penting.

## 1. Ringkasan

Website BRODYN — Business Intelligence & Digital Solutions. Static HTML/CSS: tiada build step, JavaScript atau dependency luar.
GitHub Pages, repo `brodyn-dev/brodyn-dev.github.io`, domain `brodynhq.com` (fail `CNAME`). `main` = live terus (tiada Actions workflow).

## 2. Peta fail

- `index.html` — homepage (hero, services, workflow, work, skills, about, contact)
- Case study (kongsi stylesheet + nav): `malaysia-labour-market.html`, `semakfaedah.html`, `mebooks.html`, `financial-tracker.html`, `business-financial-review.html`. Page baru: sertakan CSP, `manifest.webmanifest` dan pautan nav `.app-only`
- `website-design.html` — page servis website (guna gaya case study; dipaut dari kad servis 04)
- `privacy.html` — notis privasi English + Melayu (dipaut dari semua footer). Kemas kini kedua-dua bahasa dan tarikh bila cara kumpul data berubah (borang, analitik, hosting, emel)
- `manifest.webmanifest` (boleh di-install; tiada service worker), `_config.yml` (kecualikan CLAUDE.md & PROGRESS.md dari website; jangan tambah `.nojekyll`)
- `404.html` — path mesti mula dengan `/`
- `assets/tokens.css`, `assets/base.css` — design tokens & reset
- `assets/site.css` — stylesheet utama (sistem v3 "premium": DM Sans, kad bucu bulat + bayang lembut, ruang lapang, hero & contact gelap, satu aksen teal; `--teal-ink` untuk teks atas cerah)
- `assets/fonts/` (DM Sans + OFL, notis dalam `NOTICE.md`), `assets/covers/` (SVG abstrak), `assets/icons/` + `favicon.ico` (favicon, touch icon, share-card)
- `assets/media/` — video & screenshot demo. **Data rekaan sahaja**
- `LICENSE` (all rights reserved), `README.md` (muka depan public, kekalkan profesional), `.claude/` (preview lokal, gitignored)

## 3. Arahan lazim

- Preview lokal: server `static-preview` dalam `.claude/launch.json` (port 8799). CSS di-cache pelayar; hard reload bila semak.
- Screenshot Edge headless: jalankan dari PowerShell, bukan Git Bash.
- Video demo: skrip rakaman, slide dan muzik ada di `.claude/video-tools/` (lokal). Setiap projek guna muzik asal yang berlainan; data rekaan sahaja.

## 4. Aliran kerja

- Semua perubahan = branch + PR, termasuk nota dalaman; merge hanya selepas user setuju. Jangan push terus ke `main` (admin boleh bypass, jadi push akan lepas tanpa dihalang).
- Commit message: English (ringkas, imperatif).
- Lepas fix visual, semak grid dan overflow pada mobile, 2-lajur dan desktop lebar.

## 5. Peraturan

- Jangan ubah `CNAME`, `robots.txt`, `sitemap.xml` atau lesen tanpa diminta (tambah page baru ke sitemap: tanya dulu).
- Jangan link balik `assets/theme-monochrome.css` (fail lama, tak digunakan).
- Section Credentials dah dibuang atas permintaan user. Jangan tambah balik.
- Jangan invent fakta/testimoni/logo klien. Card projek mesti jujur (fork = "customized open-source").
- Contrast min 4.5:1 (WCAG AA), diukur.
- Jangan sebut nama laman rujukan visual dalam commit, PR atau dokumentasi.
- Projek perniagaan persendirian: jangan sebut nama syarikat, kaitan keluarga atau jenis produk; guna perihalan generik. Nama peribadi tak disebut dalam copy.
- Tukar tagline = jana semula `assets/icons/share-card.png`.
