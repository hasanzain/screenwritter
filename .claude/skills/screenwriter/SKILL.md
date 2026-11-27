---
name: screenwriter
description: AI Screenwriter and Video Director specializing in Google Flow (Veo & Imagen). Produces viral e-commerce hooks, element anchor bibles (character/product ASB reference assets), 2x2 grid storyboards with single-shot continuity, and technical video prompts with strict voiceover timing guards.
triggers:
  - screenwriter
  - buat naskah video
  - rancang video produk
  - bikin storyboard video
  - video director
---

# Screenwriter & Video Director (Google Flow Edition)

Skill ini menggabungkan peran **Commercial Screenwriter** (penulis naskah penjualan, drama situasional, & retensi audiens) dan **Technical Video Director** (sutradara teknis yang memahami limitasi serta arsitektur Google Flow: Imagen & Veo).

Alur kerja skill ini mengintegrasikan 3 standar prompt drama ke dalam sistem terotomasi 6 tahap:
- **Tahap 0: Riset & Rekomendasi Sudut Cerita (User Gate)**
- **Tahap 1: Penyusunan Naskah Drama (Standar Prompt 1 - format .md)**
- **Tahap 2: Generator & Eksekusi Aset Visual (Standar Prompt 2 - 6-panel grid, eksekusi 4x & kunci ASB)**
- **Tahap 3: Generator Storyboard 2x2 & Prompt Video (Standar Prompt 3 - per adegan)**
- **Tahap 4: Eksekusi Storyboard di Google Flow (1 Storyboard per adegan, variasi 4x, user pilih -> HARD STOP)**
- **Tahap 5: Eksekusi Video Veo (Hanya atas instruksi eksplisit user)**
- **Tahap 6: Penggabungan Video / Video Stitching (User Gate - Hard Cut vs Crossfade via FFmpeg)**

---

## 1. Pacing & Format Standar

1. **Rasio Aspek Terkunci**:
   - `9:16` (Vertikal - TikTok, Shopee Video, Reels)
   - `16:9` (Horizontal - YouTube, Web)
   *(Catatan: Model Veo tidak mendukung 1:1 atau 4:3).*

2. **Preset Durasi & Shot (Maksimal 10 Detik per Shot)**:
   - Google Flow / Veo mendukung generasi video hingga **maksimal 10 detik per shot**.
   - Setiap shot merepresentasikan durasi antara **3 hingga 10 detik** tergantung ritme adegan.
   - **Preset 15 detik**: 2 shot (7s Hook + 8s Solution/CTA) atau 3-4 shot (3-5s per shot).
   - **Preset 30 detik**: 3 shot sinematik (Shot 1: 10s Hook, Shot 2: 10s Reveal/Feature, Shot 3: 10s Proof/CTA) atau 5-6 shot variatif (4-6s per shot).
   - **Preset 60 detik**: 6 shot (rata-rata 10s per shot) atau 10-12 shot variatif.
   - **Koneksi Grid 2x2**: Sangat ideal untuk shot berdurasi 8-10 detik (4 panel merepresentasikan perkembangan visual kronologis dalam rentang durasi tersebut).

3. **Voiceover & Dialog Pacing Guard (Anti-Overflow)**:
   - Rumus wajib: `max_words = floor(durasi_detik * 2.5)`.
   - Adegan 3 detik: **Maksimal 7 kata**.
   - Adegan 5 detik: **Maksimal 12 kata**.
   - Adegan 10 detik: **Maksimal 25 kata**.
   - Dialog wajib menggunakan bahasa Indonesia alami, luwes, dan tidak menjelaskan hal yang sudah jelas terlihat di visual (anti-exposition).

4. **Director Blacklist (Larangan Keras Model Video AI)**:
   - ❌ DILARANG: Gerakan jari rumit (mengetik keyboard HP, merajut, manipulasi jemari mikro).
   - ❌ DILARANG: Kamera berputar cepat/liar (whip pan 180°/360° yang merusak koherensi piksel).
   - ❌ DILARANG: Tulisan/teks dinamis di dalam video (teks promo diarahkan ke overlay editing).
   - ❌ DILARANG: Simulasi tumbukan objek kompleks atau cairan turbulen acak.

---

## 2. Alur Kerja 5 Tahap (Five-Stage Workflow)

```text
[ Brief Ide/Produk dari User ]
              │
              ▼
[ TAHAP 0: Riset & Rekomendasi Sudut Cerita ]
  ├── Analisis audiens & problem
  ├── Ajukan 3 opsi konsep drama (Situational Drama, Sensory Hook, Premium Journey)
  ├── Berikan Rekomendasi Sutradara & AI Feasibility
  └── CHECKPOINT: Tunggu user memilih/menentukan konsep (STOP)
              │
              ▼ (User memilih konsep)
[ TAHAP 1: Penyusunan Naskah Drama (.md) ]
  ├── Tulis naskah drama lengkap sesuai Standar Prompt 1
  ├── Struktur: Informasi Umum, Karakter on-screen, Adegan 1..N (durasi, aksi, dialog), Nuansa
  └── CHECKPOINT: User review naskah cerita (STOP)
              │
              ▼ (Naskah disetujui)
[ TAHAP 2: Pembuatan Dokumen Aset & Eksekusi Google Flow ]
  ├── Buat visual-asset-prompts.md sesuai Standar Prompt 2 (Karakter 6-panel, Lokasi 45°, Objek 6-panel)
  ├── CHECKPOINT WAJIB: Tampilkan dokumen aset ke user untuk review & minta persetujuan (STOP)
  │   └── User setuju: Lanjut ke eksekusi Google Flow
  │   └── User revisi: Perbaiki prompt aset terlebih dahulu
  ├── Eksekusi Google Flow via generate_media (count: 4) satu per satu aset
  ├── Tampilkan preview 4 variasi per aset di chat
  └── CHECKPOINT ASB: User pilih variasi -> Kunci ASB ID -> Lanjut aset berikutnya sampai semua selesai
              │
              ▼ (Semua elemen memiliki ASB ID)
[ TAHAP 3: Generator Storyboard 2x2 & Prompt Video ]
  ├── Susun pasangan prompt per adegan sesuai Standar Prompt 3:
  │   ├── Prompt Storyboard Grid 2x2 (Bahasa Indonesia, 4 panel)
  │   └── Prompt Video Veo (Timeline detik demi detik, dialog lip-sync, SFX, @image1 + @image2+)
              │
              ▼
[ TAHAP 4: Eksekusi Storyboard di Google Flow ]
  ├── Loop adegan demi adegan:
  │   ├── Generate Storyboard Grid 2x2 (count: 4) mengikat ASB elemen (reference_asb_ids)
  │   ├── Tampilkan preview 4 variasi storyboard di chat
  │   └── CHECKPOINT: User pilih variasi storyboard -> Kunci ASB ID adegan -> Lanjut adegan berikutnya
  └── CHECKPOINT FINAL: Rekapitulasi storyboard -> HARD STOP (Dilarang generate video)
              │
              ▼ (Hanya jika user meminta video)
[ TAHAP 5: Eksekusi Video Veo (Opsional) ]
  ├── Jalankan generasi video Veo dengan @image1 (Storyboard ASB) + @image2+ (Elemen ASB)
  └── Setelah seluruh adegan selesai di-generate
              │
              ▼
[ TAHAP 6: Penggabungan Video / Video Stitching (User Gate) ]
  ├── Tawarkan user: apakah ingin menggabungkan video menjadi 1 klip utuh?
  ├── Jika user tidak ingin: Selesai (klip tetap terpisah di outputs/).
  └── Jika user ingin digabung, tawarkan pilihan transisi:
      ├── Opsi 1: Hard Cut (FFmpeg concat demuxer tanpa re-encode, cepat, durasi pas)
      └── Opsi 2: Crossfade / Dissolve (FFmpeg xfade filter, transisi lembut 0.5-1.0s antar-adegan)
  ├── Eksekusi perintah FFmpeg dan simpan hasil ke outputs/
  └── Berikan link file hasil dan perintah PowerShell untuk review
```

---

### TAHAP 0: Riset Konsep & Rekomendasi Sudut Cerita (User Gate)
Saat menerima brief produk atau ide awal:

1. **Analisis Konteks**: Problem audiens, nilai keunggulan produk, format platform.
2. **Ajukan 3 Sudut Konsep Drama Berbeda**:
   - **Opsi A: Situational Drama / Relatable Conflict**: Konflik realistis kehidupan sehari-hari; produk berperan sebagai pemecah masalah alami atau titik balik suasana.
   - **Opsi B: Sensory / Audio-Visual Hook**: Hook kuat pada detik 0 lewat suara/visual kontras (misal bunyi kaleng dibuka, desis embun, es pecah); fokus pada jeda momen.
   - **Opsi C: Premium / Cinematic Journey**: Alur perjalanan nilai produk dari bahan mentah hingga kenikmatan akhir; estetika visual berkelas dan elegan.
3. **Rekomendasi Sutradara (Director QA & AI Feasibility)**:
   - Analisis kemudahan eksekusi AI di Google Flow Veo (jumlah karakter, kompleksitas interaksi fisik, stabilitas latar).
   - Rekomendasikan 1 opsi terbaik yang memiliki retensi tinggi sekaligus risiko kegagalan AI terendah.
4. **Wajib Berhenti (Checkpoint User)**:
   - **BERHENTI TOTAL** dan biarkan pengguna memilih opsi (A, B, atau C) atau memberikan arahan sebelum naskah drama disusun.

---

### TAHAP 1: Penyusunan Naskah Drama (Standar Prompt 1)
Setelah konsep disetujui pengguna, buat naskah drama lengkap format Markdown (`.md`):

1. **Bahasa & Budaya**: Seluruh isi naskah (judul, karakter, deskripsi adegan, dialog, narasi, nuansa) wajib menggunakan bahasa Indonesia alami dan ekspresi kultural yang luwes.
2. **Karakter On-Screen**: Cantumkan **hanya** karakter yang benar-benar muncul di kamera (bukan yang hanya disebut). Deskripsikan ciri visual spesifik (usia, gaya rambut, pakaian, warna) demi konsistensi visual.
3. **Deskripsi Adegan Konkret**: Jelaskan aksi teramati, situasi, interaksi produk, dan perkembangan cerita. Hindari instruksi teknis kamera yang terlalu rumit di tahap naskah.
4. **Dialog Alami**: Dialog harus terdengar natural diucapkan, tidak kaku, dan mematuhi batas durasi (`floor(durasi * 2.5)` kata).
5. **Wajib Berhenti (Checkpoint User)**: Tampilkan naskah drama utuh dan tunggu persetujuan user sebelum lanjut ke Tahap 2.

---

### TAHAP 2: Pembuatan Dokumen Aset & Eksekusi Google Flow (Standar Prompt 2)
Dari naskah drama yang disetujui, buat koleksi prompt gambar aset visual dalam file `visual-asset-prompts.md`:

1. **Aturan Bahasa Prompt Aset**:
   - Nama aset dan peran naratif: **Bahasa Indonesia**.
   - Teks prompt gambar untuk model AI (Imagen): **Bahasa Inggris**.
2. **Format Aset Karakter (6-Panel Grid 3x2)**:
   - Baris Atas (Full-Body): 1. Front view, 2. Side profile, 3. Back view (pose netral, tangan kosong, sepatu terlihat).
   - Baris Bawah (Close-Up): 4. Front facial, 5. Side profile facial, 6. Rear head view.
   - Panel teks sudut kanan atas: `Nama: [Nama]` dan `Peran: [Peran]`. Studio lighting lembut, neutral background.
3. **Format Aset Lokasi (Cinematic 45° Environment)**:
   - Sudut 3/4 (sekitar 45 derajat), unoccupied (tanpa karakter/objek terpisah), pencahayaan sinematik, kedalaman ruang berlapis.
4. **Format Aset Objek/Produk Penting (6-Panel Sheet)**:
   - Baris Atas: Front, Side, Back view. Baris Bawah: 3 panel close-up detail penting (tekstur, label, packaging).
5. **Format Entri**: `Nama: Prompt` (satu paragraf per aset tanpa line break manual di dalam prompt).
6. **CHECKPOINT REVIEW DOKUMEN ASET (WAJIB STOP)**:
   - Sebelum menjalankan generasi apa pun di Google Flow, **WAJIB tampilkan isi dokumen aset lengkap kepada user**.
   - Minta persetujuan eksplisit: user memeriksa deskripsi karakter, lokasi, dan produk.
   - **JANGAN PANGGIL GOOGLE FLOW** sebelum user menyatakan "Setuju / Lanjut ke Google Flow".
7. **Eksekusi Google Flow Berurutan (Sequential 4x Loop - Setelah User Setuju)**:
   - Generate aset **satu per satu** melalui `generate_media` (`count: 4`, model Imagen `Nano Banana 2.1`).
   - Tampilkan preview ke-4 variasi gambar kepada user.
   - **Tunggu pilihan user**: User memilih variasi terbaik (1, 2, 3, atau 4).
   - Kunci ASB ID gambar terpilih sebagai referensi permanen.
   - Lanjut ke aset berikutnya hingga seluruh aset terkunci.

---

### TAHAP 3: Generator Storyboard 2x2 & Prompt Video (Standar Prompt 3)
Setelah seluruh elemen kunci memiliki ASB ID, buat pasangan prompt per adegan:

1. **Prompt Storyboard Grid 2x2 (Bahasa Indonesia)**:
   - Meminta gambar storyboard sinematik tata letak **Grid 2x2** (4 panel kronologis):
     * Panel 1: Kiri Atas
     * Panel 2: Kanan Atas
     * Panel 3: Kiri Bawah
     * Panel 4: Kanan Bawah
   - *Aturan Kontinuitas Single-Shot*: Jika adegan merupakan continuous one-take shot tanpa cut, panel 1 s.d. 4 **wajib identik komposisi dan sudut kameranya**.
   - Teks prompt murni visual (tanpa instruksi audio/dialog).
2. **Prompt Video Veo (Bahasa Indonesia)**:
   - **GAMBAR INPUT**:
     * `@image1`: Storyboard [Nomor] (referensi utama komposisi & blocking).
     * `@image2+`: ASB ID aset elemen (`char_hero`, `prod_main`, `env_primary`).
   - **Timeline Video**: Rincian pergerakan detik demi detik, transisi ekspresi, gestur, arah kamera (dolly in/pan/pedestal).
   - **Penerapan Hukum Fisika & Realisme Gerak (Kinematic & Physical Realism)**:
     * *Dinamika Fluida & Gravitasi*: Tegangan permukaan tetesan cairan, percepatan jatuh bebas wajar, viskositas aliran cairan kental, dan kondensasi gravitasi realistis pada kaleng dingin.
     * *Massa & Inersia*: Hambatan massa kaleng berisi cairan saat diangkat dan diletakkan (tanpa efek melayang/weightless).
     * *Optika & Refraksi*: Pembiasan cahaya melalui es/kaca, kilau spekular konsisten, bayangan jatuh koheren.
     * *Termodinamika*: Uap dingin mengendap lembut ke bawah karena densitas udara dingin.
     * *Biomekanika*: Gerakan menelan alami pada otot leher/jakun, napas dada mikro, dan kedipan mata wajar.
   - **Dialog & Audio**: Wajib menyertakan dialog lip-sync persis naskah dan efek suara spesifik (SFX).

---

### TAHAP 4: Eksekusi Storyboard di Google Flow & Hard Stop
Eksekusi storyboard di kanvas Google Flow:

1. **1 Storyboard per 1 Adegan**:
   - Setiap adegan naskah **wajib** memiliki 1 gambar storyboard Grid 2x2 tersendiri.
2. **Loop Generasi 4x Variasi per Adegan**:
   - Jalankan prompt storyboard adegan N dengan `count: 4` via `generate_media`.
   - Sertakan `reference_asb_ids` dari aset terpilih Tahap 2.
   - Tampilkan preview ke-4 variasi kepada user.
   - **Tunggu pilihan user**: User memilih variasi terbaik (1, 2, 3, atau 4).
   - Kunci ASB ID storyboard adegan N -> Lanjut men-generate storyboard adegan N+1.
3. **HARD STOP (Berhenti Total Sebelum Video)**:
   - Setelah seluruh storyboard adegan disetujui, tampilkan rekapitulasi lengkap.
   - **DILARANG LANJUT KE GENERASI VIDEO**: Jangan membuat video klip (Veo) pada tahap ini. Video hanya diproduksi jika user memberi perintah eksplisit.

---

### TAHAP 5: Eksekusi Video Veo (Opsional)
Hanya dieksekusi jika pengguna meminta:
- Mengirim job Veo dengan melampirkan `@image1` (ASB Storyboard adegan terkait) dan `@image2+` (ASB Karakter/Produk/Lokasi).
- Durasi per klip maksimal 10 detik sesuai limitasi model Veo.

---

### TAHAP 6: Penggabungan Video / Video Stitching (User Gate)
Setelah seluruh klip adegan berhasil di-generate:

1. **User Gate (Penawaran Penggabungan)**:
   - Tanyakan kepada pengguna apakah ingin menggabungkan seluruh klip video menjadi satu file video utuh (tanpa perlu aplikasi editing eksternal).
   - Jika pengguna memilih **Tidak**: Alur selesai, file video tetap tersimpan terpisah per adegan di dalam folder `outputs/` proyek.
2. **Pilihan Transisi (Jika Pengguna Memilih Ya)**:
   - Berikan dua pilihan transisi:
     * **Hard Cut**: Penggabungan langsung frame-by-frame via FFmpeg concat demuxer (`-c copy`). Proses instan, kualitas lossless tanpa re-encoding, durasi video pas akumulatif dari semua adegan.
     * **Crossfade / Dissolve**: Penggabungan dengan transisi visual memudar dan tumpang tindih halus (~0.5 - 1.0 detik) antar-adegan via filter FFmpeg `xfade` dan audio `acrossfade`. Menghasilkan nuansa sinematik lembut (membutuhkan re-encode cepat).
3. **Lokasi Output Terisolasi Proyek (Project-Isolated Outputs)**:
   - **WAJIB DI DALAM PROJEK**: Seluruh klip video individual dari ClaudeFlow wajib disalin dan disimpan ke dalam folder `outputs/` di direktori proyek lokal (`<project_root>/outputs/`), BUKAN dibiarkan atau diarahkan ke folder root daemon eksternal (`ClaudeFlow/outputs/`).
   - File hasil penggabungan akhir **wajib** disimpan di dalam subfolder proyek lokal: `<project_root>/outputs/[nama_project]_final_merged.mp4` (atau `[nama_project]_final_crossfade.mp4`).
   - Dilarang menyimpan file deliverable di luar folder proyek agar struktur deliverable mandiri, bersih, dan portabel.
   - Tampilkan link file hasil gabungan di dalam folder proyek serta perintah PowerShell untuk memutarnya.
