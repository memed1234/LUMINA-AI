# Lumina AI

> A local AI desktop companion with memory, tools, and desktop awareness.  
> **Powered by Alibaba's Qwen** - Advanced open-source language models for intelligent interaction.

<p align="center">
  <img src="docs/lumina-demo.gif" width="700">
</p>

<p align="center">
<strong>Powered by Alibaba Cloud's Qwen | 100% Local Processing | Privacy-First</strong>
</p>

![License](https://img.shields.io/badge/license-GPL--3.0-blue)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%20Linux-green)
![Language](https://img.shields.io/badge/C%2B%2B-17-blue)
![Qt](https://img.shields.io/badge/Qt-6.11.1-brightgreen)
![AI Model](https://img.shields.io/badge/Qwen-Alibaba-orange)
![Status](https://img.shields.io/badge/status-active%20development-orange)

Lumina AI is an AI-powered desktop companion built with native C++17 and Qt6 on top of the Shijima framework. Previously exclusive to Linux environments, Lumina AI has undergone a **complete architectural migration to Native Windows (Win32 API & MinGW 13.1.0)**. Unlike traditional desktop mascots, Lumina can remember conversations, browse the web, manipulate files, execute commands, monitor active windows, and interact with the user's Windows or Linux desktop environment through a persistent animated companion powered by **Alibaba's Qwen** language models running 100% locally.

## Current Capabilities

* Native Windows 10 (MinGW 13.1.0) & Linux cross-platform desktop support
* Zero-glitch physics engine with global mouse grab and real-time swipe velocity vectors
* Realistic mascot throwing physics (*Thrown* action support for left/right directional releases)
* Premium dark glassmorphism context menus and animated high-contrast speech bubbles
* Chat with local LLMs through Ollama (Alibaba Qwen 2.5)
* Maintain conversation memory with automatic AI-driven context summarization
* Search, read, create, and modify files with sandbox protection
* Execute shell commands with safety verification dialogs
* Browse websites and retrieve information
* Detect and react to active windows
* Expose functionality through authenticated local HTTP APIs
* Display dynamic mascot expressions and behaviors
* Voice interaction support via local speech-to-text and AI-driven responses

## Features

* Native C++17 / Qt6 architecture
* Zero-glitch mascot physics & throwing velocity engine
* Windows 10 64-bit native executable (`shijima-qt.exe`) & Linux support
* Dark Glassmorphism UI design system
* Local LLM integration through Ollama (Alibaba Qwen)
* Persistent memory & automatic history summarization subsystem
* Desktop awareness & active window tracking framework
* Authenticated HTTP API integration (`Bearer Token`)
* Extensible tool architecture & confirmation modal dialogs
* Animated mascot engine (Shijima framework)

## Why Lumina?

Most desktop mascots are purely cosmetic.

Lumina combines an animated desktop companion with AI agent capabilities powered by **Alibaba's Qwen**, allowing it to understand context, remember information, interact with files, browse the web, execute commands, and respond to the user's desktop activity.

### Why Qwen?

**Qwen** by Alibaba Cloud is one of the most advanced open-source language model families, offering:

- **Exceptional Performance**: Qwen models consistently rank among top open-source LLMs in benchmarks
- **Multilingual Support**: Native understanding of multiple languages with superior translation capabilities
- **Advanced Reasoning**: Strong mathematical, logical, and code generation abilities
- **Efficient Architecture**: Optimized for both speed and accuracy on consumer hardware
- **Open Source**: Fully transparent and auditable, respecting user privacy and freedom
- **Active Development**: Continuously improved by Alibaba's DAMO Academy research team

Lumina leverages Qwen's capabilities to provide intelligent, context-aware desktop assistance while keeping all processing local to your machine.

## Goals

Lumina AI aims to bridge the gap between traditional desktop mascots and modern AI assistants by combining an interactive animated companion with practical desktop automation and AI capabilities.

## Technology Stack

* **C++17** - High-performance native code
* **Qt6** - Modern cross-platform GUI framework
* **Ollama** - Local LLM inference engine
* **Alibaba Qwen** - Advanced open-source language models
* **HTTP-based Tool System** - Flexible agent architecture
* **Shijima Framework** - Desktop mascot rendering engine
* **Whisper.cpp** - Optimized speech-to-text processing

## Ollama Setup

Lumina AI requires a local Ollama instance and at least one compatible language model.
> **Recommended**: Current releases are specifically optimized for `qwen2.5:1.5b` and `qwen2.5:7b` from **Alibaba's Qwen** family, running through Ollama.
> 
> **Why Qwen?** Qwen models offer exceptional performance-to-size ratio, making them perfect for local deployment while maintaining high-quality responses.

### Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Verify installation:

```bash
ollama --version
```

### Download a Model

Lumina AI is currently configured and optimized for **Alibaba's Qwen** family:

```bash
ollama pull qwen2.5:1.5b
```

**Recommended Qwen Models**:
```bash
# Lightweight — recommended for systems with limited RAM
ollama pull qwen2.5:1.5b

# Higher accuracy — recommended for systems with more resources
ollama pull qwen2.5:7b
```

You can verify the model is installed:

```bash
ollama list
```

### Start Ollama

```bash
sudo systemctl start ollama
```

Or run manually:

```bash
ollama serve
```

Make sure the Ollama API is accessible at:

```text
http://localhost:11434
```


## Requirements

- **OS**: Windows 10 (64-bit) / Linux (Debian/Ubuntu)
- **Qt6**: Development Libraries (Qt 6.11.1+ / Qt6 Widgets, Gui, Core, Multimedia, Network, Concurrent)
- **Compiler**: MinGW 13.1.0 (Windows) / GCC 13+ (Linux) with C++17 support
- **AI Backend**: Ollama (`http://localhost:11434`)
- **Recommended Model**: Alibaba Qwen 2.5 (1.5B/7B)
- **Utilities**: `xdotool` (Linux desktop interaction) / Windows Cryptography API (`-lbcrypt`)
- **Optional**: NVIDIA GPU for faster inference (CUDA support via Ollama)

## Installation & Building

### Windows 10 (MinGW 13.1.0 + Qt 6.11.1)

```powershell
# 1. Open PowerShell and set toolchain environment variables
$env:PATH = "C:\Qt\6.11.1\mingw_64\bin;C:\Qt\Tools\mingw1310_64\bin;C:\Qt\Tools\CMake_64\bin;" + $env:PATH

# 2. Clone repository with all recursive submodules
git clone --recursive https://github.com/Lumina403/LUMINA-AI.git
cd LUMINA-AI

# 3. Synchronize submodules
git submodule sync --recursive
git submodule update --init --recursive --force

# 4. Compile with parallel MinGW build
mingw32-make -j4

# 5. Run Lumina AI Desktop Mascot
.\shijima-qt.exe
```

### Linux (GCC + Qt6)

```bash
# 0. Install dependencies
sudo apt install xdotool build-essential qt6-base-dev qt6-multimedia-dev

# 1. Clone repository with submodules
git clone --recursive -j$(nproc) https://github.com/Lumina403/LUMINA-AI.git
cd LUMINA-AI

# 2. Synchronize submodules
git submodule sync --recursive
git submodule update --init --recursive --force

# 3. Generate Qt6 MOC
/usr/lib/qt6/libexec/moc ShijimaManager.hpp -o ShijimaManager.moc

# 4. Compile and Run
CONFIG=release make -j$(nproc)
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$(pwd)
./shijima-qt
```
## Screenshots

### Chat Interface
![Chat](docs/chat.png)

### File Operations
![Files](docs/files.png)

### Desktop Awareness
![Desktop](docs/desktop.png)

## Credits

Lumina AI is built on top of the Shijima-Qt framework and extends it with AI-powered desktop interaction, memory systems, tool execution, automation, web browsing, and local LLM integration.

### AI Model

- **Alibaba Qwen** - Advanced open-source language models by Alibaba Cloud's DAMO Academy
  - Qwen2.5 series: Exceptional performance for local deployment
  - Multilingual support and advanced reasoning capabilities
  - Open weights with permissive licensing

### Core Technologies

- **Shijima-Qt** - Desktop mascot rendering framework
- **libshimejifinder** - Mascot data discovery and loading
- **Qt6** - Cross-platform application framework
- **Ollama** - Local LLM inference engine
- **Whisper.cpp** - Efficient speech-to-text processing

Special thanks to the original Shijima-Qt and libshimejifinder contributors for providing the foundation that made this project possible.

AI architecture, agent systems, integrations, and additional functionality developed by Azkiah Darojah.

## License

Lumina AI is licensed under the GNU General Public License v3.0 (GPL-3.0).

As Lumina AI incorporates and extends GPL-licensed software from the Shijima-Qt ecosystem, all redistributed versions and derivative works must comply with the GPL-3.0 license terms.

## Project Status

Lumina AI is currently under active development. Features, APIs, and agent capabilities may change between releases.

## Roadmap
- [x] Local LLM integration
- [x] Memory system
- [x] File operations
- [x] Desktop awareness
- [x] Command execution
- [x] Web browsing
- [x] Multi-model support
- [x] Voice interaction
- [x] Improved agent autonomy
- [x] Additional desktop integrations

## Architecture

Lumina AI consists of three primary layers:

- **Mascot Layer** (Shijima-based rendering and interactions)
- **Agent Layer** (memory, reasoning, and tool orchestration powered by Alibaba Qwen)
- **Integration Layer** (file operations, web access, command execution, and desktop awareness)

All AI inference is performed locally through Ollama-compatible language models, with **Alibaba's Qwen** being the recommended model family for optimal performance and accuracy.

```
[ User Input ] ──> (Qt6 UI) ──> (Mascot Engine) ──> (AI Agent Core)
                                                           │
                                             ┌─────────────┴─────────────┐
                                             ▼                           ▼
                                      [Memory Check]           [Ollama / Qwen API]
                                             │                           │
                                             └─────────────┬─────────────┘
                                                           ▼
                                                   [Parser / Reasoning]
                                                           │
                                        ┌──────────────────┴──────────────────┐
                                        ▼                                     ▼
                               (Direct Answer)                          (Tool Call Request)
                                        │                                     │
                                        │                         [Desktop Integration Layer]
                                        │                         (Files / Web / Commands/etc)
                                        │                                     │
                                        │                             [Return Result]
                                        │                                     │
                                        └──────────────────┬──────────────────┘
                                                           ▼
                                                    [Final Response]
                                                           │
                                          ┌────────────────┴────────────────┐
                                          ▼                                 ▼
                                 (Show Chat Bubble)                 (Mascot Emotion/State)
```

---

<p align="center">
<strong>Powered by Alibaba Qwen | Local AI for Everyone</strong>
</p>
