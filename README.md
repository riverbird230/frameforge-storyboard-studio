<h1 align="center">Frameforge Storyboard Studio - Shot Planning Editor for Windows 10/11</h1>

<p align="center"><i>Frameforge Storyboard Studio is a storyboard editor built around shot planning, panel sequencing, and export to PDF. It is made for indie filmmakers, animation teams, and previsualization artists who need to lay out a sequence before a single frame is shot.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ffa500?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Frameforge Storyboard Studio on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://riverbird230.github.io/frameforge-storyboard-studio/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Frameforge Storyboard Studio

Frameforge Storyboard Studio is a storyboard editor from Frameforge, a studio known for previsualization tools aimed at film and animation production. Unlike general drawing programs, it treats panels as shots arranged on a timeline, so pacing and sequence order stay visible while you draw. Unlike slideshow or note tools, it carries camera framing, lens presets, and shot annotations as structured data rather than loose labels.

The program is built for the preproduction stage on Windows, where directors and story artists sketch a sequence, mark camera moves and framing, and hand the result to a crew. It works from common image formats and project files on local drives and pairs naturally with script software, editing timelines, and reference folders already on the machine. Finished boards export to PDF or image sets that can go straight into a pitch packet or shot list.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 (64-bit, version 1903 or later) | Windows 11 (64-bit, current release) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | DirectX 11 capable, 1 GB VRAM | DirectX 12 capable, 2 GB VRAM |
| Storage | 1 GB for install | 5 GB free on an SSD for project media |
| Project media | Individual panels up to 8K stills | 4K to 6K panels with camera presets applied |

## What It Does

* Arranges storyboard panels on a timeline so shot order and scene pacing stay visible while you edit.
* Applies camera and framing presets to panels, including lens, angle, and shot size selections.
* Attaches annotated shot notes to individual panels for action, dialogue, and camera direction.
* Imports stills and reference images into panels from common formats on local or network drives.
* Exports finished boards to PDF with page layouts that match standard presentation sizes.
* Groups panels into scenes and sequences for review, reorder, and hand-off to production.
* Keeps project files self-contained so boards can be moved between machines without broken links.

## Why It's Useful

When you sketch a scene across a dozen loose images, the order and pacing get lost. Frameforge Storyboard Studio puts every panel on a timeline, so you can see at a glance whether a cut is too fast, whether a shot is missing, or whether a sequence needs an inserted establishing panel. Reordering means dragging a panel, not renaming and resorting files in a folder.

Camera and framing presets remove a lot of hand labeling. Instead of writing "wide shot, 24mm, low angle" in a text box on each panel, you select the preset and it carries through to the export. That matters when the board goes to a director of photography or an animation lead who needs to read the shot list at a glance.

PDF export turns a working board into something you can hand to a client, a producer, or a crew. The page layout respects panel order and includes the annotations you wrote, so the document reads as a real shot plan. Without a tool like this, most people end up assembling panels in a word processor and losing the connection between image and note.

## Getting Started

1. Download the Frameforge Storyboard Studio installer from the project page and run it, accepting the default install location.
2. Launch the program from the Start menu and choose File > New Project, then pick a folder on a fast drive for the project file and media.
3. Open Project > Settings and set the default export size to match your delivery target, such as a 16:9 presentation page.
4. Add your first scene with Scene > Add Scene, then drag a reference image onto the first panel slot in the timeline.
5. Open the Panel Inspector and assign a camera preset and a short shot note to that panel.
6. Choose File > Export > PDF to confirm the panel and its note appear correctly on the exported page.

## Common Tasks

**Build a short scene from reference stills.** Create a scene, then drag images from File Explorer onto successive panel slots in the timeline. Assign a framing preset to each panel and add shot notes for action and dialogue before exporting.

**Reorder a sequence after a review.** Select a panel in the timeline and drag it to a new position; the surrounding panels shift to keep order. Update any shot notes that referenced the old sequence before you export the revised board.

**Export a board for a pitch packet.** Open File > Export > PDF and choose the page layout that matches your presentation size. Confirm that panel numbers and annotations appear on each page, then save the PDF next to your script files.

**Hand off a board to another workstation.** Use File > Save As to write the project into a self-contained folder, then copy that folder to the other machine. Open the project file there and confirm that media links resolve without prompting.

## FAQ

### Can I mix aspect ratios within a single project?
Yes. Each scene carries its own aspect ratio setting, so a widescreen sequence and a vertical insert can live in the same project. Exports follow the scene settings rather than a single global ratio.

### Does Frameforge Storyboard Studio include drawing tools for panels?
It includes basic markup so you can sketch arrows, circles, and camera move indicators over an imported still. Most artists bring in sketched frames from another program and use the markup layer for direction notes.

### How are camera presets stored and reused across projects?
Presets live in a shared library outside the project file, so a set you build for one film is available in the next. You can copy the library folder to another machine to keep the same preset list.

### Can I export a shot list alongside the storyboard pages?
Yes. Export > Shot List writes a separate document listing each panel with its scene, shot size, camera preset, and note text. It is intended to sit next to the PDF board in a production packet.

## Notes

Frameforge Storyboard Studio is a product of Frameforge. Windows is a trademark of Microsoft Corporation. Feature names and export options described here reflect the current release; check the vendor documentation for the version you install.