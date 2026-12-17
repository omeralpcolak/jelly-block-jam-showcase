# Jelly Block Jam

![Unity](https://img.shields.io/badge/Unity-6000.3.8f1-000000?logo=unity&logoColor=white)
![URP](https://img.shields.io/badge/URP-17.3-00B4D8)
![Blender](https://img.shields.io/badge/Blender-5.3%20CLI-F5792A?logo=blender&logoColor=white)
![Status](https://img.shields.io/badge/Status-Early%20Development-FF9F1C)

> **Work in Progress:** This project is still in its **early development stage**. I recently started building it as a personal R&D and portfolio showcase, and I'm actively iterating on visuals, mechanics, and game feel.

A tropical-lagoon spatial puzzle game built in **Unity 6 (URP)**, inspired by [**Color Block Jam**](https://play.google.com/store/apps/details?id=com.GybeGames.ColorBlockJam).

## Gameplay Videos

<table>
  <tr>
    <td width="33%" align="center">

https://github.com/user-attachments/assets/5356cd50-8465-4ced-9376-77e1478e3c42

</td>
    <td width="33%" align="center">

https://github.com/user-attachments/assets/9380ddf9-eea0-479e-97dd-53c139cf5833

</td>
    <td width="33%" align="center">

https://github.com/user-attachments/assets/9d2a1e19-8be0-4a47-9abb-1b563ab47172

</td>
  </tr>
</table>

## About the Project

**Jelly Block Jam** takes the core polyomino-sliding loop of *Color Block Jam* and reimagines it as a **floating wooden board over a tropical lagoon** — built with clean C# architecture, an **AI-assisted workflow**, and a strong focus on **game feel (juiciness)**.

### Game Feel & Juiciness
- **Smooth Drag & Elastic Jelly Physics:** Continuous non-snapping drag with corner-slide assist, paired with **MegaFiers** (`MegaSkew` + `MegaStretch`) for directional collision jiggle and multi-neighbor push-squish.
- **Wire Slicer & Living Lagoon:** Exiting blocks slice cleanly through crafted wood-and-brass Wire Slicers via a world-space shader clip plane, dropping diced jelly cubes into the water where GPU-animated tropical fish swim up and eat them.
- **Floating Board & Dynamic Water:** The board gently floats and reacts to slices and bumps, while custom URP shaders sync shoreline ripples, foam, and underwater shadows to the board's live movement.
- **Audio Feedback:** Event-driven audio system with looping beach/aquatic music and pitch-varied tap/release, slicing, and water-splash sound effects.

### Technical Approach
- **Composition Root & Explicit Lifecycle:** A single entry point handles Unity's `Awake` / `Update` / `OnDestroy`. All subsystems use explicit `Init` / `Tick` / `Dispose` calls with zero Singletons.
- **Event-Driven & SOLID:** Gameplay and Presentation layers are strictly decoupled using Unity Assembly Definitions and zero-allocation `readonly struct` events.
- **Pure C# Domain & Unit Tests:** Grid occupancy, irregular (non-rectangular) JSON levels, and movement rules live in pure C# covered by EditMode unit tests.
- **Zero Real-Time Lighting:** Custom unlit URP HLSL shaders (2-pass Beer-Lambert translucent jelly, procedural stylized wood, dynamic 2D Board SDF water/caustics, GPU-animated fish & reef props) with zero real-time lights or shadow maps.

### AI-Assisted Workflow
- **Engineering & Tooling:** Built with AI-assisted coding integrated with Unity CLI for automated compilation, testing, and scene setup.
- **Procedural 3D & Audio:** All 3D models (blocks, board, Wire Slicers, reef props, tropical fish) are procedurally generated via headless **Blender 5.3 Python scripts**, early visual direction was explored with AI concept art, and audio assets were crafted with **ElevenLabs**.
