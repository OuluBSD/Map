# Map

Overview of the public OuluBSD and OuluLinux repositories: what each one is, how they
depend on each other, and where to start. The U++ (Ultimate++) code that used to live in
one monolithic repository (`OuluBSD/ai-upp`) is now split into the repositories below,
each compatible with upstream U++.

AI agents: read [AGENTS.md](AGENTS.md). It is the single entry point; you do not need to
be told about the other repositories separately.

## Layers

Lower layers never depend on higher ones. Within a layer, the order is roughly
"more basic first".

### 0. Toolchain

| Repository | What it is |
|---|---|
| [UppBootstrap](https://github.com/OuluBSD/UppBootstrap) | Zero-dependency `umk` bootstrap: builds the U++ command-line builder and build methods from a plain C++ toolchain. |
| [UppBuilder](https://github.com/OuluBSD/UppBuilder) | Meta-builder and `umk` driver: package redirection, file overlays and patches over pristine upstream U++; dependency analysis. `uppbuilder` builds every repository below. |
| [UppOverlay](https://github.com/OuluBSD/UppOverlay) | Package overlay and profile registry with Portage-style metadata. |
| [gentoo-overlay](https://github.com/OuluLinux/gentoo-overlay) | Gentoo overlay (`dev-cpp/upp` and related). |

Upstream U++ itself is <https://github.com/ultimatepp/ultimatepp>.

### 1. Foundation

| Repository | What it is |
|---|---|
| [BazaarCore](https://github.com/OuluBSD/BazaarCore) | Pristine upstream U++ plus thin patches (`patches/*.patch`, staged by UppBuilder), `Core/Ext`, and foundation packages: Docking, Terminal, PtyProcess, PlotCtrl/PlotLib, Ftp, DropGrid, debuggers, TUI backend, VirtualGui, NetDpy, AMP, Manager, Turtle, Skylark. |

### 1b. Optional 3D layer

| Repository | What it is |
|---|---|
| [UppGeometry](https://github.com/OuluBSD/UppGeometry) | All 3D code: 3D math primitives and cuboid/volume types, spatial trees, cameras, meshes, model pipelines, recorded drawing (`Draw/ProgDraw`), and the optional SDL2/OpenGL `SDL2GUI3D` CtrlCore backend. |

UppGeometry sits beside BazaarCore rather than above every library: a build adds it only when
it uses 3D (`uppbuilder --uppgeometry <dir>` or `-a <dir>/uppsrc`), and default builds do not.
It builds on BazaarCore. The only reverse reference is a flag-gated CtrlCore hook for the
optional `SDL2GUI3D` backend, enabled only when the UppGeometry assembly is selected. New 3D
code goes to UppGeometry, not BazaarCore. (Moving the remaining 3D code out of BazaarCore is
in progress.)

### 2. Libraries

| Repository | What it is |
|---|---|
| [VFS](https://github.com/OuluBSD/VFS) | Hierarchical virtual filesystem, typed node AST, workbench tree template. |
| [SoftScript](https://github.com/OuluBSD/SoftScript) | Multi-language bytecode VM, Python/JS dialects, script runtime. |
| [SoftGraphics](https://github.com/OuluBSD/SoftGraphics) | CPU software rasterizer and virtual graphics device. |
| [SoftPhys](https://github.com/OuluBSD/SoftPhys) | Software physics: cloth, particles, rigid bodies, joints. |
| [SoftAudio](https://github.com/OuluBSD/SoftAudio) | Sound playback, physical-modeling synthesis, instruments, MIDI, sound controls. |
| [SoftVideo](https://github.com/OuluBSD/SoftVideo) | Video playback, recording, capture and streaming pipelines, raster animation. |
| [BasicHtmlRenderer](https://github.com/OuluBSD/BasicHtmlRenderer) | Native HTML/DOM rendering, virtual widgets, simulation bridge. |
| [ArtificialIntelligence](https://github.com/OuluBSD/ArtificialIntelligence) | Classical AI: search, planners, reasoning engines. |
| [SuperIntelligence](https://github.com/OuluBSD/SuperIntelligence) | LLM runtime, SweAgent, prompting chains, agent architectures. |
| [ComputerVision](https://github.com/OuluBSD/ComputerVision) | Real-time computer vision and stereo camera calibration. |
| [CardGameCore](https://github.com/OuluBSD/CardGameCore) | Generic card game engine: cards, game state, card rendering (being extracted from UppGame). |
| [ConvNetCpp](https://github.com/OuluLinux/ConvNetCpp) | ConvNetJS neural networks in U++. |
| [Shaders](https://github.com/OuluBSD/Shaders) | Node-based shader pipelines, ShaderToy GLSL effects and browser. |
| [ProtoVM](https://github.com/OuluBSD/ProtoVM) | Digital logic simulation. |
| [SoftMiles](https://github.com/OuluLinux/SoftMiles) | Miles Sound System compatibility for Linux. |

### 3. Engines, tools and applications

| Repository | What it is |
|---|---|
| [Eon](https://github.com/OuluBSD/Eon) | ECS runtime, reactive dataflow engine, script DSL, visual node studio. |
| [Scene3D](https://github.com/OuluBSD/Scene3D) | 3D scene graph, skeletal animation, map IO, modeling application. |
| [UppXR](https://github.com/OuluBSD/UppXR) | VR/XR runtime, HMD drivers, 3D spatial GUI, headset calibration, Android XRServer. |
| [Gubo](https://github.com/OuluBSD/Gubo) | Procedural voxel and block engine. |
| [UppGame](https://github.com/OuluBSD/UppGame) | Game engines, platformers, launchers, adventure engine. |
| [VisualScript](https://github.com/OuluBSD/VisualScript) | Visual form designer and script IDE studio. |
| [UppDesktop](https://github.com/OuluBSD/UppDesktop) | Desktop suite: desktop models, backends, X11 manager, taskbar, file explorer. |
| [IDE](https://github.com/OuluBSD/IDE) | Modular U++ development environment (DevEnv) built on BazaarCore. |
| [SkylarkManager](https://github.com/OuluBSD/SkylarkManager) | Skylark web application and REST server for project/task management. |
| [Aria](https://github.com/OuluBSD/Aria) | Browser automation, WebDriver and scraping suite. |
| [AgentIPC](https://github.com/OuluLinux/AgentIPC) | Channel message board and mesh for AI agents across machines. |
| [GnuSima](https://github.com/OuluLinux/GnuSima) | SiMA (psychoanalytic decision unit) and the ARSIN simulator in U++. Work in progress: psychic apparatus and GUI are not built yet. Depends on BazaarCore only. |
| [MindTheGame](https://github.com/OuluLinux/MindTheGame) | All-ages Linux desktop movement adventure in C++/Ultimate++, with a headless game core for testing. |

### Knowledge

| Repository | What it is |
|---|---|
| [UppSkillz](https://github.com/OuluBSD/UppSkillz) | Curated, reviewed U++ and Skylark procedures (skills) for people and AI agents. |

## Products inside repositories (incomplete index)

End-user programs, games, and developer or power-user tools that live inside a repository
rather than as their own repository. Library features (widgets, packages) are not listed here.
This index is incomplete and has no roadmap yet; the repository's own README is the reference.

Some programs are one source tree built twice: as a cross-platform GUI window and as a terminal (TUI) program. The same layout and controls run in both, with mainconfigs `GUI` and `GUI TUI`. Screenshots will be added later.

| Product | Category | Repository and path | Status |
|---|---|---|---|
| TuiCommander | Power-user tool (file manager) | [BazaarCore](https://github.com/OuluBSD/BazaarCore) `examples/TUI/TuiCommander` | Working two-pane file manager in the Midnight Commander style. One source for GUI and terminal (TUI) builds. |
| Manager app (GUI/TUI) | Developer tool (project tracker) | [BazaarCore](https://github.com/OuluBSD/BazaarCore) `examples/ManagerApp` | Work in progress. One source with `GUI` and `GUI TUI` mainconfigs: a folder-style view of organisations, repositories, phases, packages and tasks, with quick edits. Both builds compile. |

## Work priority

Open work across repositories is ordered by a shared score: urgency (how soon the task matters)
plus strategy (how much the project matters to the owner's goals). Both are 1-5, and 1 is most
important. The full scales and rules are in `OuluBSD/BazaarCore` `AGENTS.md`, section "Task priority".

### Other public OuluLinux repositories

| Repository | What it is |
|---|---|
| [FOG](https://github.com/OuluLinux/FOG) | Flexible Object Generator, fixed for modern compilers. |
| [Arbase](https://github.com/OuluLinux/Arbase) | Rebasable fork of Ardour with an alternative arranger UI style. |

### Legacy

| Repository | Status |
|---|---|
| [ai-upp](https://github.com/OuluBSD/ai-upp) | The former monolith. Read-only source for extraction; nothing may depend on it. Extracted code records its origin in the target repository. |

## Dependency outline

```
UppBootstrap <- UppBuilder <- BazaarCore <- (every library and application)

BazaarCore <- VFS, SoftScript, BasicHtmlRenderer, SoftAudio, SoftVideo
BazaarCore <- GnuSima
BazaarCore <- UppGeometry   (optional 3D layer; default builds do not add it; SDL2GUI3D requires it)
UppGeometry <- SoftGraphics, SoftPhys, Gubo, Scene3D, ComputerVision, UppXR
SoftScript  <- VisualScript, Aria, ArtificialIntelligence
VFS         <- SuperIntelligence, ArtificialIntelligence, UppDesktop
SuperIntelligence <- IDE, SkylarkManager
Eon <- SoftAudio, VFS, UppGeometry, Gubo, Scene3D, VisualScript (uses)
UppGame <- CardGameCore, Eon, Scene3D, SoftAudio, UppGeometry, VisualScript (uses)
```

Read `A <- B` as "B builds on A". The outline is derived from `.upp` `uses` entries and
is approximate: some examples and tests reach across layers.

## Local checkout layout

Tools and documentation in these repositories assume:

```
~/upp                      upstream U++ checkout (pristine)
~/OuluBSD/<repository>     OuluBSD repositories
~/OuluLinux/<repository>   OuluLinux repositories
```

Paths inside repositories are relative; only these roots are conventional.
