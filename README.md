# I.R.O — Immersive Racing Overlay

**A native OpenXR & Direct3D 11 overlay engine for sim racing (built for iRacing, with more sims to follow).**

Built from the ground up in C++20, Direct3D 11, and Dear ImGui, I.R.O treats VR frame pacing as the foundation — not an afterthought. Every overlay is purpose-built to maximize race information at a glance with minimal visual clutter, combining adaptive fuel and pit-exit strategy with simultaneous **VR, Monitor, and OBS** output while using fewer resources than a Windows Explorer window.

No background Chromium instances. No local web servers. No V8 garbage-collection stutters.

### Engineered for Frame Pacing
- **Sub-Millisecond Pipeline:** Lock-free shared-memory IPC and a ~0.65 ms logic-to-render pipeline straight to your headset.
- **Zero-Cost Standby:** The Control Panel sleeps completely when minimized — dropping to **~11 MB VRAM** and **0% CPU / 0% GPU** idle overhead.
- **Triple-Target Native Output:** Run VR (OpenXR), OBS (Spout2), and Monitor overlays simultaneously from a single lightweight engine.

---

### Download
Grab the latest Windows installer from the **[Releases Page](https://github.com/immersiVRacing/IRO/releases/latest)** (or direct link: **[IRO-Setup-x64.exe](https://github.com/immersiVRacing/IRO/releases/latest/download/IRO-Setup-x64.exe)**).

> *Note: This repository hosts official I.R.O binary releases, release notes, and public bug tracking. Found an issue or have feedback? Open a ticket under **Issues**.*
