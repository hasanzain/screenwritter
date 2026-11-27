# Kontrak Spesifikasi Input: Creative Brief ➔ Screenwriter

Dokumen ini mendefinisikan standar input (*contract specification*) dari skill riset & ideasi ide (upstream) menuju skill `screenwriter` (downstream). Standar ini memastikan naskah drama, aset kanvas Google Flow, dan video yang dihasilkan sinkron dengan data riset pasar.

---

## 🔄 Alur Integrasi 2 Skill (Two-Skill Architecture)

```text
┌────────────────────────────────────────────────────────┐
│     SKILL 1: Upstream (Riset & Ide Kreatif)            │
│     (ad-researcher / creative-strategist)              │
│     - Scrape tren & transkrip TikTok (content-scrapper)│
│     - Analisis pain point & pola hook 0-3 detik        │
│     - Validasi emosi pasar tervalidasi                 │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
              Output: `creative-brief.md` / JSON
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│     SKILL 2: Downstream (Sutradara & Video Engine)     │
│     (screenwriter)                                     │
│     - Konversi brief ke naskah drama terukur           │
│     - Pacing guard VO (floor(durasi * 2.5) kata)       │
│     - Generate aset 6-panel & kunci ASB ID di Flow     │
│     - Storyboard 2x2 & prompt video Veo berhukum fisika│
│     - Stitching video via FFmpeg (Hard Cut/Crossfade)  │
└────────────────────────────────────────────────────────┘
```

---

## 📋 Struktur Input Standar (Markdown & JSON)

Upstream skill dapat menghasilkan file dalam format **Markdown (`creative-brief.md`)** atau **JSON (`creative-brief.json`)** di direktori kerja proyek.

### 1. Spesifikasi Bidang Data (Data Fields)

| Bidang (Field) | Tipe | Wajib | Keterangan & Batasan |
| :--- | :--- | :--- | :--- |
| `brand_name` | String | Ya | Nama brand/merek dagang. |
| `product_name` | String | Ya | Nama spesifik produk. |
| `target_audience` | Object/Text | Ya | Demografi, peran sosial, dan *core pain point*. |
| `aspect_ratio` | Enum | Ya | `16:9` (horizontal) atau `9:16` (vertikal). |
| `duration_preset` | Integer | Ya | `15`, `30`, atau `60` (dalam detik). |
| `narrative_angle` | Enum | Ya | `situational_drama`, `sensory_hook`, atau `premium_journey`. |
| `hook_0_3s` | Object | Ya | Visual disruption & teks hook pembuka ($\le 7$ kata). |
| `characters` | Array | Ya | Karakter yang benar-benar *on-screen* (ciri visual spesifik). |
| `setting` | Object | Ya | Deskripsi lokasi (ruko, kantor, rumah) sudut 45° unoccupied. |
| `story_beats` | Array | Ya | 2-4 tahapan alur (Opening/Problem ➔ Sensory/Pivot ➔ Resolution). |
| `cta_dialog` | String | Ya | Dialog akhir penutup produk ($\le 10$ kata). |
| `scraped_references` | Array | Opsional | Link/transkrip TikTok referensi pola hook. |

---

### 2. Format Template: `creative-brief.md`

Simpan berkas ini di root proyek agar dibaca otomatis oleh `screenwriter`:

```markdown
# CREATIVE BRIEF: [Nama Proyek / Produk]

## 1. Metadata Proyek
- **Brand**: [Nama Brand]
- **Produk**: [Nama Produk]
- **Kategori**: [F&B / Skincare / Fashion / Gadget]
- **Rasio Aspek**: 9:16 | 16:9
- **Target Durasi**: 30 Detik (3 Shot @ 8-10s)
- **Sudut Cerita Terpilih**: Situational Drama | Sensory Hook | Premium Journey

## 2. Target Audiens & Problem Nyata
- **Profil**: [Misal: Karyawan kantor usia 25-35 tahun, jam lembur tinggi]
- **Masalah Utama (Pain Point)**: [Mengantuk saat jam kritis sore, kopi panas merepotkan]
- **Peran Produk**: Pemecah masalah alami saat energi drop.

## 3. Hook 0-3 Detik (Retensi Pembuka)
- **Visual Hook**: [Aksi/kontras visual tajam yang menghentikan scroll]
- **Teks / Audio Hook**: "[Maksimal 7 kata hook tajam]"
- **Data Riset TikTok**: [Pola hook dari kompetitor/transkrip video viral]

## 4. Karakter On-Screen (Konsistensi Aset)
1. **[Nama Karakter]**:
   - Usia & Etnis: [Misal: Pria Indonesia, 30 tahun]
   - Pakaian & Gaya: [Kemeja abu-abu arang lengan tergulung, celana katun hitam]
   - Pembawaan: [Tenang, profesional, sorot mata lelah di awal lalu segar]

## 5. Lokasi & Setting
- **Lokasi Utama**: [Misal: Kantor ruko modern 2 lantai, meja kerja kayu jati rapi]
- **Waktu & Pencahayaan**: Sore hari, cahaya samping hangat (warm side lighting).

## 6. Story Beats (Pecahan Adegan)
- **Adegan 1 (00:00 - 00:08)**: [Hook pembuka & detail sensoris produk/kondisi]
- **Adegan 2 (00:08 - 00:16)**: [Sentuhan fisik produk & fitur kemasan/tekstur]
- **Adegan 3 (00:16 - 00:25)**: [Karakter menikmati produk, resolusi rasa, CTA dialog]

## 7. Call To Action (CTA) & Dialog Kunci
- **Dialog Penutup**: "[Maksimal 7-10 kata, natural, non-kaku]"
```

---

### 3. Format Skema JSON: `creative-brief.json`

Untuk pemanggilan otonom antar-agen tanpa manipulasi teks:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "project_meta": {
    "project_name": "KalaArabica",
    "brand_name": "KALA ARABICA",
    "product_name": "KALA ARABICA Cold Brew Can",
    "aspect_ratio": "16:9",
    "duration_preset": 30,
    "narrative_angle": "situational_drama"
  },
  "audience_research": {
    "target_profile": "Pekerja kantoran usia 25-35 tahun",
    "pain_point": "Kelelahan mental dan kantuk di jam 3 sore",
    "core_desire": "Kopi arabika asli dingin tanpa ribet"
  },
  "retention_hook": {
    "hook_type": "Sensory / Audio-Visual Hook",
    "visual_cue": "Tetesan makro cold drip jatuh ke atas bongkahan es kristal",
    "audio_punchline": "Dari biji arabika pilihan, diseduh dingin perlahan."
  },
  "visual_anchors": {
    "characters": [
      {
        "role_id": "char_hero",
        "name": "Arga",
        "demographics": "Pria Indonesia usia 30-an",
        "attire": "Kemeja abu-abu arang lengan tergulung, celana katun hitam",
        "expression": "Fokus tenang, profesional"
      }
    ],
    "product": {
      "prod_id": "prod_main",
      "packaging": "Kaleng ramping matte black 250ml",
      "branding": "Tipografi minimalis putih KALA ARABICA",
      "features": "Embun es dingin tebal, tab pembuka logam"
    },
    "setting": {
      "env_id": "env_primary",
      "description": "Ruang kantor ruko modern rapi dengan meja kayu",
      "lighting": "Warm late afternoon natural sunlight"
    }
  },
  "story_beats": [
    {
      "scene_number": 1,
      "duration_seconds": 8,
      "focus": "Ekstraksi cold drip & kemurnian bahan"
    },
    {
      "scene_number": 2,
      "duration_seconds": 8,
      "focus": "Detail fisik kaleng dingin & tipografi"
    },
    {
      "scene_number": 3,
      "duration_seconds": 9,
      "focus": "Arga meminum kopi di meja ruko & dialog kepuasan"
    }
  ],
  "closing_dialog": "Rasa arabika sesungguhnya. Kapan saja."
}
```

---

## 🎯 Aturan Konsumsi untuk Skill `screenwriter`

Saat dipanggil dengan keberadaan `creative-brief.md` atau `creative-brief.json`:
1. **Bypass Tahap 0**: `screenwriter` tidak perlu melakukan riset ulang; langsung memuat brief ini sebagai baseline yang sudah tervalidasi.
2. **Kunci Karakter & Lokasi**: Karakter dan lokasi di brief langsung dialokasikan untuk pembuatan prompt sheet 6-panel pada **Tahap 2**.
3. **Pacing Guard Terkunci**: Seluruh dialog atau voiceover dari beat cerita otomatis disesuaikan dengan rumus $\text{max\_words} = \lfloor \text{durasi} \times 2.5 \rfloor$.
