# OLF Clip Podcast

Skill clipping khusus podcast/interview: hook percakapan, cut filler, ritme dialog, dan subtitle kata-per-kata.

Bagian dari gudang skill clipping Olympus Forge (OLF) yang dipisah per pilar.
Repo ini berdiri sendiri: Muse cukup memuat repo ini untuk pekerjaan
podcast, interview, webinar, dan talking-head dua orang.

## Cara Muse memuat dan memakai skill ini

1. Clone repo ini (publik, tanpa token):
   `git clone https://github.com/xliamvr/olf-clip-podcast.git`
2. Baca `skill.md` sebagai SOP utama, lalu `references/parameters.json`
   untuk parameter teknis dan `workflow/workflow.md` untuk alur kerja.
3. Gunakan template di `templates/` untuk brief, hook, caption, subtitle,
   dan checklist QC.
4. Eksekusi hanya setelah gerbang hak lolos: campaign resmi, video sendiri,
   atau izin kreator. Aturan campaign dari brief asli mengalahkan default repo.

## Prompt siap pakai

```text
Pakai skill olf_clip_podcast dari repo ini. Sumber: [link/file podcast].
Brief campaign: [tempel brief asli / tulis 'video sendiri' / 'izin kreator'].
Target: [TikTok/Reels/Shorts], [jumlah] klip, durasi 30-75 detik, caption Bahasa Indonesia.
Kerjakan: gerbang hak -> transkrip kata-per-kata -> ranking momen dengan alasan ->
3 varian hook per klip -> render 1080x1920 -> QC -> paket siap posting + kredit sumber.
Jangan mengarang aturan campaign; tanya saya bila brief tidak menyebutnya.
```

## Struktur

```text
olf-clip-podcast/
├── README.md                  cara memuat dan memakai skill
├── skill.md                   SOP praktis + parameter + contoh prompt
├── skill.yaml                 metadata skill
├── templates/
│   ├── brief-intake.md        formulir brief dan gerbang hak
│   ├── hook.md                template 3 varian hook
│   ├── caption.md             template caption posting + kredit
│   ├── subtitle-style.ass     gaya subtitle kinetik 1080x1920
│   └── qc-checklist.md        checklist QC sebelum kirim
├── workflow/
│   └── workflow.md            riset brief -> momen -> edit -> QC -> output
├── references/
│   ├── research.md            riset Opus/Vizard/Submagic/CapCut/open-source
│   └── parameters.json        parameter teknis pilar ini
└── LICENSE                    MIT, xliamvr - Olympus Forge
```

## Batas jujur

Skill ini adalah SOP dan template, bukan janji viral dan bukan pengganti
brief campaign. Skor momen hanya prioritas review. Jangan mengarang aturan
platform/campaign, klaim, fakta, atau angka yang tidak ada di sumber/brief.
