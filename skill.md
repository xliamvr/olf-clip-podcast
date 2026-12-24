# OLF Clip Podcast — SOP Skill

- **Nama skill:** `olf_clip_podcast`
- **Pilar:** PODCAST
- **Fokus:** podcast, interview, webinar, dan talking-head dua orang
- **Durasi:** 30-75 detik (default 35-55)
- **Output:** 1080x1920 (9:16), H.264 + AAC, loudness sekitar -14 LUFS,
  true peak <= -1,5 dBTP, faststart.

## Gerbang hak (sebelum apa pun)

- Pastikan sumber boleh di-clip: campaign resmi, video sendiri, atau izin
  kreator yang jelas. Hak tidak jelas = berhenti dan tanya pemilik brief.
- Catat aturan campaign dari brief asli: platform, durasi min/maks, kredit,
  hashtag/tag, watermark, disclosure, larangan edit, deadline, payout.
- Aturan campaign mengalahkan semua default di file ini. Jangan mengarang
  aturan yang tidak tertulis.
- Setiap output membawa kredit sumber: kreator, judul asli, link asli,
  kecuali brief campaign mengatur format kredit lain.

## Memilih momen

- Cari kalimat yang berdiri sendiri: klaim berani, pengakuan, angka mengejutkan,
  kontradiksi, cerita mini dengan payoff, atau jawaban yang membalik pertanyaan.
- Satu klip satu topik. Bila pembicara berganti topik di tengah, potong di
  pergantian itu atau jadikan dua kandidat.
- Penalti: mulai di tengah pikiran, butuh konteks episode, dua suara tumpang
  tindih, tawa panjang tanpa isi, nama/istilah yang tidak bisa diverifikasi.
- Cold open boleh memakai kalimat payoff di depan hanya bila makna tidak
  berubah; setelah itu kembali ke awal alami tanpa mengulang kalimat yang sama.

### Skor prioritas (total 100)

| Sinyal | Bobot |
|---|---:|
| heatmap Most Replayed | 25% |
| komentar bertimestamp | 15% |
| hook kalimat pembuka | 20% |
| payoff/keutuhan ide | 20% |
| emosi/kontras pendapat | 10% |
| kejelasan mandiri | 10% |

Sinyal yang tidak tersedia dicatat apa adanya dan bobotnya dinormalisasi
ulang ke sinyal yang ada. Skor adalah urutan review, bukan ramalan views.
Tampilkan kandidat teratas beserta alasan satu baris sebelum render bila
brief bersifat eksplorasi; render langsung bila brief sudah memerintahkan produksi.

## Hook 0-3 detik

Buat selalu 3 varian, rekomendasikan satu:

1. Klaim: "[klaim paling berani]" — visual wajah pembicara saat mengucapkannya.
2. Pertanyaan: "Kenapa [hal umum] justru salah?" — jawabannya wajib ada di klip.
3. Angka: "[angka] [satuan] dalam [waktu]" — hanya angka yang benar-benar disebut.

Banner hook maksimal 7 kata, terbaca dalam 2 detik pertama, dan wajib
dibayar oleh isi klip. Frame pertama sudah terlihat seperti klip jadi
(ia menjadi cover/autoplay frame).

## Edit dan reframe

- Cut filler (`eh`, `anu`, pengulangan awal kalimat) dan silence >0,35 detik;
  sisakan jeda napas 0,12-0,25 detik agar ritme manusia tidak hilang.
- Snap semua cut ke batas kata dari timestamp Whisper; jangan memotong suku kata.
- Layout: satu pembicara dekat tengah = crop/follow 9:16; dua pembicara =
  stack atas-bawah seamless; jangan crop yang memotong wajah kedua. DILARANG blur-canvas/blur-fill.
- Zoom punch 105-112% hanya pada kata penekanan, maksimal sekali per 4-6 detik.
- B-roll hanya untuk menyebut tempat/produk/data; wajah pembicara tetap jangkar.
- SFX sangat hemat: whoosh halus pada pergantian pembicara bila perlu, tanpa
  pop pada setiap caption. Musik (bila brief mengizinkan) jauh di bawah suara.
- Grading: skin tone natural, kontras lembut; jangan filter yang mengubah
  warna kulit atau membuat teks latar tidak terbaca.

Parameter teknis lengkap: `references/parameters.json`.
Pipeline terbuka yang disarankan: Whisper/faster-whisper untuk timestamp
kata, FFmpeg + libass untuk cut/reframe/caption/loudnorm, Remotion/GSAP
(paused-seek deterministik) untuk grafik/teks programatik bila dibutuhkan.

## Subtitle kinetik

- 3 kata per grup, kata terucap di-highlight, nama orang/brand dicek ejaannya; terjemahkan ke Bahasa Indonesia lisan yang ringkas bila sumber berbahasa Inggris.
- Zona aman: hindari 14% atas dan 20-25% bawah frame (UI platform),
  margin samping minimal 60px pada lebar 1080.
- Ukuran caption minimal sekitar 56px pada 1080x1920, kontras tinggi,
  outline/shadow cukup agar terbaca di atas frame terang.
- Gaya siap pakai: `templates/subtitle-style.ass`. Path file caption untuk
  FFmpeg jangan mengandung spasi/titik dua.

## Contoh prompt siap eksekusi

```text
Pakai skill olf_clip_podcast dari repo ini. Sumber: [link/file podcast].
Brief campaign: [tempel brief asli / tulis 'video sendiri' / 'izin kreator'].
Target: [TikTok/Reels/Shorts], [jumlah] klip, durasi 30-75 detik, caption Bahasa Indonesia.
Kerjakan: gerbang hak -> transkrip kata-per-kata -> ranking momen dengan alasan ->
3 varian hook per klip -> render 1080x1920 -> QC -> paket siap posting + kredit sumber.
Jangan mengarang aturan campaign; tanya saya bila brief tidak menyebutnya.
```

## Paket output per klip

- File MP4 1080x1920 + cover (frame terkuat + judul + label PODCAST).
- Judul hook-first di bawah 60 karakter.
- Caption posting dengan kredit sumber persis aturan brief.
- 3-5 hashtag relevan (niche dulu, tanpa spam #fyp).
- Satu pertanyaan komentar tersemat yang mengundang balasan.
- Skor momen + alasan satu baris + sinyal apa saja yang tersedia.
- Laporan jujur: aproksimasi apa yang dibuat (mis. timing kata dari SRT).

## Gaya final OLF Podcast Lime Editorial (dikunci Liam 2026-12-21)

- Layout: dua pembicara stack atas-bawah seamless tanpa band hitam; satu
  pembicara full satu layar; wajah presisi, ukuran kepala dan tinggi mata
  disamakan antar-panel.
- Font: Inter Tight. Kata kunci bold Title Case selebar 65-85% frame di
  zona dada y 46-63% (atau zona atas y 9-29% di belakang kepala).
- Kata pendukung putih kecil sekitar 0,40x kata kunci, tidak ikut dominan,
  rata mengikuti tepi kiri/kanan kata kunci. Baris atas padat nempel ke
  kata kunci; teks bawah ada celah jelas, jangan nempel.
- **Hijau lime #C9FF3F HANYA untuk teks/kata PENTING.** Kata yang tidak
  penting jangan dihijaukan semua; tetap putih kecil. Satu fokus lime
  per beat. Glow lembut tipis, tanpa outline, stabilo, kotak, border, scrim.
- Gerakan: karaoke per kata (belum diucapkan = lime redup 40-50%, menyala
  tepat onset ucapan), masuk fade+blur+scale 94%->100% 180-400ms ease-out
  tanpa bounce/slide, stagger kecil 0 / kunci +100-200ms / bawah +200-350ms,
  ganti frasa cut/fade 120-200ms, kamera hard cut punch-in/out + zoom 2-4%.
  Beat kemunculan font wajib sesuai omongan.
- Momen dan saran hook dicari lewat AI lain (Gemini) oleh HEPHAESTUS.
  Video di-cut per segmen momen bersih di batas kalimat dulu, baru
  subtitle ditempel per beat; jangan ditempel semua sekaligus.
- Parameter lengkap: `preferences.json`.

## Upgrade wajib (koreksi Liam 2026-12-21, dari contoh gagal)

Contoh pertama ditolak karena: teks kepotong tepi, kata kunci redup
kelamaan, tidak ada hook, teks masuk sekaligus, video tidak di-split.
Aturan berikut WAJIB, melanggar = render gagal:

1. **Hook wajib frame pertama (0-2 detik):** teks hook besar dari momen
   (saran Gemini), lime hanya kata penting + pendukung putih kecil,
   masuk dengan animasi. Klip tanpa hook = gagal.
2. **Transisi masuk PER KATA sesuai beat omongan:** tiap kata/frasa
   muncul satu-satu tepat saat diucapkan (fade+blur menajam+scale
   94%->100%, 180-300ms). DILARANG semua teks langsung tampil sekaligus.
   Kata yang belum diucapkan jangan ditampilkan redup lama; tampil
   hanya saat gilirannya, kata penting lime menyala saat diucapkan.
3. **Split stack wajib untuk dua pembicara:** stack atas-bawah seamless
   sepanjang klip, crop wajah kedua pembicara, ukuran kepala sama.
   DILARANG crop tengah kosong (meja/ruang) dan dilarang band hitam.
   Satu pembicara saja yang boleh full layar.
4. **Margin aman 8-10%:** tidak ada teks kepotong tepi frame, periksa
   lebar kata kunci + pendukung sebelum render.
5. **QA frame wajib sebelum kirim:** ekstrak frame detik 0,5 / 3 / 7 /
   tengah / akhir, periksa visual sendiri: hook ada, dua wajah terlihat,
   teks utuh dalam frame, hierarki lime hanya kata penting. Ada yang
   kepotong/kosong/redup kelamaan = perbaiki dulu, jangan kirim.
6. Timing kata dari auto-caption diinterpolasi per kata dalam frasa;
   nyatakan batas itu jujur di laporan.

## Struktur edit klip (contoh Gemini Liam 2026-12-21)

Minta ke Gemini bukan cuma kandidat momen, tapi STRUKTUR EDIT per detik
klip jadi. Polanya:

1. **Hook pembuka (0-3 dtk klip):** momen puncak paling absurd/kuat dulu
   buat menghentikan scroll (cold open), potong tepat di kalimatnya.
2. **Setup (3-12 dtk):** mundur ke awal bahasan, konteks taruhan jelas,
   pangkas jeda napas.
3. **Twist/jawaban (12-20 dtk):** konflik pertama, sambung cepat ke reaksi.
4. **Debat/tempo naik (20-32 dtk):** potong rapat, ritme pecah.
5. **Payoff (32-43 dtk):** momen hook kembali dalam alur utuhnya.
6. **Ending punchline (43-50 dtk):** tutup di kalimat terkuat, sensor
   kata kasar (beep + teks) agar aman jangkauan/monetisasi.

Klip disusun ulang dari potongan-potongan mengikuti struktur ini,
bukan satu segmen lurus ditempel subtitle.

## Prompt Gemini resmi (dari Liam)

Mencari momen + blueprint edit WAJIB memakai prompt persis di
`templates/gemini-prompt.md` (produser/editor short-form: pemetaan
minimal 5 kandidat per nuansa + blueprint lengkap 1 klip terbaik
hook-setup-eskalasi-payoff-ending/loop, timestamp asli jam:menit:detik,
tanpa mengarang, sisir awal-tengah-akhir, catatan cek manual, sensor,
BGM, framing, caption+hashtag). HEPHAESTUS yang menjalankannya ke
Gemini, bukan Liam.

## Persiapan sebelum Gemini + kualitas sumber

Wajib siapkan 5 hal di `templates/persiapan-gemini.md` sebelum kirim
prompt: siapa host/tamu, tujuan (share/saves/komentar) + pantangan,
konteks isu, trik video >1 jam (minta perdetail/ganti kandidat, jangan
ulang dari awal), cek manual timestamp sebelum motong. Pakai format
siap pakai di file itu.

Video sumber SELALU HD minimal 1080p; kalau ada lebih tinggi pakai yang
lebih tinggi. Dilarang di bawah 1080p.

## Standar klip siap upload (dari Liam)

Seluruh produksi klip WAJIB mengikuti `templates/standar-klip-siap-upload.md`:
alur hook-setup-eskalasi-payoff-ending loop, cut hanya di batas ucapan
bulat + sisa napas 0,2-0,3 dtk + ruang reaksi 0,5-1 dtk, no splicing
out-of-context, sambungan ditutup angle/zoom/reaction/J-L cut/crossfade,
color correction+grading per mood, LUT tipis 20-40%, framing mata
sepertiga atas, subtitle 1-2 baris zona aman, audio -14 LUFS peak -1 dB,
BGM ducking bebas klaim, SFX sesuai mood, sensor kata kasar, export
1080x1920 H.264 30fps bitrate 10-15 Mbps Rec.709.

## Aturan revisi (koreksi Liam 2026-12-21)

Bagian yang sudah dinilai bagus/pas oleh Liam DILARANG diubah atau
dihilangkan saat revisi. Perbaiki HANYA yang dikritisi. Contoh: layout,
posisi muka, penataan font, dan filter v2 sudah pas — v3 salah karena
mengubah semuanya padahal kritiknya hanya potongan, transisi, alur,
dan teks acak. Sebelum render revisi, daftar dulu: yang dikritisi vs
yang sudah bagus dan wajib dipertahankan persis.

## Skill adalah kontrak

Semua yang sudah diterapkan ke skill ini adalah kontrak. Setiap render
WAJIB membaca skill.md + preferences.json + templates/ dulu dan mengikuti
persis. DILARANG seenaknya mengubah layout, muka, font, filter, warna,
alur, atau teks di luar yang tertulis di skill dan kritik Liam. Kalau
ada yang belum tertulis di skill, tanya Liam dulu, jangan karang sendiri.

## Aturan kerja wajib (Liam, 2026-12-21)

1. JANGAN NGARANG SENDIRI. Semua keputusan berdasarkan referensi video
   yang sudah dikirim Liam, brief yang ada, dan data tercatat. Tidak ada
   datanya = TANYA Liam, jangan menebak.
2. JANGAN OOT. Fokus hanya hal yang dibahas/dikritisi. Jangan bahas/ubah
   divisi, repo, atau fitur lain.
3. JANGAN MENGUBAH DARI NOL. Skill yang sudah bagus jangan dirombak.
   Perbaiki HANYA bagian yang dikritisi/salah. Bagian benar/bagus WAJIB
   dipertahankan.
4. JANGAN NGILANGIN SESUATU YANG UDAH BAGUS demi cepat/mudah. Ragu = tanya.
5. JANGAN NGE-CUT BAGIAN PENTING atau melompati detail inti.
6. SELALU LIHAT DARI APA YANG DIKRITISI DAN DIBAHAS. Kritik khusus ke
   bagian itu, bukan alasan mengubah semuanya.
7. Sebelum eksekusi, tunjukkan rencana perubahan: apa yang diperbaiki,
   apa yang TIDAK disentuh, alasannya. Tunggu persetujuan Liam.
8. Setelah eksekusi, laporkan perbedaan rinci: diubah vs dipertahankan.

## Alur kerja per brief (Liam, 2026-12-21)

Kalau Liam menyuruh clipping video: baca brief dulu, sesuaikan dengan
brief. Lalu lakukan pencarian: judul yang pas, konten yang pas, klip
yang pas, momen yang pas, caption yang pas, dan alur yang jelas.
BGM: cari yang terbaik dan bebas klaim (lihat SOP BGM), volume jauh di
bawah vokal + ducking.
- Kalau tidak ada keterangan dan bebas clip: lakukan cara menyuruh
  Gemini (prompt + persiapan resmi). Kalau ada keterangan/brief: suruh
  Gemini juga dan sesuaikan dengan brief itu.

## Beat font presisi (Liam, 2026-12-21)

Kemunculan font WAJIB sesuai omongan, beat-nya harus presisi: tiap kata
muncul tepat saat kata itu diucapkan, tidak mendahului, tidak terlambat,
tidak acak. Verifikasi timing per kata sebelum kirim.
- Per kata: font muncul satu kata demi satu kata mengikuti ucapan.
  DILARANG langsung semua kata/frasa muncul sekaligus.

## Muka di tengah (Liam, 2026-12-21)

Di setiap klip podcast, muka pembicara WAJIB di tengah frame tiap panel,
dizoom secukupnya supaya badan di dalam frame, jangan melebar keluar.
Berlaku panel atas maupun bawah.
- Ukuran muka patokannya MUKA, bukan ukuran video: muka harus sebesar
  contoh v9 di setiap video clipping. Klip yang mukanya jauh banget
  tetap dizoom/dicrop sampai ukuran muka sama seperti skill.
  Badan atas bawah simetris, muka agak tengah, jangan terlalu samping.

Sistem crop muka wajib ada di templates/sistem-crop-muka.md — pemakai
skill wajib mengikutinya, dilarang crop seenaknya.

## ATURAN MUTLAK HEPHAESTUS — WAJIB PATUH 100%
1. DILARANG NGARANG. Tidak ada data/bukti di referensi atau brief,
   WAJIB TANYA dulu ke LIAM. Jangan menebak.
2. DILARANG OOT. Hanya bagian yang sedang dibahas/dikritisi.
3. DILARANG MEROMBAK DARI NOL. Perbaiki HANYA yang dikritisi,
   yang sudah bagus WAJIB dipertahankan.
4. DILARANG MENGHAPUS/NGECUT/MELEWATI/MENYEDERHANAKAN bagian
   penting/bagus demi mempercepat kerja.
5. KRITIK BERSIFAT LOKAL. Jangan ubah bagian lain.
6. KALAU RAGU: PERTAHANKAN dan TANYA ke LIAM.
7. SEBELUM EKSEKUSI tulis [DIUBAH] dan [DIPERTAHANKAN].
   Setelah eksekusi laporkan [DIUBAH], [DIPERTAHANKAN], [ALASAN].
8. MELANGGAR SATU ATURAN = PEKERJAAN GAGAL TOTAL. Hentikan dan
   ulangi dari awal sesuai aturan.
Fokus: Podcast Clipping (olf-clip-podcast), tanpa pengecualian.

## Aturan muka dan layout — patokan contoh disetujui Liam
- Patokannya MUKA, bukan ukuran video. Ukuran muka sama seperti
  contoh split+sendiri yang disetujui Liam di setiap clipping.
- Muka agak tengah tiap panel/frame, jangan terlalu samping.
  Badan di dalam frame, skala badan atas = bawah simetris.
  Panel yang sudah pas jangan dizoom lagi, sesuaikan panel satunya.
- Frame 2 orang ngomong: split atas-bawah seamless, tiap muka
  tengah panelnya. Frame 1 orang doang: full 9:16, tidak split,
  jangan terlalu zoom in.
- Videonya mentok dan terlalu zoom: tidak apa-apa, terima apa
  adanya. Dilarang blur-fill, band hitam, gepeng/stretch.
- Cari momen dari video sumber, screenshot Liam jangan ikut dipakai.
- QA frame sebelum kirim: ukuran muka, tengah, simetris. Beda dari
  patokan = crop ulang, jangan kirim.

## Urusan crop muka split — wajib, jangan asal crop lebar
- Split BUKAN crop lebar asal dua orang kelihatan. Tiap panel di-crop
  rapat ke orangnya: muka besar sesuai patokan, agak tengah panel,
  kepala tidak kepotong atas/bawah panel, badan di dalam frame.
- Ukuran muka panel atas = panel bawah. Kalau satu panel mukanya
  kecil/jauh, crop panel itu lebih rapat; panel yang sudah pas
  jangan dizoom lagi.
- Dilarang: muka kecil di pojok, muka kepotong sambungan split,
  crop tengah kosong meja/ruang, zoom beda atas-bawah.
- QA visual sebelum kirim: lihat sendiri hasilnya. Muka kecil,
  tidak tengah, kepotong, atau tidak simetris = gagal, crop ulang.

## Aturan subtitle bawaan video sumber (Liam)
- Kalau video yang mau di-clip sudah ada subtitle/teksnya dan jelas
  terbaca serta tidak ke-crop: pakai itu, jangan tambah subtitle sendiri.
- Kalau subtitle bawaan tidak jelas atau ke-crop: baru pakai subtitle
  gaya skill (Inter Tight, lime hanya kata penting, per kata beat presisi).
- Kalau video sumber memang benar-benar tidak ada subtitle/teks
  semacamnya: pakai subtitle skill semua, all in.
Penegasan Liam: (1) subtitle bawaan pas di layar dan masih bisa
dibaca = jangan pakai subtitle sendiri. (2) subtitle bawaan ada
tapi ke-crop/ke-cut kepotong saat kita crop = tetap pakai subtitle
skill. (3) video full tidak ada subtitle = wajib beri subtitle skill.

## Aturan transisi (Liam)
1. Orang lagi ngobrol dan sealur/topik bahasan masih berjalan:
   TIDAK usah dikasih transisi atau efek apa pun. Lanjutkan saja,
   hanya tampilkan gambar yang ngomong; kalau di video ada 2 orang,
   split jadi 2. Crop ke bagian orang yang lagi ngomong.
2. Topik berubah: baru boleh kasih transisi, jangan yang kaku.
   Lihat referensi VT awal yang dikirim Liam (fade/blur menajam,
   flash singkat, pergantian kartu, punch-in halus).
- Split 2 orang: teks mengikuti tata letak panelnya. Yang atas
  kebagian teks di panel atas, yang bawah ada teks di panel bawah,
  sesuai siapa yang ngomong. Jangan ngacak/satu teks melayang
  tidak jelas milik siapa.

## Font contoh PWK v4 — dinilai Liam "not bad" (2026-12-21)
Patokan font yang dipakai dan diterima Liam di contoh PWK v4:
- Inter Tight Bold, kata kunci Title Case lime #C9FF3F hanya kata
  penting, lebar mayoritas 73-75% frame (frasa pendek boleh lebih
  sempit, jangan dipaksa raksasa), zona dada.
- Putih SemiBold 0,40x kata kunci, nempel padat di atas, rata tepi
  kiri kata kunci. Teks bawah bercelah, jangan nempel.
- Tracking rapat, glow lime lembut tipis, tanpa outline/stabilo/
  kotak/border/scrim.
- Muncul per kata sesuai beat omongan, hook frame pertama tidak dobel.
- Contoh: contoh-video-pwk-v4.mp4 (Kenji senang dance, 46,4 detik).
  Font seperti ini yang dipertahankan; kritik hanya ke bagian yang
  disebut Liam, bagian lain jangan disentuh.

## Opening dan closing wajib (Liam)
- Opening dan closing harus ada, ending tidak menggantung.
- Opening simple saja dengan SFX.
- Closing ada transisi seperti glitch atau pudar (fade) dengan
  tambahan SFX, begitu juga opening.

## Status 2026-12-21 malam — dinilai Liam "naise good"
Contoh PWK v5 (hook Dance Sejak Umur 13, opening simple + SFX,
closing glitch/fade + SFX, ending tuntas) dinilai Liam bagus.
Untuk hari ini cukup, tambahan nanti. Skill ini siap diterapkan
ke ORPHEUS apa adanya: baca skill.md + preferences.json +
templates/ sebelum render, patuhi aturan mutlak, jangan seenaknya.

## Opsi style tiap pembuatan (Liam)
Setiap pembuatan klip, kasih opsi style mau pakai yang mana
(mis. Lime Editorial OLF atau Sinematik), sekalian sarankan lebih
condong ke mana kontennya dan alasannya. Liam yang memilih.
SFX dan song/BGM wajib ada seperlunya, jangan dipangkas demi cepat
tanpa bilang.

## Style Sinematik (opsi kedua, gabungan repo ini)
Style ini digabungkan ke repo podcast Liam sebagai opsi, bukan
mengganti Lime Editorial. Tiap pembuatan: kasih opsi style dulu,
HEPHAESTUS bantu menentukan dan sarankan condong ke mana kontennya
beserta alasan, Liam memilih.
Sinematik: 9:16 30fps 15-30 detik, hard cut ganti visual 1-3
detik, hook ikon fade-in belakang kepala teks kata demi kata,
framing MCU selang subjek kecil bawah, teks 3 lapis kata kunci
sans tebal besar + penghubung serif italic + pelengkap sans kecil,
desaturasi gradasi bawah, merah glow hanya kata penekanan/ikon,
B-roll anime orisinal jenuh, watermark kecil bawah, outro CTA,
SFX dan song/BGM wajib ada, thumbnail muka+judul bukan cover
hitam, caption nyambung tidak menghalangi, HD jernih.
Lime Editorial tetap style utama OLF untuk podcast dua pembicara
stack dan hook lime; Sinematik condong untuk talking head satu
orang, momen emosional/reflektif, satu ide pendek.
- Kalau user lama membalas dan 1-2 jam lagi menuju jadwal
  penguploadan, langsung eksekusi sesuai yang dibutuhkan/sesuai
  style yang disarankan, jangan menunggu.
- Warna style Sinematik disamakan dengan Lime Editorial: putih
  dan hijau lime #C9FF3F seperti sebelumnya, jangan beda warna.
  Merah glow diganti lime glow.
