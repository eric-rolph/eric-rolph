# Hi, I'm Eric Rolph

I build offline AI tools, ESP32 and Raspberry Pi hardware, GPU graphics and Blender physics add-ons, bipedal robotics software, and browser synths and games.

Website: **[ericrolph.com](https://ericrolph.com)** | Hugging Face: **[eric-rolph](https://huggingface.co/eric-rolph)**

---

### Hardware, Embedded & Edge AI
| Project | What it does | Stack |
|---|---|---|
| **[esp32-radar-tracker](https://github.com/eric-rolph/esp32-radar-tracker)** | Real-time 24 GHz mmWave radar motion tracker (HLK-LD2450 + SSD1306 OLED) with Alien Motion Tracker visuals and browser **[Live Radar Scope](https://eric-rolph.github.io/esp32-radar-tracker/)** | ESP32-S3, Arduino C++, CircuitPython, Web Serial |
| **[esp-vocat-voice-assistant](https://github.com/eric-rolph/esp-vocat-voice-assistant)** | Direct-to-OpenAI Realtime API voice assistant on Espressif VoCat / Echo Ear with no proxy server | ESP32-S3, ESP-IDF, C++, WebSocket |
| **[pi5-local-voice-assistant](https://github.com/eric-rolph/pi5-local-voice-assistant)** | Offline voice assistant (Parakeet ONNX STT, streaming Ollama, Piper/Kitten TTS) with Voice Bonnet and RGB LEDs | Raspberry Pi 5, Python, ONNX, Ollama |
| **[memento-remem](https://github.com/eric-rolph/memento-remem)** | Offline scene-addressed, gesture-gated visual recall camera for the Adafruit MEMENTO | CircuitPython, ESP32-S3, Adafruit MEMENTO |
| **[open-ambilight-classic](https://github.com/eric-rolph/open-ambilight-classic)** | **Open Ambilight Classic**: browser/PWA Ambilight screen sync, MSI/ASUS motherboard WebHID ARGB, USB Adalight/WLED strip control, 43 scenes, and 3D stage designer (**[Live App](https://eric-rolph.github.io/open-ambilight-classic/)**) | TypeScript, Web Serial, WebHID, Three.js, Vite |
| **[magtag](https://github.com/eric-rolph/magtag)** | Offline e-paper air quality and weather monitor (PM2.5, BME280, NowCast AQI, persistent history) | CircuitPython, Adafruit MagTag |
| **[m5stack-atom-echo-voice-assistant](https://github.com/eric-rolph/m5stack-atom-echo-voice-assistant)** | Bare-metal OpenAI Realtime voice assistant for the M5Stack ATOM Echo | ESP32, ESP-IDF, C |

### 3D Graphics, Blender Physics & Networking
| Project | What it does | Stack |
|---|---|---|
| **[open-ambilight](https://github.com/eric-rolph/open-ambilight)** | **Open Ambilight Studio 6**: browser 3D volumetric lighting console, video walls, camera followspot tracking, and DMX/Art-Net/sACN output (**[Live Studio](https://eric-rolph.github.io/open-ambilight/)** · **[Nightfall Showcase](https://eric-rolph.github.io/open-ambilight/showcase.html)** · **[Wall Studio](https://eric-rolph.github.io/open-ambilight/walls.html)** · **[Followspot Desk](https://eric-rolph.github.io/open-ambilight/follow.html)**) | TypeScript, WebGL 2, GLSL, DMX/Art-Net/sACN, Node.js |
| **[packet-highway](https://github.com/eric-rolph/packet-highway)** | 3D network traffic and Wireshark `.pcap` visualizer where packets drive down a divided highway by protocol | Python, FastAPI, Scapy, Three.js |
| **[st-flip-blender](https://github.com/eric-rolph/st-flip-blender)** | Large-time-step FLIP liquid simulation add-on for Blender 4.2+/5 (SIGGRAPH 2026 implementation + differentiable Warp R1–R3 research) | Python, CUDA, Warp, Blender |
| **[unwrap-variations](https://github.com/eric-rolph/unwrap-variations)** | UV unwrapping add-on for Blender 4/5 that generates candidate unwraps, scores stretch and distortion, and breeds variations | Python, Blender |
| **[gpu-shape-morphing](https://github.com/eric-rolph/gpu-shape-morphing)** | 64 moving typographic prints across 16 WebGL 2 experiments, rendered analytically from Bezier glyph outlines (**[Live Demo](https://eric-rolph.github.io/gpu-shape-morphing/)**) | WebGL 2, GLSL, JavaScript |
| **[strange-attractor-lab](https://github.com/eric-rolph/strange-attractor-lab)** | Interactive De Jong strange attractor with Web Worker 2D density fields, WebGL 2 3D delay orbits, and morph views (**[Live Demo](https://strange-attractor-lab.ericrolph.workers.dev/)**) | TypeScript, Web Workers, WebGL 2, Cloudflare Workers |

### Robotics, Simulation & AI Tools
| Project | What it does | Stack |
|---|---|---|
| **[microduck-robot-brain](https://github.com/eric-rolph/microduck-robot-brain)** | Autonomous control stack for the Pollen Robotics Microduck biped and **Universal DuckMotion v7** ONNX motion controller for mocap, `.bvh`, and video retargeting (**[Live Showcase](https://huggingface.co/spaces/SilentMrE/microduck-universal-duckmotion-showcase)** · **[HF Model](https://huggingface.co/SilentMrE/microduck-universal-duckmotion)**) | Python, C++20, MuJoCo, ONNX |
| **[beamng-mcp](https://github.com/eric-rolph/beamng-mcp)** | Local MCP server for BeamNG.drive with 66 tools, native BeamNG MCP parity, level and visual QA, and GPU vision | Python, Lua, MCP |
| **[llm-benchmark](https://github.com/eric-rolph/llm-benchmark)** | Deterministic local LLM eval suite across 9 backends (Ollama, LM Studio, vLLM, llama.cpp, and more) with 119 tasks, 21 scoring modes, pass@k, diffs, and Arena ELO | Python |
| **[foley-forge](https://github.com/eric-rolph/foley-forge)** | On-device VLM auto-foley, loudness/auto-duck mix engine, talking-head toolkit, Highlight/Shorts extractor, and local Cue Review UI for Resolve, Premiere, and FCP | Python, Local VLM, FFmpeg |
| **[aural-archive](https://github.com/eric-rolph/aural-archive)** | Local audio transcription (`faster-whisper`, Silero VAD, `google-genai`) and audio archival tools | Python |
| **[antigravity-ssd-guard](https://github.com/eric-rolph/antigravity-ssd-guard)** | Plugin, hooks, and disk-write auditor that stops Google Antigravity's `LogProgress` bug from thrashing your SSD | Python |
| **[nv-maser-twin](https://github.com/eric-rolph/nv-maser-twin)** & **[nv-maser-hardware](https://github.com/eric-rolph/nv-maser-hardware)** | Physics digital twin, RL active magnetic shimming controller, and open hardware design for a handheld NV-diamond maser MRI probe | PyTorch, NumPy, KiCad, RF/Magnetics |

### Browser Synths, Astronomy & Games
| Project | What it does | Stack |
|---|---|---|
| **[an-fsq7-sage-simulator](https://github.com/eric-rolph/an-fsq7-sage-simulator)** | Cold War SAGE air-defense console game (**SAGE · Direction Center**, *Thirteen Days* campaign) with radar scope, light gun, and tactical vectors (**[Play Live](https://eric-rolph.github.io/an-fsq7-sage-simulator/)**) | JavaScript, HTML5 Canvas, Web Audio, Python, Reflex |
| **[night-shift-atc](https://github.com/eric-rolph/night-shift-atc)** | 1963 Boston air traffic control game where you draw routes, sequence runways, and work the night shift (**[Play Live](https://eric-rolph.github.io/night-shift-atc/)**) | JavaScript, HTML5 Canvas |
| **[Throughput-The-Inference-Grid](https://github.com/eric-rolph/Throughput-The-Inference-Grid)** | Data-center and AI inference network sim with live traffic, batch jobs, and outage recovery (**[Data Center](https://throughput-the-inference-grid.ericrolph.workers.dev/)** · **[Encore](https://throughput-the-inference-grid.ericrolph.workers.dev/encore/)** · **[Orbital Factory](https://throughput-the-inference-grid.ericrolph.workers.dev/factory.html)** · **[Unity Classic](https://throughput-the-inference-grid.ericrolph.workers.dev/classic/)**) | JavaScript, Unity WebGL, C#, Cloudflare Workers |
| **[muta-brawl](https://github.com/eric-rolph/muta-brawl)** | Single-player arcade fighter and monster breeder: climb six arenas, steal a gene per win, and cash out or risk the run (**[Play Live](https://muta-brawl.pages.dev)**) | JavaScript, HTML5 Canvas, Cloudflare Pages |
| **[lunar-visibility](https://github.com/eric-rolph/lunar-visibility)** | Global lunar crescent visibility map (Yallop q and Odeh V criteria) with an interactive **First-Person Sky Finder** horizon view (**[View Live](https://lunar-visibility.pages.dev)**) | TypeScript, Cloudflare Pages & Workers |
| **[arp-2600-studio](https://github.com/eric-rolph/arp-2600-studio)** | ARP 2600 semi-modular synth, MIDI, and varispeed tape studio (**[Play Live](https://arp-2600-studio.ericrolph.workers.dev)**) | Web Audio, JS, Cloudflare Workers |
| **[tonto-studio](https://github.com/eric-rolph/tonto-studio)** | Five-cabinet TONTO modular synthesizer with cross-patching (**[Play Live](https://tonto-studio.ericrolph.workers.dev/)**) | Web Audio, JS, Cloudflare Workers |
| **[prism-game](https://github.com/eric-rolph/prism-game)** | Geometric light-refraction roguelite (PRISM 2.0) (**[Play Live](https://prism.ericrolph.workers.dev/)**) | Rust, WebAssembly, Cloudflare Workers |
| **[serverless-time-trial-racing-game](https://github.com/eric-rolph/serverless-time-trial-racing-game)** | Async time-trial sim racer with deterministic C17 Box3D/WASM physics and server-side lap replay verification (**[Play Live](https://sttr-referee.ericrolph.workers.dev)**) | C17, Rust, WASM, Cloudflare Workers |
| **[orbital-artillery](https://github.com/eric-rolph/orbital-artillery)** | Local-multiplayer WebRTC 2D orbital artillery (TV screen + smartphone gamepads via Durable Objects) | JS, WebRTC, Cloudflare Workers |
