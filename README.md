PolyJabber
PolyJabber is an open-source, 100% offline edge AI system and real-time two-way speech-to-speech translator built around salvaged local hardware, compact on-device AI models, and a self-hosted Wi-Fi mesh network.


Core Mission & Philosophy
PolyJabber provides an adaptable hardware and software blueprint that anyone can deploy using on-hand or salvaged hardware without cloud dependencies, internet connectivity, or vendor lock-in.

100% Offline & Private: Zero cloud dependencies for inference, routing, or control. All audio and telemetry stay strictly local.
Self-Hosted Wi-Fi Mesh: Clients and servers form an autonomous local wireless mesh, extending range without extra infrastructure and routing translation traffic over the shortest hop.
"Every PolyJabber Is a PolyJabber": Every client node operates autonomously when standalone and dynamically scales up its intelligence when connected to a local server over the mesh.
The Gram Strategy: Inspired by the Mazda MX-5 Miata's weight-saving philosophy, PolyJabber strips away unnecessary OS services, UI layers, and standby power draws so compact hardware delivers ultra-low-latency performance.


System Architecture Overview
Server Nodes (Headless Android / Termux): Repurposed smartphones and ARM devices stripped of bloatware via ADB, running local quantized models permanently in RAM inside Termux:
Harpy Tier (Baseline): Salvaged Android ARM devices with ≥ 4 GB RAM running sub-1B parameter models.
Jinx Tier (Mid-Range): Mid-range Android ARM devices with 6–8 GB RAM running 2B–4B parameter models for faster speech-to-speech translation and richer conversational workflows.
Client Nodes (ESP32 / ESP32-S3): Ultra-low-power edge nodes featuring two-tier power management (1-week passive monitoring target via MOSFET power-gated audio rails, Bosch BME280 forced-mode sensing, Swee Sunload proximity interrupts, and local VAD/wake-word buffering).
Dual-Mode Operation:
General Edge Mode (Default): Runs user-defined local workflows—desk assistants, room presence/pet alerts, environmental/plant monitoring, home automation, or interactive toys.
Translation Mode (High-Speed Override): Prioritizes network-wide compute and bandwidth for automatic language detection, paired locking, and per-token streaming two-way voice translation.


Repository Structure
PolyJabber/
├── .github/          # Issue templates, pull request template, and CI workflows
├── docs/             # Architecture specs, hardware/software design, setup, and roadmap
├── hardware/         # Schematics, PCB layouts, CAD enclosures, and Bill of Materials
├── firmware/         # Embedded ESP32 FreeRTOS firmware, HAL drivers, and mesh transport
├── software/         # Host/Termux server runtime, speech-to-speech pipeline, and CLI/SDK
├── scripts/          # ADB debloating, setup, linting, and benchmarking automation
├── examples/         # Sample configurations, automation workflows, and translation demos
├── archive/          # Superseded v0.1.0 / v0.1.1 scaffolds and deprecated Polyglot files
├── CHANGELOG.md      # Version history and notable changes
├── CODE_OF_CONDUCT.md# Community standards and expectations
├── CONTRIBUTING.md   # Guidelines for contributors
├── LICENSE           # MIT License
├── README.md         # Project overview and quick start
├── SECURITY.md       # Security policy and vulnerability reporting
└── .gitignore        # Git ignore rules


Quick Start
Review the Architecture: Read docs/ARCHITECTURE.md for system design, mesh topology, and server/client tiers.
Prepare Hardware & Firmware: Follow docs/CLIENT_DESIGN.md and docs/GETTING_STARTED.md to configure your ESP32 client and salvaged Android/Termux server.
Explore Examples: Check examples/ for sample voice translation and local automation configurations.
