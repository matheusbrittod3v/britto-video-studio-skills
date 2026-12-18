# Britto Video Studio Skills Pack

Coleção curada com **300+ Agent Skills** para agentes de código (Antigravity, Claude Code, Cursor, Codex) criarem **vídeos, Reels, Shorts e animações 2D/3D 100% via código, scripts e motores de renderização** — com narração PT-BR local, design sonoro `-14 LUFS`, legendas cinéticas e retenção viral.

## Ponto de Entrada Principal (Orquestrador)

Comece sempre lendo a skill central:
- **`skills/video-studio-orchestrator/SKILL.md`** — Orquestrador obrigatório com o pipeline em 5 etapas, regras de segurança de zona `9:16`, mapa de correlações entre grupos de skills e o formato proprietário **Assinatura Britto Studio**.

## Principais Grupos Incluídos

- **Direção, Roteiro & Algoritmo Viral:** `viral-retention-algorithm`, `viral-hooks`, `viral-instagram-reels`, `viral-youtube-shorts`, `high-retention-video-script`
- **Narração PT-BR Local & Mixagem:** `local-ptbr-pro-narration` (Kokoro-82M / `mlx-audio`, Qwen3-TTS, Chatterbox, cadeia vocal FFmpeg `-14 LUFS`), `video-sound`, `sound-design-foley`, `audio-mixing-mastering`
- **Personagens 2D, Vetor, Lottie/Rive & Canvas:** `2d-character-rig-animation`, `stickman-video`, `svg-animations`, `motion-design`, `claude-lottie-skill`, `procedural-canvas-animation`
- **3D, Rigging & Mundos (Blender & Three.js):** `character-artist`, `blender-character-rigging`, `blender-animation`, `threejs-cinematic-scenes`, `iso-diorama-3d`, `luminous-cosmos-3d`, `anime-style`, `cartoon-style`
- **Motores de Renderização & Pós:** `remotion-motion-graphics`, `remotion-video`, `manim-skill`, `gsap-choreography`, `motion-canvas`, `caption-styles`, `transition-craft`, `ffmpeg-skill`

## Como Instalar no Seu Projeto

Copie a pasta `skills/` para `.agents/skills/` no seu workspace:

```bash
git clone https://github.com/Matheusbrito77/britto-video-studio-skills.git
mkdir -p .agents/skills
cp -R britto-video-studio-skills/skills/* .agents/skills/
```

Depois peça ao seu agente:
> *"Leia `video-studio-orchestrator/SKILL.md` e crie um Reel 9:16 100% em código sobre [seu tema]."*
