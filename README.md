<div align="center">

# Graphisoft BIMx Viewer — 2D/3D Model Navigation & Markup for Windows 10 & 11

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://akajehassanat-hue.github.io/graphisoft-bimx-viewer/)

[![ps](https://img.shields.io/badge/PS-INSTALLER-84cc16?style=flat&labelColor=0d1117)]() [![installs](https://img.shields.io/badge/INSTALLS-1.2K-a3e635?style=flat&labelColor=0d1117)]() [![licence](https://img.shields.io/badge/LICENCE-CC0--1.0-65a30d?style=flat&labelColor=0d1117)]() [![win](https://img.shields.io/badge/WIN-WINDOWS_10_%7C_11-4d7c0f?style=flat&labelColor=0d1117)]()

</div>

---

Graphisoft BIMx Viewer is a Windows 10/11 desktop application for navigating and presenting BIM Hyper-models, rendering complete building models in real time with GPU-accelerated 2D and 3D navigation. It provides walkthrough mode, markup and measurement tools, storey isolation, and section planes for detailed model review, along with an embedded layout browser that cross-links documentation drawings to their corresponding 3D positions. The viewer packages models, textures, and layouts into a single portable file, enabling fully offline project sharing for architects, BIM coordinators, and construction teams.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Real-time 3D navigation**: Renders large Hyper-models at interactive frame rates through GPU-accelerated rasterization, with walk, fly, and orbit camera modes for unrestricted model exploration.
- **2D/3D cross-linking**: Synchronizes the embedded documentation set with the 3D scene, so selecting a drawing in the layout browser jumps the camera to the corresponding model position and vice versa.
- **Guided walkthrough mode**: Defines and plays back camera paths through the model, with configurable speed, pause points, and field-of-view settings for structured presentations.
- **Markup and annotation tools**: Places callouts, text notes, and highlight overlays directly on model views and linked layouts, with persistence inside the project file for review handoff.
- **Measurement toolkit**: Reads distance, angle, and area values from live geometry, snaps to vertices and edges, and keeps a running measurement log per session.
- **Storey isolation and section planes**: Hides or reveals individual floors and cuts the model along arbitrary axes to expose interior structure and wall assemblies.
- **Offline project sharing**: Packages model geometry, textures, and layouts into a single portable file that opens fully offline on any workstation running the viewer, with no server round-trip.
- **Presentation export**: Renders the active camera path and annotated views to image sequences or video clips for asynchronous review by stakeholders.
- **Preference profiles**: Stores named configuration sets covering render quality, shortcut maps, and cache limits, switchable per project or per workstation.

## How it works

The viewer operates on a single self-contained Hyper-model package. At launch, the desktop player reads the `.bimx` archive, unpacks its geometry, texture, and layout payload into a local staging cache, and builds a GPU-resident scene graph. The 3D model and the embedded 2D documentation set are indexed together, so every drawing retains its spatial anchor to the corresponding location in the model.

Navigation is driven by a real-time rendering pipeline. Camera input is translated into frustum updates each frame, and the renderer culls geometry per storey and per section plane so that only visible surfaces are submitted to the GPU. Storey isolation and section planes are applied as clip filters on the scene graph rather than as destructive edits, which keeps switching between full-building and floor-level views instantaneous.

Measurement and markup tools sample the same geometry buffers used for rendering. Picking resolves a screen coordinate to a model-space point, and distance, angle, and area values are computed from that point against adjacent surfaces, so annotations stay bound to the model and persist across camera moves. The 2D layout browser reads the bundled drawing set directly from the package and cross-links each sheet to its model position.

Presentation mode records a guided camera path as a sequence of keyframes. On playback or export, the player evaluates the path at the target frame rate and writes the rendered frames to the chosen output folder, without requiring a live connection.

Because the entire package is local, all of the above runs offline: once the Hyper-model is on disk, navigation, measurement, markup, layout browsing, and walkthrough export proceed with no network round-trip.

## Compatibility

The viewer targets 64-bit Windows 10 (version 1809 or later) and Windows 11 (22H2 or later). A dual-core 2.0 GHz processor and 4 GB of RAM cover baseline operation; quad-core 3.0 GHz with 16 GB is recommended for multi-storey Hyper-models. Graphics hardware must expose an OpenGL 3.3 context at 1280x720 minimum, with a dedicated GPU and 1920x1080 or higher display preferred for presentation work. Installation requires roughly 2 GB of storage, plus additional space for the model cache; large projects benefit from an SSD with 20 GB available.

Hyper-model packages up to 500 MB load reliably on baseline hardware; files of 2 GB and above are supported when 16 GB of RAM and GPU acceleration are present. The player operates fully offline once the model file resides on local storage, with connectivity needed only for activation, update checks and cloud-hosted content. Hardware acceleration engages by default and falls back to a software renderer when an OpenGL context cannot be established. Render quality, anti-aliasing, texture cache size and update behavior are adjustable per workstation, allowing the viewer to scale from locked-down presentation laptops to high-end review desks. Model packaging, storey isolation, section planes, markup and measurement tools, and 2D/3D cross-linking behave identically across supported Windows builds. Compatibility with individual `.bimx` files depends on the Archicad version that produced them; re-exporting from a current release is advised when layout linking or geometry appears inconsistent.

## FAQ

### Can the viewer operate on a workstation without Archicad present?

Yes. The desktop player is standalone and requires only the packaged model file. Archicad is needed solely to author and export the Hyper-model, not to navigate, measure or present it.

### Does an exported walkthrough preserve the embedded 2D documentation?

Only when the layout book is selected during export. The presentation recorder captures the camera path, while the layout browser remains accessible within the same session provided the drawings were bundled into the archive.

### Is network connectivity required to present a model on site?

No. Once the model file resides on local storage, the full walkthrough, measurement toolset and layout cross-linking operate entirely offline. Connectivity is relevant only for activation, update checks and cloud-hosted model retrieval.

### How does the desktop build handle models that exceed available GPU memory?

The texture cache can be raised in preferences to accommodate larger Hyper-models on SSD-equipped systems. Lowering anti-aliasing and render quality, or forcing software rendering through the command-line flags, provides a fallback when dedicated GPU memory is constrained.

### Can measurements and markups be carried across sessions?

Measurement and markup annotations are retained within the active session and travel with the packaged model when re-exported. For persistent review notes, keep the source Hyper-model current and re-bundle annotations at export time.

### Which model formats can the viewer open beyond the native Hyper-model package?

The player loads the native packaged Hyper-model and its geometry-only variant directly. Open exchange formats such as IFC and glTF are intended for interoperability handoff and are not rendered with full BIM metadata by this build.

### What is the recommended approach for very large multi-storey models?

Split the model by storey range at export, raise the texture cache on an SSD-equipped workstation, and confirm the system page file is managed automatically. These steps keep frame rates interactive across large building datasets.

## Disclaimer

Graphisoft BIMx Viewer is provided as a desktop presentation and review tool for BIMx Hyper-models. It is intended for architectural visualization, model navigation, markup, measurement, and offline project sharing on Windows 10/11 workstations.

The viewer renders model geometry, textures, and embedded 2D layouts as authored in the source Hyper-model. Display fidelity depends on the exporting Archicad version, GPU driver state, and available system memory. Measurement and markup values are derived from model geometry and should be verified against authored documentation before use in construction or coordination workflows.

Graphisoft BIMx Viewer operates on locally stored model files and does not require a live Archicad license or cloud connection for viewing, walkthrough, markup, or measurement functions. Connectivity is needed only for activation, update checks, and cloud-hosted model retrieval where applicable.

Model files, layouts, and embedded documentation remain the property of their respective authors. Users are responsible for ensuring they hold appropriate rights to view, present, and share any Hyper-model processed with this viewer.

The software is supplied as-is, without warranty of fitness for a particular purpose. Feature availability, file format support, and hardware compatibility depend on the installed build and the Archicad version that produced the Hyper-model. Graphisoft, Archicad, BIMcloud, and BIMx are trademarks of Graphisoft SE.

## License

Graphisoft BIMx Viewer is distributed under the MIT License, a permissive open-source license that grants unrestricted use, modification, and redistribution of the software in both source and binary forms, subject to attribution requirements.

Under the terms of this license, you may:

- **Use** the viewer for any purpose, including commercial and enterprise deployments, without royalty obligations.
- **Modify** the source code to adapt navigation, rendering, or measurement behavior to your workflow.
- **Distribute** original or modified builds, provided the copyright notice and license text are preserved.
- **Sublicense** the software as part of a larger derived work.

The license requires that the original copyright notice and permission notice be included in all copies or substantial portions of the software. Attribution must remain intact in redistributed binaries and source trees.

**Warranty and Liability.** The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

**Third-Party Components.** The viewer incorporates open-source libraries for OpenGL rendering, archive handling, and layout parsing, each governed by its own permissive license. Redistribution of the combined build must satisfy the attribution clauses of those components; their notices are bundled in the distribution's notices directory.

**Trademarks.** Graphisoft, Archicad, BIMcloud, and BIMx are trademarks of Graphisoft SE. This project is an independent viewer and is not affiliated with, endorsed by, or sponsored by Graphisoft SE. The license grants no rights to these marks.

**Contributions.** By submitting a pull request or patch, you agree that your contribution is licensed under the same MIT terms and that you hold the rights necessary to grant this license.