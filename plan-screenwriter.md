# Working Plan: AI Screenwriter & Video Director Skill for Google Flow

## 1. Executive Summary & Core Objective
Build a specialized Claude skill (`screenwriter`) that merges commercial storytelling (situational drama, natural dialogue, emotional turning points) with technical AI video directing for Google Flow (Imagen + Veo). The skill structures production into three clean operational stages:
- **Tahap 0: Concept Exploration & Angle Recommendation**: Researches product/brand context, proposes 3 diverse narrative angles (Situational Drama, Sensory Audio-Visual Hook, Premium Cinematic Journey) with Director AI feasibility ratings, and stops for user approval.
- **Phase 1: Pre-Production & Element Anchors**: Dramatic script breakdown, and sequential 4x generation of anchor assets (Character, Product, Environment) with user selection loops to lock ASB IDs.
- **Phase 2: Storyboard & Shot Execution**: Per-scene 2x2 Grid Storyboard generated with 4 variations (`count: 4`) per scene, user selection loop, and a **hard stop** prior to video generation.

## 2. Production Workflow & Multi-Stage Loop
```text
[ Input: Brand, Product, Target Audience, Duration ]
                      │
                      ▼
[ Tahap 0: Riset & Rekomendasi Sudut Cerita (User Gate) ]
  - Analisis audiens & problem
  - Ajukan 3 opsi konsep drama (Situational Drama, Sensory Hook, Premium Journey)
  - Rekomendasi Sutradara & AI Feasibility
  - CHECKPOINT: User memilih/menentukan konsep (STOP)
                      │
                      ▼ (User memilih konsep)
[ Tahap 1: Penyusunan Naskah Drama (.md) ]
  - Tulis naskah drama lengkap sesuai Standar Prompt 1
  - Format: Informasi Umum, Karakter on-screen, Adegan 1..N (durasi, aksi, dialog), Nuansa
  - CHECKPOINT: User review naskah drama
                      │
                      ▼ (Naskah disetujui)
[ Tahap 2: Pembuatan Dokumen Aset & Eksekusi Google Flow ]
  - Buat visual-asset-prompts.md sesuai Standar Prompt 2 (Karakter 6-panel, Lokasi 45°, Objek 6-panel)
  - CHECKPOINT REVIEW ASET (STOP): Tampilkan dokumen aset utuh ke user untuk review
  - Tunggu persetujuan user (Lanjut ke Google Flow / Revisi)
  - Setelah disetujui -> Eksekusi Google Flow via generate_media (count: 4) satu per satu
  - Tampilkan 4 variasi per aset di chat
  - CHECKPOINT ASB: User pilih variasi -> Kunci ASB ID -> Lanjut aset berikutnya
                      │
                      ▼ (Semua aset terkunci ASB ID)
[ Tahap 3: Generator Storyboard 2x2 & Prompt Video ]
  - Susun pasangan prompt per adegan sesuai Standar Prompt 3:
    * Prompt Storyboard Grid 2x2 (Bahasa Indonesia)
    * Prompt Video Veo (Timeline detik demi detik, dialog lip-sync, SFX, @image1 + @image2+)
                      │
                      ▼
[ Tahap 4: Eksekusi Storyboard di Google Flow ]
  - Loop per adegan:
    * Generate Storyboard Grid 2x2 (count: 4) mengikat ASB elemen terpilih
    * Tampilkan 4 variasi storyboard di chat
    * CHECKPOINT: User pilih variasi -> Kunci ASB ID storyboard adegan -> Lanjut adegan berikutnya
  - HARD STOP: Berhenti total setelah semua adegan storyboard disetujui (Dilarang generate video)
                      │
                      ▼ (Hanya jika user meminta video)
[ Tahap 5: Eksekusi Video Veo (Opsional) ]
  - Jalankan generasi video Veo dengan @image1 (Storyboard ASB) + @image2+ (Elemen ASB)
```

## 3. Storyboard 2x2 Grid & Continuity Rules (Adopted from Proven Workflow)
1. **2x2 Grid Layout**:
   - Panel 1: Top-Left
   - Panel 2: Top-Right
   - Panel 3: Bottom-Left
   - Panel 4: Bottom-Right
2. **Single-Shot Continuity Rule**:
   - If an adegan/scene is a continuous camera shot (e.g. character speaking for 6-10s without cutting), all 4 panels must explicitly use identical composition, camera angle, and background to enforce visual continuity and prevent erratic camera switching.
3. **Multi-Image Referencing Syntax**:
   - `@image1`: Grid Storyboard image (2x2) / Primary keyframe.
   - `@image2`, `@image3`, etc.: Bound ASB ID reference assets (Character, Product, Location).

## 4. Execution Modes: Interactive vs. Batch
The skill asks user preference or auto-detects based on instruction:
- **Interactive Mode ("Ketik Lanjut")**: Output 1 storyboard shot + 1 video prompt per response, then pause and wait for user command `Lanjut` before generating the next shot. Ideal for review, iterative refinement, and avoiding output token truncation.
- **Batch Mode ("Direct All")**: Output compact summary table + full structured JSON payload in one go for automated pipelines.

## 5. Core Directing Constraints & Enforced Blacklist
1. **Aspect Ratio Enforcement**: Exclusively `9:16` (Vertical TikTok/Reels) and `16:9` (Horizontal YouTube). Unsupported ratios (`1:1`, `4:3`) are strictly blocked.
2. **Pacing & Duration Presets (Maksimal 10s per Shot)**:
   - Google Flow / Veo mendukung generasi video hingga **maksimal 10 detik per klip/shot**.
   - Setiap shot berdurasi fleksibel antara **3 hingga 10 detik**.
   - **Preset 15s**: 2 shot (7s + 8s) atau 3-4 shot (3-5s per shot).
   - **Preset 30s**: 3 shot sinematik (10s + 10s + 10s) atau 5-6 shot variatif.
   - **Preset 60s**: 6 shot (masing-masing 10s) atau 10-12 shot variatif.
3. **Voiceover Pacing Guard**:
   - Strict formula: `max_words = floor(duration_seconds * 2.5)`.
   - Shot 3s: Max 7 kata.
   - Shot 5s: Max 12 kata.
   - Shot 10s: Max 25 kata.
4. **Director Blacklist (Model Failure Protections)**:
   - NO intricate finger manipulations (e.g. typing, tying shoelaces).
   - NO rapid 180°/360° camera whip pans.
   - NO in-pixel readable dynamic text generation (reserved for post-production overlay).
   - NO complex multi-body collisions or chaotic turbulent fluids.

## 6. Detailed Data Schema

```json
{
  "project_meta": {
    "title": "String",
    "brand_name": "String",
    "product_name": "String",
    "target_audience": "String",
    "aspect_ratio": "9:16 | 16:9",
    "duration_target": "15s | 30s | 60s",
    "overall_tone": "Cinematic | High-Energy | Lifestyle | Luxury | Tech-Futuristic"
  },
  "narrative": {
    "hook_framework": "Problem-Agitate-Solve | Curiosity Gap | Visual Disruption | Social Proof",
    "hook_headline": "String (0-3s hook)",
    "core_conflict_and_resolution": "String",
    "call_to_action": "String"
  },
  "elements_bible": [
    {
      "element_id": "char_hero | prod_main | env_primary",
      "element_type": "character | product | environment",
      "visual_definition": "Precise visual traits (attire, physical features, lighting, materials, colors)",
      "anchor_image_prompt": "High-fidelity generation prompt for Imagen in Google Flow",
      "purpose": "Generate as image first to obtain ASB ID before shooting storyboard"
    }
  ],
  "storyboard_shots": [
    {
      "scene_id": 1,
      "time_range": "0-3s",
      "duration_seconds": 3,
      "shot_type": "Extreme Close-Up | Close-Up | Medium Shot | Wide Angle | Low-Angle Tracking",
      "camera_motion": "Slow Dolly In | Static High-Def | Smooth Pan Left | Subtle Orbit",
      "scene_action": "Subtle, feasible subject action complying with AI blacklist",
      "storyboard_2x2_grid": {
        "panel_1": "Top-Left visual description",
        "panel_2": "Top-Right visual description (or identical continuation)",
        "panel_3": "Bottom-Left visual description",
        "panel_4": "Bottom-Right visual description",
        "is_single_shot_continuity": true
      },
      "keyframe_image_prompt": "Detailed static visual description for initial frame generation",
      "video_motion_prompt": "Camera motion dynamics and movement description for Veo 3.1 video generation",
      "bound_asb_elements": ["char_hero", "prod_main"],
      "image_inputs_reference": ["@image1 (Storyboard 2x2 grid)", "@image2 (char_hero ASB)", "@image3 (prod_main ASB)"],
      "voiceover_postprod": "Max 7 words spoken line",
      "audio_sfx_cue": "Specific sound effect guide"
    }
  ],
  "director_qa": {
    "hook_retention_score": 9,
    "brand_alignment_score": 9,
    "ai_video_feasibility_score": 9,
    "blacklist_audit": "PASS (Zero blacklisted actions detected)",
    "vo_timing_audit": "PASS (All shots comply with word limit = duration * 2.5)",
    "director_recommendations": "Specific production advice before shooting"
  }
}
```

## 7. Skill Implementation & Location
- Project Scope: `.claude/skills/screenwriter/SKILL.md`
- Global Scope: `~/.claude/skills/screenwriter/SKILL.md`

## GSTACK REVIEW REPORT

| Review Stage | Status | Findings | Verdict |
|---|---|---|---|
| 0A-0C Premise & Landscape | Complete | Grounded in Google Flow ASB reference mechanism | PASS |
| Spec Review Loop (Pass 1) | Iterated | 4 issues identified (VO limits, QA loop, format, presets) | FIXED |
| Spec Review Loop (Pass 2) | Complete | 10/10 Score across all dimensions | PASS |
| Outside Voice Review | Resolved | ASB deadlock fixed via 2-phase loop, ratio locked, VO budget capped | PASS |
| Sample Prompt Integration | Complete | Integrated 2x2 grid storyboard, single-shot continuity rule, step-by-step 'Lanjut' flow | PASS |

VERDICT: PASS

NO UNRESOLVED DECISIONS
