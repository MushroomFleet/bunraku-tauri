# BUNRAKU

[![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)](https://github.com/MushroomFleet/bunraku-tauri)
[![Tauri](https://img.shields.io/badge/Tauri-2.x-FFC131.svg?logo=tauri)](https://tauri.app/)
[![React](https://img.shields.io/badge/React-19.1-61DAFB.svg?logo=react)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-0.180-000000.svg?logo=three.js)](https://threejs.org/)

> A desktop 3D avatar chat application that brings your own characters to life with AI-powered conversation, emotion-aware animations, cinematic cameras, and multi-avatar formations. Named after the traditional Japanese puppet theater art form, Bunraku turns imported GLB models into expressive digital puppets that react to conversation in real time.

Bunraku is a standalone Windows desktop app — no browser, no server hosting, no cloud dependency for the 3D engine. You bring your own 3D character models, animation clips, and skin variants through the built-in GLB Manager, connect to a local or cloud LLM, and have animated conversations with your characters on screen.

## Installation

### Recommended: MSI Installer (Windows)

The easiest way to get started is the pre-built MSI installer:

1. Download `Bunraku-v2.0.0.zip` from the [Releases](https://github.com/MushroomFleet/bunraku-tauri/releases) page
2. Extract the ZIP and run the `.msi` installer
3. Follow the prompts — Bunraku installs to your Programs directory
4. Launch **Bunraku** from the Start Menu or desktop shortcut

No additional runtime or framework installation is required. The MSI bundles everything needed.

### System Requirements

- Windows 10/11 (x64)
- GPU with WebGL 2.0 support
- 4GB RAM minimum
- Disk space: ~450MB for the app (includes Supertonic 2 neural TTS models), plus space for your imported GLB assets

## What You Need to Bring

Bunraku ships with no bundled 3D models. You provide your own content:

- **A rigged character model** (.glb format) — this is your avatar mesh. Any humanoid-rigged GLB with a standard skeleton will work. Models from Mixamo, ReadyPlayerMe, VRoid, or custom Blender exports are all compatible.
- **Animation clips** (.glb format, optional) — standalone animation files for idle, thinking, talking, and emoting states. Mixamo is a great free source for these.
- **Skin variants** (.glb format, optional) — texture/material variations of your character model for quick appearance switching.
- **An LLM provider** — either [Ollama](https://ollama.com) running locally (free) or an [OpenRouter](https://openrouter.ai) API key for cloud models.

## Getting Started

1. **Launch Bunraku** — the app opens showing a green placeholder cube (no model loaded yet)
2. **Import a mesh** — click the GLB Manager button (cube icon) in the menu bar, go to the Meshes tab, and import your character GLB. It will auto-select as the active avatar.
3. **Import animations** — in the GLB Manager Animations tab, import idle animation GLBs. They will appear in the animation playlist immediately.
4. **Configure AI** — click the Settings button (gear icon), choose an LLM provider (Ollama for local, OpenRouter for cloud), select a model, and enter any required API keys.
5. **Start chatting** — type a message in the chat input and press Enter. Your avatar will respond with emotion-aware animations and optional text-to-speech.

## Features

### AI Chat

- **LLM Providers**: Ollama (local, free) and OpenRouter (cloud, paid)
- **Streaming Responses**: Real-time token streaming with live display
- **Emotion Detection**: The AI tags responses with emotions — your avatar reacts with mood-appropriate animations (happy, sad, surprised, confused, angry, sarcastic)
- **Text-to-Speech**: Three providers — Browser SAPI, DJZ-VibeVoice, and Supertonic 2 (on-device neural TTS) — with synchronized jaw movement via morph targets
- **System Prompts**: Built-in character presets or write your own custom system prompt
- **Conversation History**: Full transcript persisted across sessions with export/import

### Supertonic 2 — On-Device Neural TTS (v2.0.0)

Bunraku v2.0.0 adds [Supertonic 2](https://huggingface.co/Supertone/supertonic-2), a high-quality neural text-to-speech engine that runs entirely on your machine — no cloud service, no API key, no internet required after initial setup.

**Voice Options:**
- 10 distinct voices — 5 male (M1–M5) and 5 female (F1–F5)
- 5 languages — English, Korean, Spanish, Portuguese, French

**Controls:**
- **Quality Steps** (1–10) — higher values produce clearer speech but take longer to generate
- **Speed** (0.5x–2.0x) — adjust how fast the voice speaks

**How to enable:**
1. Open **Settings** (gear icon)
2. Scroll to **TTS Provider** and select **Supertonic 2**
3. Models load automatically on first selection (~267MB download, one-time only)
4. Choose a voice style and language, then start chatting

The MSI installer bundles all models so you can use Supertonic 2 immediately without any download. Speech summaries of long responses use your selected persona/system prompt, so the spoken output stays in character.

### GLB Manager

The GLB Manager is the central hub for all your 3D content. Open it from the cube icon in the menu bar.

**Meshes Tab** — Import rigged character models (.glb). Each imported mesh appears in the Avatar dropdown on the menu bar. You can rename meshes and remove them at any time. Associated skins and mesh-specific animations are cleaned up automatically on removal.

**Animations Tab** — Import standalone animation clips (.glb) organized by state:
- **Idle** — ambient loops, dances, breathing — played when the avatar is waiting
- **Intro** — entrance animations played on avatar load
- **Thinking** — played while the AI generates a response
- **Talking** — played during text-to-speech playback
- **Emoting** — emotion-specific reactions triggered by AI sentiment analysis

Each animation can be associated with a specific mesh, or left as global (available to all meshes). Toggle **Global Animations** to let any animation play on any mesh regardless of association.

**Skins Tab** — Import texture-variant GLB files. Each skin is linked to a specific mesh and appears in the Skin dropdown when that mesh is selected. Useful for outfit changes, color variants, or seasonal looks.

All imported assets are stored locally in your AppData directory and persist between sessions. The files are never uploaded anywhere.

### Animation System

Bunraku uses a priority-based animation system:

1. **Manual Override** — select a specific clip from the Animation Picker dropdown
2. **State-Based Selection** — random selection from the appropriate playlist (idle, thinking, talking, emoting) based on conversation state
3. **Embedded Fallback** — if no imported animations exist for a state, the avatar falls back to animations embedded in the mesh GLB itself

Press the **Next Animation** button (play icon) to cycle through idle animations manually. In formation mode with sync enabled, the leader avatar picks the animation and all followers match.

### Cinematic Camera System

Three camera types activate automatically during idle periods:

- **Orbit** — circular rotation around the scene with configurable speed, height, and radius
- **Pan** — cinematic low-angle tracking shot that oscillates left-right
- **Zoom** — approaches a target avatar from corner positions with dynamic FOV

Use the **CAMS** dropdown in the menu bar to switch between Auto (sequential cycling) or lock to a single camera type. Cameras interrupt instantly when you send a message.

### Formations

Arrange up to 16 avatars in preset formations: Solo, Line, Triangle, Square, and Circle. Adjust avatar count, spacing, and animation sync from the Formation controls (people icon in the menu bar). When animation sync is enabled, all avatars play the same animation in unison.

### Scene & Lighting

Choose from scene presets including Black Void, Sunset Sky, Night City, Desert Landscape, Moonlit Forest, Ocean Depths, Volcano Lair, and Transparent mode. Transparent mode removes the background entirely for use with OBS or other compositing tools (green-screen style).

Lighting is fully configurable per scene: ambient, directional, point, and spot lights with adjustable intensity, color, and shadows.

### Camera Presets

Quick-access camera angles: Close-up, Medium, Full Body, and Dramatic — with smooth animated transitions and configurable easing curves.

## Menu Bar Controls

From left to right:

| Button | Function |
|--------|----------|
| Settings (gear) | LLM provider, API keys, system prompts, TTS provider (Browser/DJZ/Supertonic), performance |
| Scene Controls (eye) | Scene presets, lighting, camera presets |
| Formation (people) | Formation layout, avatar count, spacing, sync |
| GLB Manager (cube) | Import and manage meshes, animations, skins |
| Chat Toggle (speech bubble) | Show/hide the chat panel for full-screen 3D |
| Next Animation (play) | Cycle to next idle animation |
| CAMS dropdown | Camera mode: Auto / Orbit / Pan / Zoom |
| Avatar dropdown | Select active character model |
| Skin dropdown | Select skin variant for current avatar |
| Animation Picker | Manually select a specific animation clip |

## Tips

- Use **Ollama** for free local AI — install from [ollama.com](https://ollama.com) and pull a model (e.g., `ollama pull llama3.2`) before connecting
- **Mixamo** ([mixamo.com](https://www.mixamo.com)) is a free source of rigged characters and animation clips in FBX format — convert to GLB using Blender or an online converter
- The chat panel can be collapsed to give the 3D scene full screen — great for streaming or recording
- Animation files work best when they use a compatible skeleton hierarchy (matching bone names) as your mesh
- Performance scales with avatar count — reduce formation size if frame rate drops below 30fps
- The Y-Offset slider in Settings adjusts avatar height if the model's pivot point isn't at ground level
- All data stays local — conversation history, API keys, and imported assets are stored in your Windows AppData directory

## Credits

**Created by Drift Johnson ([@MushroomFleet](https://github.com/MushroomFleet))**

Built with React Three Fiber, Three.js, Tauri v2, Zustand, and React Spring.

## Citation

### Academic Citation

If you use this codebase in your research or project, please cite:

```bibtex
@software{bunraku,
  title = {Bunraku: 3D Animated Avatar Chat Interface with AI-Powered Emotion Detection},
  author = {Drift Johnson},
  year = {2025},
  url = {https://github.com/MushroomFleet/bunraku-tauri},
  version = {2.0.0}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
