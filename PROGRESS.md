# Progress Log

## Status semasa (2026-12-31)

- Branch `main`, live di brodynhq.com. Repo **public**, `main` ada branch protection (PR diperlukan, admin boleh bypass).
- Reka bentuk v3 "premium" (PR #32): DM Sans self-host, kad bucu bulat, hero dengan thumbnail 3 projek, workflow 5 langkah, services 6 kad.
- Favicon, gambar preview link dan `404.html` (PR #33).
- Halaman: `index.html`, 5 case study (Labour Market, SemakFaedah, MeBooks, Financial Tracker, Business Financial Review), semua ada video. Selected work: 8 card, 5 berlabel Watch demo.
- Page servis: `website-design.html` (live, dah di-index Google 31 Dis). 6 kad servis bermula dengan masalah pelanggan.
- Contact ada "What happens next" (3 langkah; balasan dalam 2 hari bekerja) dan `privacy.html` dwibahasa.
- Boleh di-install sebagai app (manifest sahaja, tiada service worker); mod app ada menu bawah.
- MeBooks di `mebooks.brodynhq.com` (alamat lama redirect 308).
- Git lokal repo ni guna emel noreply GitHub (emel sebenar akan ditolak GH007).

## Keputusan tetap

- About: tak justify; perenggan dipisah dengan jarak (`gap`).
- Card fork open-source mesti declare "customized open-source".
- Semua perubahan = branch + PR. Nama laman rujukan visual tak didedahkan.
- Repo kekal public (Pages free perlukan public). Lesen: all rights reserved.
- Projek perniagaan persendirian: perihalan generik sahaja.
- Media projek: data rekaan sahaja, tiada angka/nama/bank sebenar. Instance peribadi tak dilink awam; demo pihak lain mesti di-declare.
- Tiada JavaScript (CSP `script-src 'none'`). Font di-host sendiri (CSP `font-src 'self'`), lesen direkod dalam `NOTICE.md`.
- Contrast min 4.5:1, diukur. Tiada metrik/testimoni/logo klien rekaan.
- Nama peribadi tak disebut dalam copy website.
- Tempoh balasan enquiry: 2 hari bekerja (user, 2026-12-31). Tukar di `index.html` dan `website-design.html` serentak.

## Isu terbuka

| Isu | Nota |
|---|---|
| Uji peranti sebenar | Tindakan user: telefon sebenar (menu, hero, video + audio), Safari/Firefox |
| Preview link | Tindakan user: hantar link di WhatsApp/LinkedIn (cache: cuba `?v=2`) |
| Contrast 2 case page | Labour Market dan Financial Tracker belum diukur semula selepas redesign |
| Cover abstrak | 3 card guna ilustrasi (`assets/covers/`), ganti bila ada screenshot selamat |
| Search Console | Tindakan user: semak 5 case study di URL Inspection, Request indexing hanya jika belum masuk. Tengok Performance hujung Jan 2027 |
| Borang enquiry | Keputusan user: perlu Microsoft Forms atau cukup emel bertemplat |
| Had servis Profit & Cost Review | Tindakan user: tanya MIA secara bertulis tentang had analisis pengurusan sebelum ambil bayaran pertama |
| Notis privasi | Draf ikut PDPA s.7, belum disemak peguam. Keputusan user: tempoh simpan emel enquiry (sekarang "selagi perlu"), dan sebut alat AI jika enquiry diproses dengannya. Belum dalam `sitemap.xml` |
| Hosting laman pelanggan | GitHub Pages ada had untuk kegunaan bisnes; teks servis website masih menyebutnya |
| Harga dan tempoh servis website | Belum ditetapkan; page sengaja tak sebut |
| Grid Selected work | Kekalkan jumlah slot gandaan 4 bila tambah projek (card feature = 2 slot) |
| Teks "Role" di page MeBooks | User sahkan: "design, build and database rules, working with Claude Code" |
| Skrip video | Salinan di `.claude/video-tools/` (lokal, gitignored); laluan dalam skrip perlu disemak sebelum guna semula |
| Nombor SSM di footer | User semak sama ada patut dipaparkan |
| URL repo `hafizz-training-log` | Link "View source" masih ada nama. User rename repo, kemudian kemas link |
| Butiran lama dalam git history | Commit lama kekal terdedah; tulis semula history tak disyorkan |
| DKIM `brodynhq.com` belum Enabled | Tindakan user: toggle di Microsoft Defender (CNAME dah naik 25 Dis; Microsoft belum sync) |

## Log Round (terbaru atas)

## 2026-12-31 — Langkah seterusnya, notis privasi dan tempoh balasan (PR #58 dan #59, merged)

- Section contact ada "What happens next" (3 langkah). `privacy.html` dwibahasa dipaut dari semua footer.
- Tempoh balasan 2 hari bekerja ditulis di `index.html` dan `website-design.html` (keputusan user).
- `sitemap.xml` sengaja tidak diubah: `privacy.html` belum dimasukkan.

## 2026-12-31 — Servis Profit & Cost Review (PR #57, merged)

- Kad servis 05 "Research, Reporting & Decision Support" diganti dengan "Profit & Cost Review"; contoh dipaut ke `business-financial-review.html`.
- Had: analisis pengurusan sahaja, bukan perakaunan, audit atau cukai. Tiada harga atau tempoh. Emel minta pelanggan jangan lampirkan rekod kewangan dulu.

## 2026-12-31 — Laluan quote (PR #55, merged)

- Services dinaikkan terus selepas hero (dulu di bawah 8 projek). Latar berselang ditukar: services, work, about.
- "Request a quote" di hero, 6 kad servis, contact dan page website. Butang kad buka emel dengan soalan ikut servis; butang hero pergi ke section contact. Butang hero "View the work" diganti (pautan "All 8 projects" kekal di bawahnya).
- Emel quote diuji user dari telefon sebenar: sampai.
- Belum dibuat: borang (Microsoft Forms); tunggu keputusan user.

## 2026-12-31 — Search Console

- User submit `https://brodynhq.com/sitemap.xml` (sebelum ini belum pernah ada dalam senarai; hanya Labour Market dan SemakFaedah). Property jenis domain, jadi guna alamat penuh.
- Sitemap: status Success, 7 discovered pages.
- Emel ujian ke `admin@brodynhq.com` sampai (diuji user).
- URL Inspection: `website-design.html` "URL is on Google", tak perlu Request indexing.
- Page servis kedua (laporan Excel/Power BI) ditangguh sampai nampak data Performance.

## 2026-12-31 — Page servis website (PR #52, merged)

- `website-design.html`, dipaut dari kad servis 04. Tiada CSS baru. Tiada harga atau tempoh siap (keputusan user); contoh dilabel projek sendiri, bukan kerja klien.
- Keyword sasaran: "website design malaysia", "website design for small business". Cadangan carian Google sahaja, jumlah carian belum disemak.
- Ditambah ke `sitemap.xml` (user setuju).

## 2026-12-31 — Copy servis ikut masalah pelanggan (PR #51, merged)

- 6 kad servis: tambah satu ayat masalah (`.t-problem`) dan tulis semula penerangan. Nama servis dan senarai bullet kekal.
- Masalah ialah andaian daripada senarai servis, bukan petikan pelanggan; jangan letak tanda petik.

## 2026-12-25 — Tamat sesi

- Sesi ni: page SemakFaedah dan MeBooks dengan video, video Labour Market, label Watch demo, boleh di-install + menu bawah, kemas mobile, semakan security, DNS emel, MeBooks pindah domain, kemas fail .md (PR #35-#48).
- Semakan akhir: website tiada build/test. MeBooks: build lokal gagal sebab komputer kehabisan memori; Vercel build commit yang sama berjaya.
- Baki semuanya tindakan user (lihat Isu terbuka).

## 2026-12-25 — MeBooks pindah ke mebooks.brodynhq.com (PR #47, merged)

- Link card, page `mebooks.html` dan slide akhir video ditukar. Domain, DNS, Supabase dan code MeBooks dah siap & disahkan live. `mebooksv2.vercel.app` redirect 308 ke alamat baru (disahkan); reset password ok.

## 2026-12-25 — Page MeBooks + video (branch `feature/mebooks-case-study`, PR #46, merged)

- `mebooks.html`, video 35 saat (muzik asal), card guna screenshot + Watch demo. Dirakam dari app lokal dengan backend palsu: semua buku dan pembaca rekaan, database sebenar tak disentuh. Ditambah ke `sitemap.xml`.

## 2026-12-25 — Menu bawah untuk mod app (PR #45, merged)

- `display-mode: standalone` + skrin kecil: menu (Home, Services, Portfolio, Contact) tetap di bawah. Browser biasa tak berubah. Pautan `.app-only` ada dalam nav setiap page; page baru kena ada juga.
- Belum diuji pada app yang di-install sebenar.

## 2026-12-25 — Kemas paparan mobile (PR #44, merged)

- CSS dalam media query sahaja: pautan menu dan footer 44px, video Financial Tracker di tengah, homepage lebih pendek (375px: 15997 ke 14261px) tanpa buang kandungan kecuali penerangan 3 kad kecil di hero.

## 2026-12-25 — DNS emel dan domain

- DMARC `p=none` dipasang (laporan ke admin@). Lepas beberapa minggu laporan bersih, pertimbang `quarantine`.
- Dua CNAME DKIM dipasang di Cloudflare; toggle Microsoft masih perlu dihidupkan.
- `brodynhq.com` Verified di GitHub Pages; rekod TXT kekal.

## 2026-12-25 — Semakan security ringan

- `_config.yml` mengecualikan CLAUDE.md dan PROGRESS.md daripada website (masih ada dalam repo public). Jangan tambah `.nojekyll`, pengecualian ni akan hilang.
- `metrain` disahkan di belakang Cloudflare Access. Tiada secret dikesan dalam sejarah git.

## 2026-12-25 — Website boleh di-install (PR #40, merged)

- `manifest.webmanifest` + ikon 192/512/maskable, dipaut pada semua page. Sengaja tanpa service worker: tiada JavaScript, tiada mod offline.

## 2026-12-25 — Video cara guna Labour Market (branch `feature/labour-market-video`, PR #39, merged)

- Video 32 saat di `malaysia-labour-market.html` (rakaman laman live, input contoh, muzik asal lain daripada SemakFaedah) + label Watch demo pada card.

## 2026-12-25 — Label "Watch demo" pada 3 card

- Card yang ada video dapat label ▶ Watch demo (CSS sahaja). Thumbnail SemakFaedah kini ke case study, bukan laman live.
- Keputusan: Selected work kekal card (bukan video atau slide show).

## 2026-12-25 — Page case study SemakFaedah + video (branch `feature/semakfaedah-case-study`, PR #35, user setuju, merged)

- `semakfaedah.html` (struktur sama dengan Business Financial Review), video 24 saat (muzik asal, dijana dengan skrip) dan 3 screenshot (jawapan rekaan, dari salinan lokal), link "Read case study" pada card.
- Tiada CTA jualan pada page ni (projek awam bukan untung). `sitemap.xml` belum ditambah: tunggu user.
- Disemak: 375px tiada overflow, imej dan video dimuat. Contrast tak diukur semula (guna class sama dengan Business Financial Review).

## 2026-12-23 — Card SemakFaedah dalam Selected work (branch `feature/semakfaedah-card`, PR dan merge)

- Card baharu (screenshot laman, label tidak rasmi), pautan footer, kiraan jadi 8 projek / 6 live.
- Business Financial Review tak lagi `.feature` supaya grid kekal 4+4. Disemak 1366/800/375: tiada overflow.

## 2026-12-22 — Tamat sesi

PR #27–#33 merged (highlight projek, case study, buang Credentials, redesign, favicon/404). Tiada kerja kod belum-commit; baki tindakan ada dalam Isu terbuka.

## 2026-12-22 — Favicon, gambar preview link, page 404 (PR #33, merged & live)

- `assets/icons/` (favicon.svg, apple-touch-icon.png, share-card.png 1200x630) + `favicon.ico`; meta og/twitter di 4 page; `404.html` guna path mula dengan "/" (GitHub Pages hidang di semua kedalaman URL).
- Kalau tukar tagline, share-card.png kena dijana semula. Preview WhatsApp/LinkedIn di-cache oleh platform tu, mungkin lambat berubah.

## 2026-12-22 — Redesign "premium pass" (PR #32, merged & live)

- Audit: rupa terlalu "lukisan teknikal" (hatch, kotak tajam, mono kecil di mana-mana), tangga workflow dan pokok services padat, 4 card kosong tanpa gambar, header mobile 3 baris, hero mini card tak ada visual.
- Ubah: DM Sans self-host (OFL, NOTICE.md), kad radius 16px + bayang lembut, hero dengan 3 thumbnail projek, workflow jadi 5 langkah mendatar, services jadi 6 kad, cover SVG abstrak (assets/covers), tajuk panjang dipecah jadi tajuk + subtajuk, header mobile dipendekkan, scroll reveal CSS sahaja.
- Disemak: overflow 0 di 375px, contrast teks >= 4.5:1 (homepage + business review). Belum diuji: telefon sebenar, Safari/Firefox.
- Item "Font Geist" tak relevan lagi (DM Sans dipakai).

## 2026-12-22 — Buang section Credentials (branch `chore/remove-credentials`)

- Permintaan user: section sijil dan link nav/footer dibuang dari semua page. Fail PDF `assets/credentials/` dipadam (user setuju). Salinan lama masih ada dalam sejarah git.

## 2026-12-22 — Highlight kerja client: Business Financial Review (branch `feature/business-financial-review`)

- Ganti card analitik perniagaan lama dengan case study `business-financial-review.html` + video 24s + 3 screenshot (`assets/media/business-review-*`). Card feature 2 lajur pindah ke sini; Labour Market jadi card biasa (kedua depan). Hero mini: MeBooks diganti.
- Privasi: semua angka dalam media ialah rekaan (salinan sementara projek, dibina semula dengan input rawak, label generik, tajuk naratif laporan sebenar diganti sebab ia dedahkan penemuan). Salinan sementara dah dipadam. JANGAN guna screenshot terus dari laporan sebenar.
- Keputusan user: kerja ni patut ditonjolkan; jangan sebut jenis produk/nama client. Sitemap ditambah atas permintaan user.

## 2026-12-22 — Refresh Financial Tracker (branch `feature/financial-tracker-refresh`)

- Video demo dibina semula (37s, ada scene Patterns) daripada template awam `4538b2c` dengan data rekaan, dalam salinan sementara; poster baru. Teks page dikemas (Patterns, Map, anggaran cukai, tema).
- Repo template pun dah dikemas (`a2edf24`): video, GIF, skrip. Perubahan skrip untuk rujukan: tambah `generate_patterns` dalam `make_demo_ledger.py`, shot `patterns`, `DUR`/`TOTAL` = 37.4. Di Windows, jalankan `capture_shots.py` dari PowerShell (dari Git Bash, Edge headless hasilkan shot rosak).

## 2026-12-22 — Highlight Labour Market web app (branch `feature/labour-market-web-highlight`)

- Case study ditulis semula ikut versi web (labourmarket.brodynhq.com); Power BI jadi bahagian "Version 1". Screenshot baru di `assets/media/labour-market-*.png` (borang kosong, tiada data peribadi).
- Homepage: card Labour Market jadi `.card.feature` (2 lajur, depan sekali), mini-card hero pertama. Card "Vulnerability Research" dibuang (user setuju), jadi 7 projek; 2 + 6 slot kekalkan grid penuh pada 4 dan 2 lajur.
- Jangan klaim "auto-update harian" sampai larian berjadual dilihat di Actions projek Labour Market.
- Diuji: 1366, 800 dan 375px di preview lokal. Belum: telefon sebenar.

## 2026-12-15 — Tamat sesi

PR #24 (redesign), #25 (case study Financial Tracker + video + sitemap), #26 (buang nama peribadi) merged; `main` bersih dan sync. Tinggal tindakan user di Search Console dan keputusan rename repo/font (lihat Isu terbuka).

## 2026-12-15 — Buang nama peribadi dari website (branch `chore/remove-personal-name`, PR #26)

User: nama tak perlu disebut di website. Dibuang dari copy `index.html` (meta description, og, pill hero, About, Credentials, footer), footer halaman case study, README, CLAUDE.md, PROGRESS.md. Baki yang tak boleh diubah tanpa tindakan user: URL repo `hafizz-training-log` (link GitHub, perlu rename repo), dan nama dalam PDF sijil (sudah surname-redacted, nama pertama mungkin ada).

## 2026-12-15 — Halaman case study Financial Tracker + video demo (branch `feature/financial-tracker-case-study`)

Baca projek sumber (PROGRESS/CLAUDE, folder `video/`, README template awam). Video demo 33s (9:16, **data rekaan**: Demo Bank/Demo eWallet, semua frame disemak) sudah awam di repo template; salinan di sini di-encode semula 720p (2.5 MB, `assets/media/financial-tracker-demo.mp4`) + poster frame (`financial-tracker-poster.jpg`). Self-host sebab CSP `default-src 'self'`; `preload="none"` supaya tak makan data sebelum ditekan.

- `financial-tracker.html` baru (hero dua lajur dengan video dalam bingkai telefon, transkrip adegan `<details>`, masalah, cara kerja, halaman dashboard, keputusan reka bentuk, privasi & had). Semua fakta dari README awam; **tiada angka/data peribadi** (ledger, net worth, runway, nama bank sebenar tak disebut).
- Homepage: card Financial Tracker guna poster + butang utama "Watch the demo" (link GitHub template jadi pautan kedua); mini-card hero & footer ikut sama.
- `sitemap.xml`: `financial-tracker.html` ditambah atas permintaan user (index Google). Isu #4 (case study Financial Tracker) selesai.

## 2026-12-15 — Redesign "drafting sheet v2" (branch `redesign/drafting-sheet-v2`, PR #24 merged)

User bagi rujukan visual luar (case study SaaS: hero gelap bertitik, tajuk dua-tona, label mono bertanda ■, margin berhatch + garis panduan putus-putus, carta Gantt, pokok IA, meter tick, bracket sudut). Diterjemah ke BRODYN tanpa salin angka/klien rekaan.

- **Sistem:** `tokens.css`, `base.css`, `site.css` ditulis semula. Palet: Light #FFF/#E6EAF2/#C6D0E2, Dark #2E3A52/#0D111A, teal #2DD4BF (fill sahaja, tak pernah teks atas terang). Contrast diukur: body 11.4, muted 7.1, dim 5.7 (4.7 atas paper-2), on-dark muted 9.0. Font kekal system stack (CSP `font-src 'self'`, tiada build step). Tekstur halftone = CSS radial-gradient + mask.
- **Layout:** header & hero gelap (tajuk dua-tona, tetingkap "Selected work" 3 mini-card menindih ke bawah); Workflow jadi tangga 5 langkah (ganti senarai 5 lajur); Selected work grid 4-lajur (8 card = genap 4/2/1, **isu slot kosong grid selesai**) + papan status meter tick (4 live/in use/published, 3 in development, 1 summary only, dikira dari card sebenar); Services jadi pokok (akar BRODYN → 6 lajur, skop kini nampak terus, `<details>` dibuang); Skills 2×2 bracket sudut; Credentials senarai terbuka; Contact band gelap.
- **Copy:** fakta/link/PDF/id dikekalkan; heading ditulis semula ikut no-ai-slop (dua-tona: ayat pertama jelas, sambungan dim). Penerangan 5 langkah workflow diambil dari skop servis sedia ada, tiada klaim baru. Tiada FAQ/testimoni/logo/metrik rekaan ditambah (rujukan ada, BRODYN tiada bahan sebenar).
- **Halaman case study:** markup ditulis semula guna sistem sama, semua teks asal kekal.
- **Semak:** 1440 / 820 / 375 tiada overflow mendatar, tiada ralat console. Header sticky hanya >=62rem (mobile static supaya tak makan skrin).
- Nama laman rujukan tak disebut di mana-mana (peraturan tetap).

## 2026-12-03 — Tamat sesi (ketiga)

PR #22 (buang nama syarikat) & #23 (demo Dreeve) merged. User diberi panduan Cloudflare Access untuk `metrain.brodynhq.com` (belum dilaksana, setting Cloudflare user). Tiada kerja belum-commit.

## 2026-12-03 — Training Log: link tukar ke demo rasmi Dreeve (PR #23)

Dashboard sendiri jalan di PC user (Docker + Cloudflare Tunnel), jadi mati bila PC ditutup dan juga papar data latihan peribadi. Butang & footer kini link ke demo rasmi `https://demo.dreeve.app/dashboard` (disahkan 200, sample data). Copy declare jelas: instance sendiri tak dilink awam, butang = demo rasmi Dreeve (bukan instance user). Link GitHub fork kekal. Subdomain `metrain.brodynhq.com` tak dibuang dari DNS/tunnel — itu setting Cloudflare user.

## 2026-12-03 — Tamat sesi (kedua)

PR #18-#22 merged; rutin tamat sesi: status/keputusan/isu terbuka dikemas kini, branch remote lapuk di-prune. Tiada kerja belum-commit.

## 2026-12-03 — Buang butiran pengenalan dari card projek perniagaan persendirian (PR #22)

User: card tersebut dedahkan butiran yang patut kekal private. Tajuk dan perihalan ditukar kepada yang generik. Peraturan tetap: lihat CLAUDE.md. Nota: teks lama masih ada dalam git history awam, tak ditulis semula.

## 2026-12-03 — Hero kanan: kad data Labour Market → 3 mini-card projek (PR #21)

User rasa kad statistik Labour Market (hero kanan) kurang menarik: duplikat dengan portfolio & terlalu sempit untuk hero. Pilih idea #2: panel navy kekal, isi baru "Built, shipped, explained." dengan 3 mini-card yang link ke bukti sebenar — Financial Tracker (template public GitHub), Labour Market (case study), MeBooks (app live). Training Log & BMS tak dipakai: Training Log papar data peribadi, BMS tiada demo. Tiada JS (CSP `script-src 'none'`). CSS lama kad data (`.metrics/.bar/.legend` dll) dibuang. Verified desktop 1440 & mobile 375, tiada overflow. Nota: pelayar boleh cache `site.css` lama — hard reload bila preview.

## 2026-12-03 — Tambah projek "Local-First Financial Tracker" ke Selected work (PR #20)

Projek sumber: folder projek lokal Financial tracker (repo private, **data kewangan peribadi sebenar**). Card di depan (terbaru dulu), link **hanya** ke template public `brodyn-dev/financial-tracker-template` (sanitised, demo data, MIT). Repo private tak di-link; tiada screenshot dashboard sebenar, tiada angka/IC/TIN/majikan. Copy declare jelas: versi kerja tak public, data kekal local, workflow direka untuk Claude Code. Footer 'Selected projects' pun ditambah.

Nota: 8 card = 2-lajur genap, tapi 3-lajur desktop tinggal 1 slot kosong baris akhir (sama isu lama). Belum dibaiki; 9 card akan genap.

## 2026-12-03 — Tambah LICENSE "All rights reserved" (pilihan A)

User pilih lesen proprietari (bukan MIT) sebab kandungan repo peribadi (sijil, screenshot dashboard, copy). Fail `LICENSE` ditambah, README & CLAUDE.md rujuk dia. Privacy emel GitHub dah diset user.

## 2026-12-03 — Kemas repo untuk paparan public (branch `chore/tidy-public-repo`)

User putuskan kekal repo **public** (Pages free perlukan public; HTML site memang boleh dilihat sesiapa). Semak keselamatan: tiada secret/PII dalam fail atau history, secret scanning ON, branch protection `main` dihidupkan (PR required, 0 approval, admin bypass). Kemas: README ditulis semula (draf lama rujuk branch/workflow yang dah tak wujud), `.claude/launch.json` di-untrack + gitignore, topics & homepage repo diset. Belum: privacy emel GitHub (setting akaun user).

## 2026-12-03 — Tamat sesi: kemas CLAUDE.md & PROGRESS.md

Tambah Status/Keputusan/Isu terbuka di atas PROGRESS.md; CLAUDE.md dikemas (peta fail tokens/base, `theme-monochrome.css` tak linked, peraturan visual PR/grid/rahsia rujukan). Tiada perubahan kod.

## 2026-11-25 — Fix spacing section About + susun semula Selected work (PR #16, #17 merged)

User tanya kenapa perenggan dalam "The person behind Brodyn" (section About) tak justify dan nampak bersambung/kurang jelas. Punca: `p{margin:0}` reset global dalam `base.css` + `.about p{margin-top:0}` buang semua jarak vertical antara perenggan — bukan sebab justify tiada. Keputusan: **tak** justify (risiko word-spacing tak sekata/"rivers" pada lajur sempit ~500px, terutama tanpa `hyphens:auto`), sebaliknya tambah `margin-bottom:var(--space-md)` kat `.about p` untuk pisahkan perenggan dengan jelas. Branch `fix/about-paragraph-spacing`, PR #16.

User perasan juga Personal Training Log Dashboard (addition paling latest ke portfolio, lihat entri bawah) tersilap letak kat posisi kedua dalam Selected work, patutnya pertama (card terbaru di depan). Card & footer link disusun semula — Personal Training Log Dashboard kini pertama, mendahului MeBooks Reading Tracker. Branch `portfolio/reorder-latest-first`, PR #17.

Kedua-dua PR di-merge terus (`gh pr merge --merge --delete-branch`), local `main` disync (fast-forward ke `d90b2f3`), branch kerja dipadam (local + remote). Live site (`brodynhq.com`) diperiksa — respond 200 OK lepas merge.

## 2026-11-25 — Tambah projek "Personal Training Log Dashboard" ke Selected work

User tanya boleh tambah showcase projek GitHub terbaru dia dalam portfolio. Dicari guna `gh repo list brodyn-dev` — jumpa `hafizz-training-log` (public). Check `gh api repos/.../commits` dan repo metadata dulu sebelum tulis apa-apa copy: repo ni **fork** dari `dreeveapp/dreeve` (projek open-source self-hosted fitness dashboard, dulu nama "Statistics for Strava"), **bukan** app yang dibina dari kosong oleh user. Kerja sebenar user: deploy Docker + Cloudflare Tunnel (`metrain.brodynhq.com`), import backlog Strava (876 aktiviti), retheme penuh (warna moss, font, logo), beberapa bug fix UI (theme toggle sync, OG image dashboard, table width widget).

**Keputusan (confirm dengan user guna AskUserQuestion):** (1) link live dashboard terus (`https://metrain.brodynhq.com`) dalam card, walaupun dashboard tu papar data fitness peribadi sebenar (nama, rupa lokasi lari/basikal) — user dah confirm ok; (2) copy explicitly declare ia "self-hosted & customized open-source app", bukan claim "built from scratch" — supaya jujur, sebab semua card lain dalam Selected work describe app yang dibina sendiri (React/Power BI/dsb).

Card baru letak dalam `index.html` (lepas MeBooks Reading Tracker), guna pattern sedia ada (tech tags, `<details>` overview, status, `.actions` dengan button + project-link macam card Malaysia Labour Market Intelligence). Link GitHub pun ditambah (`https://github.com/brodyn-dev/hafizz-training-log`). Footer "Selected projects" list pun ditambah entry sama untuk konsisten dengan projek live lain. Verified kat browser (local `static-preview` server, sebab file:// terus tak load CSS betul dalam preview pane).

Branch `portfolio/add-training-log-dashboard`, PR #15, user confirm merge terus (`gh pr merge --merge`, commit `8615590`) — site live brodynhq.com kini ada card ni. Local `main` disync (fast-forward), branch kerja dipadam (local + remote) lepas merge.

## 2026-11-25 — Tukar Blueprint ke sheet "whiteprint" (PR #14 merged) — site kini terang semula

User rasa tema "cyanotype" (dark, round sebelum ni) terlalu berat/"ringan kepala", dan tanya sama ada ni memang betul ikut skill Hallmark. Check punca: tema Blueprint sendiri ada **3 sheet variant** dalam dokumentasi dia (cyanotype/dark, whiteprint/light, brownline/sepia) — fork guna default (cyanotype) je tanpa declare pilihan lain ada. Bukan salah skill, salah pilihan variant.

Tukar ke **whiteprint**: kekal semua ciri Blueprint (radius 0, keyline bukan shadow, uppercase drafted type), tapi page jadi terang. Dua "band" gelap (hero data card + contact band) dikekalkan sebagai aksen — pattern yang sama macam design round pertama (sebelum Blueprint).

**Bug dijumpai & dibaiki sekali (bukan sekadar swap token):** beberapa heading dalam band gelap guna token yang jadi gelap lepas swap (nyaris tak nampak, gelap-atas-gelap) — dibetulkan. Hover nav link "mati" sebab accent token = ink token (same value) — accent kini warna biru lebih tegas, berbeza dari ink. Contrast diukur betul (canvas sRGB, bukan andaian): body ~5.1:1, heading ~10.6:1, aksen ~5.7:1 — semua lepas AA.

Branch `restyle/whiteprint-sheet`, PR #14, merged ke `main` (`1049ad0`). Nota: push direct ke main kali ni **di-block** oleh auto-mode classifier (perubahan visual besar) — kena guna branch+PR walaupun ni "pembetulan" kepada restyle yang baru je di-merge.

## 2026-11-25 — Restyle tema warna (PR #13 merged) — site kini "Blueprint" dark theme

User rasa tema navy/blue-on-white (dari redesign awal) generic/tak ada vibe. Jalankan Hallmark **restyle** depth (bukan full redesign — layout/content kekal, cuma sistem visual berubah): deal 3 tema, pilih **Blueprint** — seluruh page dark navy sheet, putih sebagai satu-satunya aksen/ink, radius 0, takde shadow, card guna keyline nipis. Masih ada benang biru ke identity lama, tapi jauh lebih distinctive.

Contrast diukur betul guna canvas-based sRGB conversion dalam browser (bukan andaian): body text ~6.2:1, heading ~10.5:1, button ~11.3:1 — semua lepas AA, kebanyakan lepas AAA. Semua fix alignment sesi ni (card divider, grid gap kosong, about/contact centering) di-reverify kat 1600px & mobile, semua masih hold.

Branch `restyle/theme-refresh`, PR #13, merged ke `main` (fast-forward, `e7dbd2d`). Site live brodynhq.com kini guna tema Blueprint ni.

## 2026-11-25 — Isu sama jumpa di "Selected work" grid, dah dibaiki

User jumpa isu sama (slot kosong) di section "Selected work": card terakhir (Malaysia Labour Market Intelligence) di-set `grid-column:1/-1` (full-width, side-by-side image+text) semasa redesign — ini BUKAN dari CSS asal, memang diperkenalkan semasa redesign sebagai "featured card" style. 6 project card dalam grid 3-lajur: 2 card biasa tak boleh share baris dengan satu card full-width, so dia terpaksa jatuh baris baru, tinggalkan slot kosong. Dibetulkan dengan kembalikan card tu jadi width biasa (gambar di atas, macam design asal sebelum redesign) — 6 card kini isi genap 2 baris × 3 lajur. Commit `814033c`.

**Patut saya dah check dari awal:** lepas fix grid pertama (services), saya patut terus check grid "Selected work" juga sebab guna struktur serupa (grid 3-lajur + card khas) — tak tunggu user jumpa sendiri.

## 2026-11-25 — Dua lagi pembetulan services grid (lepas user screenshot langsung)

User hantar screenshot live site: card "06 Web & App Development" jatuh ke baris baru bersendirian, tinggalkan slot kosong sebelah card "05" — sebab card terakhir (6 item, grid 3 lajur) di-set `grid-column:span 2` (ni dari CSS *asal*, sebelum redesign lagi — bukan baru diperkenalkan oleh redesign, tapi tetap kena baiki). 6 item memang boleh isi genap 2 baris × 3 lajur, jadi span 2 kolum tu dibuang terus (card 06 jadi width biasa macam yang lain). Commit `b89171e`.

Pusingan sebelum ni (commit `e117913`) juga ada pembetulan tambahan: min-height kat tajuk+perenggan card (services & selected work) supaya jurang sebelum garis pemisah "Explore service scope"/"Read project overview" tak nampak pincang/tak sekata antara card dalam row yang sama.

**Pengajaran:** lepas setiap redesign/visual fix, kena check grid kat beberapa breakpoint lebar (bukan satu je) — isu "slot kosong" ni cuma nampak di desktop lebar (3-lajur), tak nampak di 2-lajur atau mobile.

## 2026-11-25 — Pembetulan alignment lepas redesign (merged terus ke main)

User complain lepas PR redesign di-merge: card "Selected work" & "Services" tak sejajar antara satu sama lain dalam row yang sama, perenggan "person behind Brodyn" nampak tak seimbang (heading pendek vs paragraf panjang), emel kat contact band senget ke kiri bawah button.

**Punca sebenar (disahkan secara visual + inspect computed style, bukan agak-agak):** grid/flex card guna `margin-top:auto` untuk tolak bahagian "toggle details" ke bawah card supaya sejajar — tapi height "unit yang ditolak" tu lain-lain antara card (satu card ada button extra, title/desc lain panjang), jadi garis pemisah jatuh di ketinggian berbeza walaupun card tinggi sama. About section pula sekadar top-aligned dalam grid 2 lajur yang sangat tak seimbang (heading pendek vs 4 perenggan).

**Pembetulan (`assets/site.css`):** services grid guna pattern flex+margin-top:auto yang sama macam project cards; project card yang takde button extra reserve ketinggian button tu (placeholder `::after`) supaya semua card dalam row sejajar; `.about` guna `align-items:center`; emel contact guna `align-items:center` (dulu `flex-start`). Verified desktop (1440px) + mobile (375px) sebelum push. Commit `aff5c37`, push terus ke `main` (bukan perubahan besar, patch alignment je).

## 2026-11-25 — Redesign susunan/layout homepage, branch `redesign/homepage-layout-refresh`, PR #11

User minta redesign susunan/layout `index.html` (reference luar sebagai arahan visual), tanpa ubah content BRODYN sedia ada. Dibuat guna skill Hallmark (`redesign` mode, full depth) + `no-ai-slop` untuk ayat yang terpaksa ditulis semula. Kerja berat (baca reference, sloplint) di-delegate ke subagent fork; hasil disemak manual (baca diff penuh, browser screenshot setiap section, desktop+mobile).

**Branch:** `redesign/homepage-layout-refresh`, pushed, PR #11 dibuka ke `main`, Auto-fix dihidupkan. Fail diubah: `index.html`, `assets/site.css` (edit); `assets/tokens.css`, `assets/base.css` (baru, design tokens Hallmark); `malaysia-labour-market.html` (patch kecil — unlink stylesheet + footer class, tak redesign penuh sebab share stylesheet/nav dengan index).

**Keputusan besar yang dah confirm dengan user:** `assets/theme-monochrome.css` (yang sebenarnya menang cascade dan buat seluruh live site nampak dark/monochrome penuh — bukan navy/blue macam dieskripsi dalam CLAUDE.md asal) **di-unlink** daripada kedua-dua HTML. Lepas unlink, site jadi light-theme dengan navy/blue + hero/contact card gelap, padan dengan "navy/blue identity" yang CLAUDE.md sebut. Fail `theme-monochrome.css` sendiri tak dipadam, cuma tak linked lagi. User dah confirm teruskan dengan versi light ni. **Nota:** PR belum merge lagi — site live (brodynhq.com) masih tunjuk versi lama sampai PR tu merge ke `main`.

**Content/wiring:** semua fakta, link, id, `<details>`, credential PDF, projek, dsb. dikekalkan (diverify manual line-by-line dalam diff). Satu drop yang fork tak declare secara eksplisit dah dibetulkan semula: label kata kerja workflow (Collect/Organise/Connect/Understand/Act) hilang semasa redesign — ditambah balik dengan class `.workflow-verb` (bukan tracked-caps, ikut Hallmark Floor rule). Dropped (minor, by design): attribution "Genoflow UI Kit Monochrome CC BY 4.0" dalam footer (sebab stylesheet tu dah tak dipakai); nama pendek/codename project card (contoh "MeBooks · Reading") — info kategori (Live web app, dsb.) masih ada di tempat lain.

**Takde FAQ/testimonial/logo klien ditambah** — reference tu ada, BRODYN takde bahan sebenar untuk itu, jadi deliberately diskip (tak fabricate).

**Nota kerahsiaan:** jangan sebut nama laman yang dijadikan rujukan visual dalam mana-mana commit message, PR, atau dokumentasi projek ni — susunan/layout boleh diguna sebagai inspirasi, tapi sumber tak didedahkan di mana-mana tempat awam/repo.

## 2026-11-24 — Plan: rename folder root ke "Web Page Brodyn"

User nak rename folder root dari `Web Page` ke `Web Page Brodyn` (sebab nama tak jelas, risiko keliru/lupa dengan folder lain). Rename kena buat **luar sesi Claude Code** (File Explorer atau PowerShell `Rename-Item`), sebab sesi yang tengah jalan lock path lama.

**Confirmed selamat:** rename folder lokal tak jejas apa-apa — GitHub remote (`brodyn-dev/brodyn-dev.github.io`) connect melalui `.git` dalam folder tu sendiri (bukan ikut path/nama di PC), website brodynhq.com disajikan dari GitHub Pages (cloud), tak kisah pun lokasi fail lokal. OneDrive sync pun handle rename sebagai rename biasa, bukan padam+create.

**Status sebelum rename (snapshot):** git clean, branch `main`, 100% sync dengan `origin/main`. `CLAUDE.md`, `PROGRESS.md`, `.gitignore` sudah dicommit local (tak push) sebagai backup tambahan.

**Lepas rename, kat chat/session baru:** buka terus folder `Web Page Brodyn` (bukan `Web Page`) — nama lain je, repo & history semua sama. Chat baru akan baca `CLAUDE.md` → `PROGRESS.md` ni automatik, tak payah ulang context.

## 2026-11-24 — Susun semula struktur folder (retrofit)

**Keadaan sebelum ni:** Folder root ni ("Web Page") bercampur — ada 2 fail zip, 2 folder hasil extract zip tu (satu extract ada nested folder dan `.git` dia sendiri yang connect ke GitHub repo sebenar `brodyn-dev/brodyn-dev.github.io`), dan satu `index.html` draf lama kat root. Root sendiri ada `.git` tapi kosong (0 commit) — bukan repo sebenar.

**Apa yang dibuat:**
- Confirm nested repo (dalam folder extract terbaru) tu memang clone sebenar GitHub repo `brodyn-dev/brodyn-dev.github.io` — ada full history (PR #1–#10), semua branch dah merge ke `main`, dan `main` tu yang live kat brodynhq.com (takde GitHub Actions, Pages serve terus dari `main`).
- Checkout & sync nested repo ke `main`, confirm clean & up-to-date dengan `origin/main`.
- Padam `.git` kosong kat root (0 commit, selamat padam).
- Pindah fail-fail draf/zip lama (`Brodyn-Website-Update.zip`, `Brodyn-Website-Update/`, `brodyn-dev.github.io-update-business-intelligence-digital-solutions.zip`, `index.html` lama) ke `_old-drafts/` — tak dipadam terus, just archive, dan tambah kat `.gitignore`.
- Pindah semua isi repo sebenar (dari nested folder) naik ke root `Web Page`, padam wrapper folder kosong.
- Tambah `.gitignore` (exclude `_old-drafts/`), `CLAUDE.md`, dan `PROGRESS.md` ni.

**Hasil:** Root folder `Web Page` sekarang IALAH clone git repo sebenar `brodyn-dev/brodyn-dev.github.io`, branch `main`, clean, 100% sync dengan GitHub — tak perlu push/pull apa-apa, website brodynhq.com tak terjejas langsung sebab tak ada apa yang diubah kat remote, cuma reorganize fail lokal.

**Belum settle / nota untuk lepas ni:**
- `_old-drafts/` dah dipadam terus (user confirm). Draf/zip lama tu dah tak ada kat disk — tapi content asalnya (sebelum "October 2026 strategic update") masih boleh retrieve dari git history repo ni kalau perlu.
- Folder root masih bernama "Web Page" — kalau nak rename supaya lagi jelas (contoh "brodynhq"), kena buat luar sesi ni (rename folder semasa sesi tengah jalan dalam folder tu boleh pecahkan tool).
- Dah verify brodynhq.com live dan content match 100% dengan fail lokal (`index.html` dalam root) — site tak terjejas langsung oleh reorg ni.
