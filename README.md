# Screenwriter & Video Director (Google Flow Edition)

> **Sistem Otomasi Penulisan Naskah Drama Komersial, Pengarah Video Teknis AI (Google Flow: Imagen & Veo 3.1), dan Penggabung Video Sinematik (FFmpeg).**

---

## 📌 Ringkasan Proyek (Overview)

**Screenwriter & Video Director** adalah pipeline terintegrasi yang memecahkan masalah mendasar dalam produksi video AI generatif: **inkonsistensi visual (visual drift), label produk/wajah yang berubah-ubah (morphing), audio-visual desync, serta gerakan fisik yang tidak wajar**.

Sistem ini menggabungkan dua peran sentral:
1. **Commercial Screenwriter**: Merancang cerita drama situasional dengan hook retensi tinggi (TikTok, Shopee Video, Reels), konflik realistis, serta kalkulasi budget kata dialog/VO anti-overflow.
2. **Technical Video Director**: Mengontrol model generasi AI (Google Imagen & Veo) menggunakan **ASB ID Canvas Referencing**, **Storyboard Grid 2x2 berkesinambungan**, **5 Prinsip Hukum Fisika & Biomekanika**, dan **Penggabungan Transisi Video FFmpeg**.

---

## 🏗️ Arsitektur & Ekosistem Sistem

```text
┌────────────────────────────────────────────────────────┐
│               User / AI Orchestrator                   │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│             Skill: `screenwriter`                      │
│   (Tahap 0: Riset ➔ Tahap 1: Naskah ➔ Tahap 2: Aset    │
│    ➔ Tahap 3: Prompt ➔ Tahap 4: SB ➔ Tahap 5: Video)   │
└───────────────────────────┬────────────────────────────┘
                            │ JSON Job Queue / MCP
                            ▼
┌────────────────────────────────────────────────────────┐
│            ClaudeFlow Daemon & Client                  │
│       FastMCP + Playwright Automation Engine           │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│                  Google Flow Canvas                    │
│   - Model Gambar: Nano Banana 2.1 (Imagen 3)           │
│   - Model Video: Veo 3.1 - Lite                        │
│   - Mekanisme Konsistensi: ASB ID Reference CDN        │
└───────────────────────────┬────────────────────────────┘
                            │ Download MP4 (720p asli)
                            ▼
┌────────────────────────────────────────────────────────┐
│                 Engine FFmpeg Lokal                    │
│   - Filter `xfade` (Crossfade Visual 0.75s)            │
│   - Filter `acrossfade` (Crossfade Audio Lembut)       │
│   - Concat Demuxer (Hard Cut Lossless)                 │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│    Deliverable: `<project_root>/outputs/*.mp4`         │
└────────────────────────────────────────────────────────┘
```

---

## 🎬 6 Tahap Alur Kerja (The 6-Stage Pipeline)

Sistem beroperasi dalam 6 tahap berurutan dengan checkpoint / stop-gate ketat agar pengguna memegang kendali penuh atas arah kreatif dan biaya kredit:

```text
[ Brief Ide/Produk dari User ]
              │
              ▼
[ TAHAP 0: Riset & Rekomendasi Sudut Cerita ] ────► CHECKPOINT USER (Pilih Konsep A/B/C)
              │
              ▼
[ TAHAP 1: Naskah Drama (.md) ] ─────────────────► CHECKPOINT USER (Review & Approve)
              │
              ▼
[ TAHAP 2: Dokumen Aset & Kunci ASB ID ] ────────► CHECKPOINT REVIEW ASET (Sebelum Flow)
              │                                   ► Loop 4x Variasi & Kunci ASB ID
              ▼
[ TAHAP 3: Storyboard 2x2 & Prompt Veo Fisika ]
              │
              ▼
[ TAHAP 4: Eksekusi Storyboard di Google Flow ] ─► Loop 4x Variasi per Adegan
              │                                   ► HARD STOP (Dilarang auto-generate video)
              ▼ (Hanya atas instruksi eksplisit user)
[ TAHAP 5: Eksekusi Video Veo ] ─────────────────► Download file MP4 720p asli
              │
              ▼
[ TAHAP 6: Penggabungan Video (FFmpeg) ] ────────► CHECKPOINT USER (Hard Cut vs Crossfade)
                                                  ► Output tersimpan di <project_root>/outputs/
```

### Tahap 0: Riset & Rekomendasi Sudut Cerita (User Gate)
- Menganalisis target audiens, permasalahan nyata, dan USP produk.
- Menghasilkan 3 opsi sudut konsep drama:
  * **Opsi A (Situational Drama)**: Konflik kehidupan sehari-hari; produk sebagai solusi alami.
  * **Opsi B (Sensory Hook)**: Kejutan audio-visual di detik 0 (desis kaleng, uap dingin, retakan es).
  * **Opsi C (Premium / Cinematic Journey)**: Alur nilai produk dari kemurnian bahan mentah hingga kenikmatan akhir.
- Melakukan evaluasi kelayakan teknis AI (*Director QA & AI Feasibility*).
- **STOP & Tunggu Pilihan User**.

### Tahap 1: Penyusunan Naskah Drama (`naskah-drama-*.md`)
- Format Markdown terstruktur dalam bahasa Indonesia alami.
- Komponen wajib:
  * **Karakter On-Screen**: Hanya mencantumkan karakter yang benar-benar tampil di kamera beserta profil visual konsisten.
  * **Deskripsi Aksi Konkret**: Aksi fisik teramati tanpa instruksi kamera membingungkan.
  * **Batas Kata VO/Dialog (Anti-Overflow Guard)**:
    $$\text{max\_words} = \lfloor \text{durasi\_detik} \times 2.5 \rfloor$$
    *(Contoh: 8 detik = maksimal 20 kata; 3 detik = maksimal 7 kata)*.
- **STOP & Tunggu Persetujuan User**.

### Tahap 2: Generator Dokumen Aset & Kunci ASB ID (`visual-asset-prompts.md`)
- Menyusun prompt gambar aset visual:
  * **Karakter (6-Panel Grid 3x2)**: Baris atas (Full-body: Front, Side, Back); Baris bawah (Close-up: Front, Side, Rear).
  * **Lokasi (Cinematic 45° Environment)**: Sudut 3/4, kosong tanpa subjek (unoccupied), pencahayaan berlapis.
  * **Produk (6-Panel Sheet)**: Tiga sudut utama + tiga sudut detail tekstur & label.
- **CHECKPOINT WAJIB**: Dokumen `visual-asset-prompts.md` ditampilkan utuh kepada pengguna. Dilarang memanggil Google Flow sebelum pengguna memberi instruksi *"Lanjut ke Google Flow"*.
- Setelah disetujui, aset di-generate satu per satu dengan `count: 4`. Pengguna memilih variasi terbaik (1, 2, 3, atau 4) untuk mengunci **ASB ID**.

### Tahap 3: Generator Storyboard 2x2 & Prompt Video Veo
- **Storyboard Grid 2x2**:
  * Panel 1: Kiri Atas | Panel 2: Kanan Atas
  * Panel 3: Kiri Bawah | Panel 4: Kanan Bawah
  * *Single-Shot Continuity*: Jika adegan merupakan continuous shot tanpa cut, keempat panel wajib menggunakan komposisi dan sudut kamera identik.
- **Prompt Video Veo (3.1)**:
  * Multi-Image Input: `@image1` (Storyboard), `@image2+` (ASB ID Karakter, Produk, Lokasi).
  * Timeline pergerakan detik demi detik.
  * **Penerapan 5 Hukum Fisika Sinematik**.

### Tahap 4: Eksekusi Storyboard di Google Flow (Hard Stop)
- Setiap adegan naskah memiliki 1 gambar storyboard Grid 2x2 tersendiri.
- Dijalankan 4 variasi per adegan (`count: 4`) mengikat `reference_asb_ids` dari Tahap 2.
- Pengguna memilih variasi pemenang per adegan.
- **HARD STOP TOTAL**: Setelah semua adegan storyboard disetujui, sistem wajib berhenti. Dilarang langsung membuat video Veo.

### Tahap 5: Eksekusi Video Veo (Opsional)
- Dijalankan hanya atas perintah eksplisit pengguna.
- Otomasi Playwright mengekstrak menu tile video (`Opsi lainnya` ➔ `Download` ➔ `720p Ukuran asli`) untuk mengunduh berkas container MP4 otentik (`ftypisom/avc1`).

### Tahap 6: Penggabungan Video / Video Stitching (FFmpeg)
- Menawarkan pengguna apakah klip ingin digabungkan menjadi satu film komersial utuh.
- Opsi transisi:
  * **Hard Cut**: Concat demuxer FFmpeg (`-c copy`), instan, lossless.
  * **Crossfade / Dissolve**: Filter `xfade=transition=fade:duration=0.75` dan `acrossfade=d=0.75` menghasilkan tumpang tindih visual-audio sinematik lembut.
- **Isolasi Output Proyek**: File hasil gabungan dan seluruh klip individual wajib disimpan di `<project_root>/outputs/`, bukan di folder root daemon eksternal.

---

## 🔬 Standar Hukum Fisika & Biomekanika (Physical Realism)

Semua prompt video Veo diatur oleh 5 hukum kinematika visual untuk mengeliminasi distorsi video AI:

1. **Dinamika Fluida & Tegangan Permukaan (Fluid Dynamics & Surface Tension)**:
   * Cairan pekat membulat di ujung corong sebelum massa tetesan mengalahkan tegangan permukaan dan jatuh bebas dengan percepatan gravitasi alami.
   * Tumbukan tetesan pada permukaan padat menghasilkan dispersi mikro realistis, merayap mengikuti kontur permukaan tanpa turbulensi acak.
2. **Adhesi Permukaan & Kondensasi Gravitasi (Surface Adhesion & Gravity Drainage)**:
   * Butiran embun menempel di bodi kaleng akibat gaya adhesi. Tetesan yang mencapai massa kritis meluncur ke bawah meninggalkan jejak basah linier tipis.
3. **Massa & Inersia Mekanis (Mass Inertia & Damped Contact)**:
   * Wadah berisi cairan memiliki beban nyata (~250g). Tangan manusia menunjukkan resistansi otot halus saat mengangkat kaleng (anti-melayang/weightless).
   * Peletakan kaleng ke atas meja menunjukkan kontak mekanis teredam stabil tanpa getaran melayang artifisial.
4. **Optika & Refraksi (Optical Physics & Specular Highlights)**:
   * Pembiasan cahaya alami menembus kaca dan es batu kristal bening.
   * Pemisahan kilau difus pada tekstur bodi *matte* dengan pantulan spekular tajam pada tetesan air dan bibir aluminium kaleng.
5. **Termodinamika Uap Dingin (Thermal Atmosphere)**:
   * Uap embun dingin memiliki densitas lebih berat dibanding udara ruangan sehingga mengendap perlahan merayap di dasar wadah, bukan membumbung ke atas seperti asap panas.
6. **Biomekanika & Fisiologi Manusia (Human Biomechanics)**:
   * Kontak bibir dengan bibir kaleng presisi dan kedap tanpa distorsi piksel.
   * Gerakan menelan alami yang tampak pada otot leher dan jakun (*swallowing reflex*).
   * Kedipan mata wajar (*saccades*), pernapasan dada mikro, dan artikulasi bibir *lip-sync* presisi.

---

## 🔑 Arsitektur Referensi ASB ID (Canvas Anchoring)

Google Flow mengidentifikasi setiap aset kanvas dengan CDN Hash unik (`ANqvLO...`):

```text
Aset Referensi Terkunci (Tahap 2):
├── @image2: Karakter Arga       (ANqvLOaon-2sq...)
├── @image3: Produk KALA ARABICA (ANqvLOZpweV...)
└── @image4: Lokasi Kantor Ruko  (ANqvLOZmS95...)

Storyboard Grid 2x2 (Tahap 4):
├── Adegan 1: Cold Drip Macro    (ANqvLOZEMKQ...) -> Mengikat @image3
├── Adegan 2: Kaleng Matte       (ANqvLObBDEB...) -> Mengikat @image3
└── Adegan 3: Arga di Meja Kerja (ANqvLOYM8bm...) -> Mengikat @image2, @image3, @image4

Generasi Video Veo (Tahap 5):
├── Video Adegan 1: @image1 (SB Adegan 1) + @image3 (Produk)
├── Video Adegan 2: @image1 (SB Adegan 2) + @image3 (Produk)
└── Video Adegan 3: @image1 (SB Adegan 3) + @image2 + @image3 + @image4
```

Keunggulan metode ini:
- **Zero Asset Duplication**: Tidak perlu upload ulang file secara berulang.
- **High Visual Fidelity**: Model Veo secara otomatis mengunci fitur wajah, proporsi pakaian, tipografi kaleng, dan pencahayaan latar sesuai aset induk di kanvas.

---

## 🤖 Panduan Integrasi untuk AI Agent & External Skills

Skill ini dirancang agar dapat dipanggil secara otonom oleh AI Agent lain (misal Orchestrator, Social Media Publisher, Content Automation Agent, atau skill riset tren upstream seperti `ad-researcher` / `creative-strategist`).

Spesifikasi kontrak data lengkap dapat dilihat di [docs/creative-brief-contract.md](docs/creative-brief-contract.md).

### 1. Kontrak Handoff Skill Riset ➔ Screenwriter
Jika proyek memiliki skill riset independen berbasis data TikTok (`content-scrapper`), skill riset menghasilkan file `creative-brief.md` atau `creative-brief.json` di root proyek. `screenwriter` akan otomatis mengonsumsi brief tersebut, membypass Tahap 0, dan langsung memetakan karakter, latar, dan hook tervalidasi ke naskah dan sheet aset visual 6-panel.

### 2. Parameter Input Standar
Ketika memanggil skill via Agent atau script:
```json
{
  "brand_name": "KALA ARABICA",
  "product_description": "Kopi kaleng dingin siap minum untuk pekerja kantoran",
  "target_audience": "Pekerja kantoran usia 25-35 tahun",
  "aspect_ratio": "16:9",
  "duration_preset": 30,
  "project_name": "KalaArabica"
}
```

### 3. Struktur Deliverable Proyek
Setiap proyek menghasilkan artefak lokal di direktori kerja:
```text
VideoDirector/
├── .claude/skills/screenwriter/SKILL.md  # Definisi skill agen
├── naskah-drama-[project].md             # Naskah cerita lengkap (Tahap 1)
├── visual-asset-prompts.md               # Prompt sheet aset visual (Tahap 2)
├── storyboard-and-video-prompts.md       # Master bible prompt storyboard & video (Tahap 3)
└── outputs/                              # Deliverable multimedia final (Tahap 5 & 6)
    ├── adegan_1.mp4
    ├── adegan_2.mp4
    ├── adegan_3.mp4
    └── [project]_final_crossfade.mp4     # Video final gabungan 720p
```

### 3. Kontrak Interaksi & Stop-Gates
Jika dipanggil secara otomatis oleh agen lain, pastikan agen penangan menghormati 4 titik jeda (*checkpoints*):
1. **Gate 1**: Tunggu konfirmasi opsi konsep cerita (Tahap 0).
2. **Gate 2**: Tampilkan `visual-asset-prompts.md` dan tunggu approval sebelum panggil Google Flow (Tahap 2).
3. **Gate 3**: Minta pilihan variasi 1-4 untuk setiap aset dan storyboard (Tahap 2 & 4).
4. **Gate 4**: Jangan pernah generate video sebelum user/orchestrator memberikan izin eksplisit (Tahap 4 ➔ Tahap 5).

---

## 🛠️ Persyaratan Sistem & Instalasi

### 1. Kebutuhan Sistem
- **Node.js / Bun**: Runtime lingkungan Claude Code / Agent SDK.
- **Python 3.10+**: Runtime untuk ClaudeFlow daemon & client.
- **FFmpeg 7.0+**: Terpasang di PATH sistem untuk stitching video dan pengolahan audio.
- **Playwright**: Otomasi browser Chromium terhubung dengan sesi aktif Google Flow.

### 2. Cara Menjalankan Skill di Claude Code
Ketik salah satu trigger di chat:
```text
/screenwriter
```
Atau berikan instruksi langsung:
```text
Buatkan video komersial KALA ARABICA, kopi kaleng dingin siap minum untuk pekerja kantoran.
```

### 3. Perintah Review Video Cepat (PowerShell)
Untuk memutar file video hasil gabungan:
```powershell
Start-Process "outputs\kala_arabica_final_crossfade.mp4"
```

---

## 📄 Lisensi
Didistribusikan untuk riset dan otomasi komersial video AI berbasis Google Flow.
Hak Cipta © 2026. Dikembangkan untuk arsitektur agen Anthropic Claude & Google Flow.
