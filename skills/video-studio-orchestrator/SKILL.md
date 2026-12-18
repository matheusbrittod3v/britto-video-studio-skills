---
name: video-studio-orchestrator
description: >-
  MANDATORY ENTRY POINT & MASTER ORCHESTRATOR for all video, Reel, Short, documentary, 2D/3D
  character animation, and motion graphics creation in this workspace. ALWAYS read this skill FIRST
  whenever asked to create, design, animate, render, or publish any video. Centralizes the
  proprietary "Britto Studio" visual format, studio quality standards, retention architecture,
  sound-before-picture workflow, 9:16/16:9 safe zones, full skill taxonomy & correlations across
  300+ skills (Remotion, Manim, GSAP, Three.js, Blender, Lottie/Rive, SVG/Canvas, TTS, FFmpeg),
  and automated publishing to YouTube and Instagram.
---

# Video Studio Orchestrator (Main Skill)

> **MANDATORY GATE:** Whenever a task involves creating, designing, animating, rendering, or publishing any video, **read this skill first**, pick the format + correlated skill stack from Section 2 & 3, and execute the 5-stage pipeline in Section 4.
> **CODE-ONLY ENGINE RULE:** **ALL** videos, animations, characters, and scenes in this workspace MUST be generated 100% programmatically through scripts, code, and rendering engines (`Remotion`, `Manim`, `GSAP`, `Three.js`, `Blender`, `Lottie/Rive`, `SVG/Canvas`, `FFmpeg`). **NEVER** use generative AI video clip models (`kling`, `wan`, `varg-ai` video diffusion) as the video engine.

---

## 1. Formato Padrão Proprietário ("Assinatura Britto Studio")

Para que os vídeos se diferenciem imediatamente dos vídeos genéricos de IA ("AI slop") e criem identidade própria reconhecível nos primeiros 2 segundos, todo vídeo autoral segue esta arquitetura de 5 camadas:

1. **Cenário Tátil com Profundidade (Nunca Fundo Chapado):**
   - Base `#07090F` (ou papel/dossier quando for `paper-lab-reel` / `case-file-explainer`) com grade técnica sutil, vinheta atmosférica e profundidade real (objetos 3D/Three.js, diorama isométrico ou paralaxe 2.5D).
2. **Personagem / Mascote / Ator Visual Recorrente:**
   - Todo vídeo deve ter **elementos vivos que reagem à narrativa**: personagem 2D vetorial/stickman (`stickman-video`, `svg-animations`, `claude-lottie-skill`), mascote/personagem 3D (`character-artist`, `blender-character-rigging`, `anime-style` / `cartoon-style`) ou cursor-ator coreografado (`gsap-choreography`).
3. **Provas Reais na Tela (Show, Don't Tell):**
   - Código vivo digitando, equações vetoriais (`manim-skill`), gráficos com dados reais (`chart-animation`) ou UI animada — nada de texto solto em slides estáticos.
4. **Ritmo & Som Antes da Imagem:**
   - Narração neural com timestamps palavra por palavra (`WordBoundary`) gerada **antes** da cena; trilha rítmica (120 BPM) reduzida em **>= 10 dB** na faixa da voz (300Hz–4kHz); `CameraImpactCut` (seno amortecido + zoom logarítmico + kick cromático de 2 frames) nos cortes principais; target `-14 LUFS`.
5. **Legenda Cinética Assinatura (ITU-R BT.1359):**
   - Blocos de 2–3 palavras dentro da área segura `9:16` (`bottom: 330–350px`), com a palavra ativa iluminando **2 frames antes** do áudio.

---

## 2. Mapa de Skills por Grupos & Correlações (300+ Skills)

### Grupo A — Direção, Roteiro, Algoritmos & Retenção Viral
- **Skills:** `viral-retention-algorithm` *(obrigatória para Reels/Shorts)*, `viral-hooks`, `viral-instagram-reels`, `viral-youtube-shorts`, `viral-tiktok-content`, `viral-short-form`, `viral-short-form-ideas`, `viral-captions-and-ctas`, `high-retention-video-script`, `video-script`, `motion-art-direction`, `animation-principles`, `animation-basics`, `product-video-hooks`, `media-judge`, `motion-formats`
- **Função:** Aplicar engenharia de algoritmo 2025/2026 (Sends per Reach, Completion >100% com loop perfeito, Saves, zero Skip nos 0–3s, reset de estímulo a cada 1.5s, staccato de áudio sem ar morto e triggers de compartilhamento).
- **Correlação:** Sempre precede o Grupo B/C/D/E.

### Grupo B — Áudio, Narração PT-BR Local, Música & Mixagem
- **Skills:** `local-ptbr-pro-narration` *(obrigatória para narração PT-BR)*, `video-sound`, `skill-tts`, `elevenlabs-tts`, `elevenlabs-sound-effects`, `elevenlabs-music`, `elevenlabs-voice-isolator`, `elevenlabs-dubbing`, `build-game-audio-feedback`
- **Modelos Locais (Apple Silicon / MLX):** `Kokoro-82M` (`mlx-audio`, `lang_code="p"`, vozes `pm_alex`, `pm_santa`, `pf_dora`), `Qwen3-TTS`, `Chatterbox`/`XTTS-v2` (clonagem), com fallback rápido `edge-tts` (`pt-BR-AntonioNeural`, `WordBoundary`).
- **Masterização Vocal FFmpeg:** `highpass=f=80`, corte `220Hz -2dB`, presença `3200Hz +2.5dB`, `acompressor`, `loudnorm=-14 LUFS`, trilha ducked `>= 10dB` abaixo da voz.
- **Correlação:** Roda **antes** da animação no Grupo E para travar a timeline exata e gerar `timings.json`.

### Grupo C — Desenho 2D, Personagens 2D, Vetor, Lottie/Rive & Canvas
- **Skills:**
  - *Personagens & Desenho 2D:* `stickman-video`, `vector-world-explainer`, `javascript-animation`, `svg-animations`, `paper-lab-reel`, `paper-shaders`, `pixel-arcade`, `canvas-explainer`, `board-explainer`
  - *Lottie & Rive (UI/Personagens Vetoriais):* `motion-design`, `claude-lottie-skill`, `gpt-image-gif`, `gpt-image-sprite-sheet`
  - *Consistência de Personagem:* `character-passport`, `varg-character-design`, `varg-character-cartoon`, `varg-character-absurd`
- **Correlação:** Combina com **Grupo E (`remotion-motion-graphics`, `gsap-choreography`)** para compor o personagem 2D sobre cenários e legendas.

### Grupo D — Mundos 3D, Personagens Rigados & Blender / Three.js
- **Skills:**
  - *Blender Personagens & Rigging:* `blender-code-film`, `blender-director`, `character-artist`, `character-archetypes`, `creature-artist`, `blender-character-rigging`, `rigging`, `blender-facial-shapekeys`, `hair-groom`, `cloth-sim`, `blender-clothing`, `sculpting`, `blender-sculpting`
  - *Blender Animação, Câmera & Luz:* `blender-animation` (F-curves, NLA, Mixamo/BVH), `camera-cinematography`, `blender-camera-framing`, `lighting`, `blender-lighting-lookdev`, `vfx-fx`, `physics-sim`, `geometry-nodes`, `compositing`, `blender-compositing`
  - *Mundos, Cenários & Estilos:* `environment-artist`, `biome-worlds`, `sci-fi-punk-worlds`, `fantasy-worlds`, `historical-worlds`, `apocalypse-worlds`, `scene-assembly`, `set-dressing`, `anime-style`, `cartoon-style`, `chibi-style`, `comic-book-style`, `hd-2d-style`, `isometric-style`, `lowpoly-style`, `voxel-style`, `stop-motion-craft-style`, `blender-stylized-npr`, `neon-retrofuturism`, `noir-style`
  - *WebGL / Three.js em Tempo Real:* `threejs-fundamentals`, `threejs-animation`, `threejs-shaders`, `threejs-lighting`, `threejs-postprocessing`, `threejs-cinematic-scenes`, `threejs-react-three-fiber`, `luminous-cosmos-3d`, `iso-diorama-3d`, `glass-bubble-3d`
- **Correlação:** Renderiza personagens/cenários 3D no Blender ou Three.js (`@remotion/three`) e compõe no **Grupo E** com HUD e legendas do **Grupo F**.

### Grupo E — Motores de Renderização & Código
- **Skills:** `remotion-motion-graphics`, `remotion-video`, `remocn`, `manim-skill`, `gsap-choreography`, `gsap-core`, `gsap-timeline`, `gsap-react`, `motion-canvas`, `motion-canvas-agent`, `ffmpeg-skill`, `short-form-ffmpeg-cookbook`
- **Correlação:** Motor principal de montagem (`Remotion`), matemática/vetores (`Manim`), UI/cursor (`GSAP`), edição visual (`Motion Canvas`) e masterização (`FFmpeg`).

### Grupo F — Legendas, Títulos & Transições
- **Skills:** `caption-styles`, `title-design`, `lower-thirds`, `transition-craft`, `kinetic-type-art`, `social-overlays`
- **Correlação:** Aplicado em cima de qualquer saída do Grupo C, D ou E.

### Grupo G — Arquétipos Prontos & Dados
- **Skills:** `case-file-explainer`, `declassified-dossier`, `decode-explainer`, `code-3d-explainer`, `code-path-traced-film`, `chart-animation`, `animated-infographic`, `maps-and-data-motion`, `talking-head-b-roll`, `ai-demo-reel`, `repo-launch-video`, `opus-video-short`, `explainer-video`

### Grupo H — Publicação & Growth
- **Scripts & Skills:** `rsa-reel/scripts/upload-instagram.py`, `rsa-reel/scripts/upload-youtube.py`, `rsa-reel/scripts/manage-youtube.py`, `ad-creative-testing`, `varg-ad-localize`

---

## 3. Receitas de Combinação (Como Criar Formatos Novos)

| Formato Novo | Stack de Skills Correlacionadas | Resultado Visual |
|---|---|---|
| **1. Tech Story 2D com Personagem** | `stickman-video` + `svg-animations` + `remotion-motion-graphics` + `caption-styles` + `video-sound` | Personagem 2D expressivo reagindo a código/diagramas em tempo real |
| **2. Diorama 3D / Mundo Estilizado** | `iso-diorama-3d` (ou `blender-stylized-npr` + `character-artist`) + `luminous-cosmos-3d` + `transition-craft` | Cenário 3D isométrico/stylized com câmera cinemática + HUD 2D |
| **3. Cartoon / Anime / Stop-Motion** | `anime-style` / `cartoon-style` / `stop-motion-craft-style` + `blender-animation` + `paper-shaders` + `video-sound` | Visual autoral de estúdio (on twos / cel-shaded / papel tátil) |
| **4. Explicação Matemática & IA** | `manim-skill` + `remotion-motion-graphics` + `gsap-choreography` + `caption-styles` | Equações vetoriais estilo 3B1B misturadas com UI moderna |
| **5. Dossiê / Investigação** | `case-file-explainer` + `declassified-dossier` + `maps-and-data-motion` + `lower-thirds` | Estética documental investigativa para YouTube 16:9 ou Reels |

---

## 4. Pipeline Obrigatório de Execução (5 Etapas)

1. **Roteiro, Algoritmo & Hook (`viral-retention-algorithm` + `viral-hooks` + `high-retention-video-script`):** Zero vinheta; hook visual + verbal nos 0–2s; reset de estímulo visual a cada 1.5s; re-hooks a cada 10–15s; gatilho de DM-share/save + final em loop perfeito voltando pro frame 0.
2. **Som Antes da Imagem (`local-ptbr-pro-narration` + `video-sound`):** Escrever para o ouvido em PT-BR (números por extenso, travessões para respiração, 1 arquivo por beat) -> gerar voz local (`Kokoro-82M` via `mlx-audio` + `mlx-whisper` para timestamps) ou `edge-tts` (`WordBoundary`) -> aplicar cadeia vocal FFmpeg (`-14 LUFS`) -> salvar `timings.json` -> travar duração das cenas e ducking da trilha (`>= 10 dB` abaixo da voz).
3. **Construção Visual (Grupos C/D/E/F):**
   - Zona segura `9:16` (`1080x1920`): HUD `top: 108–140px`, conteúdo `paddingBottom: 460–480px`, legendas `bottom: 330–350px` (`maxWidth: 780px`, `gap: "12px 20px"`, pop `<= 1.08`, lead `-2 frames`).
   - Seek-safe: tudo guiado por `useCurrentFrame()`.
4. **Render, Faststart & Inspeção Visual:**
   - `npx tsc --noEmit` -> `npx remotion render <Id> out/<slug>.mp4`.
   - Remux obrigatório para Instagram/Web:
     ```bash
     DYLD_LIBRARY_PATH=node_modules/@remotion/compositor-darwin-arm64 \
       node_modules/@remotion/compositor-darwin-arm64/ffmpeg \
       -y -i out/<slug>.mp4 -c copy -movflags +faststart -shortest out/<slug>-ig.mp4
     ```
   - Renderizar e inspecionar stills (`npx remotion still` + `read_file`) antes de entregar ou postar.
5. **Publicação:**
   - **Instagram (`@britto.dev.mkt`, `@vtxagenda`):** `python3 rsa-reel/scripts/upload-instagram.py publish --file out/<slug>-ig.mp4 --account @britto.dev.mkt --caption "..."`
   - **YouTube (`brittodev`):** `rsa-reel/.venv-yt/bin/python rsa-reel/scripts/upload-youtube.py` / `manage-youtube.py` (capas `1280x720`).
