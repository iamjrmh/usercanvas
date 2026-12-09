<p align="center">
  <img src="Screenshots/logo.png" width="140">
</p>
<div align="center">
  <h1>usercanvas by JURMR</h1>

Vertical scenes for OBS Studio. Build a 9:16 scene on a real preview, send it to the virtual camera, and record a second scene, all while your normal stream keeps running.

[![Download](https://img.shields.io/badge/download-v1.1.0-a21caf)](../../releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2064--bit-ec4899)](#-requirements)
[![OBS](https://img.shields.io/badge/OBS%20Studio-32%2B-302E31)](https://obsproject.com)
</div>

---

## ✨ What It Does

OBS gives every scene the same size as your main canvas, so a vertical layout usually means a second copy of OBS, a second set of sources and twice the load on your PC. usercanvas gives each scene its own size inside the OBS you already run, and adds two extra outputs that sit next to OBS's own.

- **Scenes at their own size** - make any scene 9:16, 16:9, 1440p, 1:1, 4:5, or type in any custom resolution
- **A real 9:16 editor** - the **usercanvas Editor** dock shows the scene at its true shape. Drag and resize sources with snapping, Fit / Fill / Stretch / Center them, and add, remove, hide or reorder sources without leaving the dock
- **Never touches your program output** - the editor has its own scene picker, so editing your vertical layout doesn't switch what your stream shows
- **Live on the virtual camera** - the **Live** slot sends a scene to OBS Virtual Camera at its own size, ready for TikTok LIVE Studio or any app that takes a camera. It can also stream straight to an RTMP server instead
- **Record a second scene** - the **Record** slot records any scene to your normal recordings folder (MP4, NVENC when your GPU has it), separately from OBS's own recording, with the same audio tracks as your normal recordings
- **Switch scenes without stopping** - change the scene while the virtual camera or a recording is running, like jumping between your singleplayer and multiplayer layouts
- **Your stream stays normal** - OBS's own streaming, recording, replay buffer and clipping keep working exactly as before
- **Hotkeys** - start and stop Live and Record from **Settings > Hotkeys**
- **Scene folders** - the **Scene Folders** dock groups your scenes into folders and subfolders that fold away. Drag to rearrange, click a scene to switch, search by name. The layout is saved with your scene collection
- **Fret Follow** - a camera crop that follows your lit frets or hands and keeps them in frame, smoothly. Add it as a source (pick your webcam) or as a filter on any source, and aim it with the built-in tracking overlay

---

## 🖥️ Screenshots

<details>
<summary><h3 align="center">Installer</h3></summary>
<p align="center">
  <img src="Screenshots/Welcome.png">
</p>
</details>
<details>
<summary><h3 align="center">Feature tour</h3></summary>
<p align="center">
  <img src="Screenshots/Features.png">
</p>
</details>
<details>
<summary><h3 align="center">OBS check</h3></summary>
<p align="center">
  <img src="Screenshots/OBSCheck.png">
</p>
</details>
<details>
<summary><h3 align="center">Ready to go</h3></summary>
<p align="center">
  <img src="Screenshots/Done.png">
</p>
</details>

---

## 🧰 Requirements

- **Windows 10 or 11, 64-bit**
- **OBS Studio 32 or newer.** usercanvas is built on the multi-canvas support OBS added in version 32. The installer checks your OBS version for you

---

## 📦 Installation

1. Download **`usercanvas-installer.exe`** from the [latest release](../../releases/latest)
2. **Close OBS.** The installer waits for you and unlocks the Install button by itself once OBS is closed
3. Click **Install**. No admin prompt: the plugin goes into `C:\ProgramData\obs-studio\plugins\usercanvas`, where OBS looks for plugins
4. Open OBS. The **usercanvas Editor** and **usercanvas Outputs** docks appear on first launch (later on, they're under **Docks**)

> Windows may show **"Windows protected your PC"** the first time you run the installer. Click **More info**, then **Run anyway**.

---

## 🚀 Getting Started

1. In the **usercanvas Editor** dock, click **New 9:16 scene** (or pick an existing scene and choose a size)
2. Add your sources and lay them out on the vertical preview
3. In the **usercanvas Outputs** dock, pick that scene under **Live** and click **Start Virtual Camera**
4. In your vertical streaming app, choose **OBS Virtual Camera** as the camera
5. Optional: pick a scene under **Record** and click **Start Recording** to save a vertical copy for clips

### Scene Folders

Open **Docks > Scene Folders**. Right-click for **New Folder**, **New Subfolder** and **New Scene Here**, then drag scenes in. Deleting a folder never deletes its scenes: they move up a level. Once you're happy, you can hide OBS's own Scenes dock under **Docks > Scenes**

### Fret Follow

1. Click **+** under Sources, add **Fret Follow**, and pick your webcam as **Source to follow**. Using the same webcam elsewhere (like a face cam)? The source version leaves the original untouched
2. Turn on **Show tracking overlay**: yellow is the search area, green is what it tracks, pink is what will be shown
3. Move the **Search area** so your frets are the brightest thing inside it, set the **Crop width/height**, then turn the overlay off
4. Tune **Smoothing** and **Dead zone** to taste. Frets not the brightest thing in the room? Switch **Track** to **A color** and pick their glow

### Good to know

- **One virtual camera.** OBS has a single virtual camera, so turn off OBS's own **Start Virtual Camera** while usercanvas's Live slot is using it
- **Audio.** Record writes the same audio tracks as your normal OBS recording (**Settings > Output > Recording**), and Go Live uses your stream's audio track. Tick **Include audio from sources inside this scene** only for sources that aren't already in your main mix, or you'll hear them twice
- **Switching scenes while running** works between scenes of the same size. Stop first to switch to a scene with a different size
- **Nested scenes work.** Drop your existing scenes (overlays, game capture, webcam) into the vertical scene as sources and reuse them as-is

---

## 🗑️ Uninstalling

Open **Settings > Apps > Installed apps**, find **usercanvas** and click **Uninstall** (close OBS first). Your scenes stay, and scenes you made 9:16 keep their size.

---

<div align="center">

usercanvas is closed source. This repository hosts the installer and release notes.

Made by **JURMR**

</div>
