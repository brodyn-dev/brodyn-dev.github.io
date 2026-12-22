# BRODYN website (brodynhq.com)

Baca bahagian atas [PROGRESS.md](PROGRESS.md) (Status semasa + Isu terbuka) dulu sebelum mula kerja, dan update dia lepas keputusan/pembetulan penting.

## 1. Ringkasan

Website BRODYN — Business Intelligence & Digital Solutions. Static HTML/CSS: tiada build step, JavaScript atau dependency luar.
GitHub Pages, repo `brodyn-dev/brodyn-dev.github.io`, domain `brodynhq.com` (fail `CNAME`). `main` = live terus (tiada Actions workflow).

## 2. Peta fail

- `index.html` — homepage (hero, workflow, work, services, skills, about, contact)
- `malaysia-labour-market.html`, `financial-tracker.html`, `business-financial-review.html` — case study (kongsi stylesheet + nav)
- `404.html` — path mesti mula dengan `/`
- `assets/tokens.css`, `assets/base.css` — design tokens & reset
- `assets/site.css` — stylesheet utama (sistem v3 "premium": DM Sans, kad bucu bulat + bayang lembut, ruang lapang, hero & contact gelap, satu aksen teal; `--teal-ink` untuk teks atas cerah)
- `assets/fonts/` (DM Sans + OFL, notis dalam `NOTICE.md`), `assets/covers/` (SVG abstrak), `assets/icons/` + `favicon.ico` (favicon, touch icon, share-card)
- `assets/media/` — video & screenshot demo. **Data rekaan sahaja**
- `LICENSE` (all rights reserved), `README.md` (muka depan public, kekalkan profesional), `.claude/` (preview lokal, gitignored)

## 3. Arahan lazim

- Preview lokal: server `static-preview` dalam `.claude/launch.json` (port 8799). CSS di-cache pelayar; hard reload bila semak.
- Screenshot Edge headless: jalankan dari PowerShell, bukan Git Bash.

## 4. Aliran kerja

- Perubahan visual, copy atau besar = branch + PR; merge hanya selepas user setuju. Push terus ke `main` untuk perubahan besar tak dibenarkan.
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
