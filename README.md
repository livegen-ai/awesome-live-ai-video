# Awesome Live AI Video [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A field guide to moving from a camera or reference image to a live output. Maintained by [LiveGen](https://livegen.ai/). Our own entries are labeled. Inclusion indicates a useful workflow, with no implied endorsement or benchmark ranking.

For a first test, pick a capture method, check the output in a second app and record a short private rehearsal. A fast demo on a recorded clip tells you little about end-to-end delay.

## Contents

- [Open-source face swap and transformation](#open-source-face-swap-and-transformation)
- [Browser and cloud tools](#browser-and-cloud-tools)
- [Live2D, VTuber and avatars](#live2d-vtuber-and-avatars)
- [OBS, virtual cameras and webcam utilities](#obs-virtual-cameras-and-webcam-utilities)
- [Interactive streaming](#interactive-streaming)
- [Research, benchmarks and models](#research-benchmarks-and-models)
- [Setup and troubleshooting](#setup-and-troubleshooting)
- [Contributing](#contributing)

## Open-source face swap and transformation

Code, weights, training data and commercial rights can have different licenses. Check each before distributing an output or hosting a service.

- [Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) - AGPL-3.0 webcam face replacement. CPU execution is possible, but practical live speed depends heavily on the accelerator and resolution.
- [DeepFaceLive](https://github.com/iperov/DeepFaceLive) - Archived GPL-3.0 desktop workflow for GPU-based swapping. Useful as a historical reference for Windows setups. Check driver compatibility before relying on it.
- [MediaPipe](https://github.com/google-ai-edge/mediapipe) - Apache-2.0 perception toolkit for facial landmarks and pose tracking. You supply the renderer and capture pipeline.
- [face-api.js](https://github.com/justadudewhohacks/face-api.js) - MIT JavaScript face analysis for browser prototypes. Check maintenance and model files before production use.
- [Kornia](https://github.com/kornia/kornia) - Apache-2.0 differentiable image operations for custom alignment and warping. Requires a Python processing loop.

## Browser and cloud tools

- [LiveGen](https://livegen.ai/) - Maintainer's hosted visual transformations. Browser capture avoids a dedicated local inference GPU. Check connection quality, account requirements and credit usage.
- [Tavus](https://www.tavus.io/) - Hosted conversational video agents for interactive applications. Plan for API integration and response latency.
- [LiveAvatar](https://www.liveavatar.com/) - Hosted avatar sessions for interactive presenters. Check plan limits and available embedding options.
- [D-ID](https://www.d-id.com/) - Talking presenters and conversational agents. Check the chosen product's streaming support and consent workflow.
- [FastFaceSwap](https://fastfaceswap.live/) - Browser and Windows live face swap rendered on cloud GPUs, with a 1080p virtual camera for OBS, Zoom and Discord. Output latency depends on network quality and needs a stable connection.
- [LiveKit](https://github.com/livekit/livekit) - Self-hostable WebRTC media server with a managed option. Application code must provide effects.
- [LiveKit Agents](https://github.com/livekit/agents) - Worker framework for real-time participants. You operate the agents and configure any inference services.

## Live2D, VTuber and avatars

- [VTube Studio API](https://github.com/DenchiSoft/VTubeStudio) - Integration docs for the proprietary Live2D application. Plugins require an active app and user authorization.
- [VSeeFace](https://www.vseeface.icu/) - Windows VRM avatar puppeteering. Check supported VRM versions before commissioning a rig.
- [OpenSeeFace](https://github.com/emilianavt/OpenSeeFace) - CPU facial tracking with a network data stream. Pair it with an avatar renderer.
- [three-vrm](https://github.com/pixiv/three-vrm) - Render VRM avatars in a Three.js scene. Tracking and retargeting are separate steps.
- [Kalidokit](https://github.com/yeemachine/kalidokit) - Landmark-to-rig solvers for browser experiments. Expect to tune coordinate systems and smoothing.
- [Live VTuber Maker](https://livegen.ai/tools/live-vtuber-maker) - Maintainer's browser workflow for exploring a character. Confirm export and rig compatibility for your target app.

## OBS, virtual cameras and webcam utilities

- [OBS Studio](https://github.com/obsproject/obs-studio) - Desktop compositing, recording and virtual camera output. Capture source types differ by OS.
- [OBS Background Removal](https://github.com/royshil/obs-backgroundremoval) - Local segmentation filter. Check the plugin build against your OBS version and budget for edge artifacts.
- [Move Transition](https://github.com/exeldro/obs-move-transition) - Animate matched scene elements. Consistent source names make transitions easier to control.
- [NVIDIA Broadcast](https://www.nvidia.com/en-us/geforce/broadcasting/broadcast-app/) - Proprietary Windows camera and audio effects for supported RTX hardware.
- [v4l2loopback](https://github.com/v4l2loopback/v4l2loopback) - Linux kernel module for virtual video devices. Installation may require administrator access and module signing.
- [pyvirtualcam](https://github.com/letmaik/pyvirtualcam) - Feed Python frames into an installed virtual camera backend. Verify color format and device availability.
- [OBS VirtualCam](https://github.com/CatxFish/obs-virtual-cam) - Legacy Windows plugin for older installations. Start with the built-in output on modern OBS.
- [VDO.Ninja](https://vdo.ninja/) - Bring a remote guest feed into a browser source. Test uplink quality and keep room links private.
- [LiveGen Browser Companion](https://github.com/livegen-ai/livegen-extension) - Maintainer's local crop editor and camera test. It does not create a virtual camera driver.

## Interactive streaming

- [obs-websocket](https://github.com/obsproject/obs-websocket) - Remote scene and source control built into recent OBS versions. Keep authentication enabled.
- [Streamer.bot](https://streamer.bot/) - Desktop automation for stream events and OBS actions. Check OS and platform integration support first.
- [Twitch CLI](https://github.com/twitchdev/twitch-cli) - Simulate supported events while developing a bot. Production subscriptions still need authorization.
- [Twurple](https://github.com/Twurple/twurple) - TypeScript clients for Twitch APIs and events. Manage token scopes and renewal.
- [TwitchIO](https://github.com/TwitchIO/TwitchIO) - Python framework for Twitch bots. Check migration notes when adapting older examples.
- [Chatterino](https://github.com/Chatterino/chatterino2) - Desktop chat client for monitoring Twitch commands. A separate handler triggers effects.
- [Kick developer documentation](https://docs.kick.com/) - Check supported events, scopes and webhook setup before promising a reward.

## Research, benchmarks and models

- [LivePortrait](https://github.com/KlingAIResearch/LivePortrait) - Portrait animation research and inference code. Measure preprocessing and rendering delay separately and check dependency licenses.
- [First Order Motion Model](https://github.com/AliaksandrSiarohin/first-order-model) - Motion transfer baseline using a driving video. Older dependencies and domain-specific checkpoints complicate replication.
- [DECA](https://github.com/yfeng95/DECA) - Detailed 3D face reconstruction from images. Review noncommercial research terms and external asset restrictions.
- [WebRTC samples](https://github.com/webrtc/samples) - Reproducible browser capture and transport experiments. Measure dropped frames, playback FPS and glass-to-glass delay on the same hardware before comparing effects.

## Setup and troubleshooting

- [OBS virtual camera](https://obsproject.com/kb/virtual-camera-guide) - Select program or scene output and check the receiving app separately for audio.
- [OBS browser source](https://obsproject.com/kb/browser-source) - Set viewport dimensions and refresh behavior for web overlays.
- [Resolution test](https://webrtc.github.io/samples/src/content/getusermedia/resolution/) - Probe browser camera constraints before troubleshooting a processing pipeline.
- [Maintainer guides](https://livegen.ai/guides/obs-live-face-swap) - Capture the browser output, then set up [Twitch or Kick](https://livegen.ai/guides/twitch-kick-live-face-swap). The [Delulu comparison](https://livegen.ai/alternatives/delulu) reflects the maintainer's product perspective.

## Contributing

Read [the contribution guide](CONTRIBUTING.md). The [CC0 dedication](LICENSE) applies to this list. Each linked project retains its own terms.

Use only your own likeness, authorized material or original characters. Never use a real person's likeness without explicit consent. [Privacy](https://livegen.ai/privacy) · [Terms](https://livegen.ai/terms) · support@livegen.ai
