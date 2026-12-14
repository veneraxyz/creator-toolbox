<div align="center">

<img src="assets/banner-pixel.svg" alt="Creator Toolbox, open source tools tested on CPU" width="100%"/>

</div>

# Creator Toolbox

A field-tested catalog of 28 open source video tools, installed and smoke-tested one by one on a CPU-only Linux VM in December 2026. Every entry below links to the original project. This repo does not bundle their code, it records what actually worked, what needs a GPU or API key, and what to watch out for.

**Result: 15 done, 12 partial, 1 blocked (macOS only).** Partial almost always means the code installs and runs, but the model weights are large, gated, or need a GPU or an API key to be useful.

Maintained by [Bintang Fajar](https://github.com/veneraxyz), designer and builder from Indonesia. See also [remotion-voxcpm](https://github.com/veneraxyz/remotion-voxcpm), local VoxCPM2 narration for Remotion.

## Voice and sound

| Tool | What it does | Status |
|---|---|---|
| [index-tts](https://github.com/index-tts/index-tts) | Zero-shot text to speech | Partial, 4.3 GB weights, wants about 6 GB VRAM |
| [MuseTalk](https://github.com/TMElyralab/MuseTalk) | Real-time lip sync talking heads | Partial, about 5.8 GB weights |
| [whisperX](https://github.com/m-bain/whisperX) | Speech transcription with word timing | Works, verified end to end on Indonesian audio with cached large-v3-turbo |
| [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) | Speech denoising | Done, real-time on CPU |
| [ACE-Step](https://github.com/ACE-Music/ACE-Step) and [ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5) | Music generation | Partial, 10 GB weights |
| [stable-audio-tools](https://github.com/Stability-AI/stable-audio-tools) | Sound and music generation | Partial, 15.7 GB gated weights |

## Cut and caption

| Tool | What it does | Status |
|---|---|---|
| [FunClip](https://github.com/modelscope/FunClip) | Clip long video by transcript | Partial, ASR weights pending |
| [auto-editor](https://github.com/WyattBlue/auto-editor) | Automatic silence and motion cutting | Done, official binary verified |
| [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Agent skill wrapping ffmpeg | Done, 94 capabilities checked |
| [PySceneDetect](https://github.com/Breakthrough/PySceneDetect) | Scene cut detection | Done, 564 FPS on test clip |
| [VideoLingo](https://github.com/Huanshere/VideoLingo) | Video translation and dubbing | Partial, needs ASR weights and an LLM API key |
| [openshorts](https://github.com/mutonby/openshorts) | Long video to vertical shorts | Partial, backend works, clipping needs API keys |
| [pyCapCut](https://github.com/GuanYixuan/pyCapCut) | Generate CapCut drafts from Python | Done, tests pass, drafts open in CapCut |

## Pro editors, MCP servers

| Tool | What it does | Status |
|---|---|---|
| [Editroom](https://github.com/robbietilton/Editroom) | Native macOS editor with MCP | Blocked here, macOS only |
| [davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) | Control DaVinci Resolve from an agent | Partial, servers verified, live use needs Resolve |
| [Adobe_Premiere_Pro_MCP](https://github.com/hetpatel-11/Adobe_Premiere_Pro_MCP) | Control Premiere Pro from an agent | Partial, needs Premiere and the CEP bridge |
| [fcp-mcp-server](https://github.com/DareDev256/fcp-mcp-server) | Control Final Cut Pro from an agent | Partial, needs Final Cut Pro on a Mac |

## Footage

| Tool | What it does | Status |
|---|---|---|
| [video2x](https://github.com/k4yt3x/video2x) | AI video upscaling | Partial, CLI verified, upscaling needs Vulkan GPU |
| [sam2](https://github.com/facebookresearch/sam2) | Segment anything in video | Done, tiny checkpoint inference verified on CPU |
| [oil-cover](https://github.com/oil-oil/oil-cover) | Video cover generation skill | Done, tests pass, script mode needs an API key |

## Motion and skills

| Tool | What it does | Status |
|---|---|---|
| [claude-animated-short-film](https://github.com/sonlovinbot-team/Muse-animated-short-film) | Animated short film pipeline skill | Done |
| [remotion skills](https://github.com/remotion-dev/skills) | Official Remotion agent skills | Done |
| [motion-design-skill](https://github.com/LottieFiles/motion-design-skill) | Motion design principles skill | Done |
| [vibe-motion skills](https://github.com/vibe-motion/skills) | 17 motion skills | Done, note the project is unmaintained |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | HTML to video rendering | Done, full render verified |

## Infra

| Tool | What it does | Status |
|---|---|---|
| [awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 28 general agent skills | Done |
| [MuseLink](https://github.com/Aenvo/MuseLink) | Link your PC to your agent | Done, official AppImage checksum verified, GUI runs on your PC |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) | The foundation of everything above | Done, 8.1.2 |

## Lessons from the install run

- CPU-only is fine for cutting, captioning, denoising, scene detection, and rendering. Voice cloning, music generation, and upscaling want a GPU.
- Pre-install CPU builds of PyTorch before installing projects that pin CUDA builds, or pip will quietly download gigabytes of CUDA wheels.
- Several projects need older Python versions. A version manager like uv saves hours.
- Check checksums on release binaries when the project publishes them. MuseLink and video2x both passed.
- Read install scripts before running them, and never pipe a remote script straight into a shell.

## License

This catalog is MIT licensed. Each linked tool keeps its own license, check the original repository before commercial use.
