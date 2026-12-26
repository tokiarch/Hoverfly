<img src="images/icon.png" width="96" alt="Hoverfly icon">

# Hoverfly

Hoverfly is a Grasshopper plug-in that lets you hover and click previews directly in the Rhino viewport. It answers two everyday questions: *which item of my list is this?* and *which component made this?*

By Md Toki Tazwar. Free, for Rhino 8 and Rhino 9 on Windows.

[![Download for Rhino 9](https://img.shields.io/badge/Download%20for%20Rhino%209-2463EB?style=for-the-badge)](https://github.com/tokiarch/Hoverfly/releases/download/v0.1.5/Hoverfly-0.1.5-Rhino9.gha)
[![Download for Rhino 8](https://img.shields.io/badge/Download%20for%20Rhino%208-2463EB?style=for-the-badge)](https://github.com/tokiarch/Hoverfly/releases/download/v0.1.5/Hoverfly-0.1.5-Rhino8.gha)

**Easiest:** type `PackageManager` in Rhino, search for Hoverfly, click Install and restart Rhino. If you download the file instead, follow the steps under [Installation](#installation).

![Hovering an item with HoverList](images/1-HoverList-hover.png)

## HoverList

Connect a list or data tree of geometry, then point at the items in the viewport.

- **Hover** to see the path, name, index and type of an item, and the radius of round shapes.
- **Click** to select an item, Shift+click to add, Ctrl+click to remove.
- **Right-click** and choose *Send to output* to pass the selected items on. Sent items are saved with your file.
- **Outputs:** Item, Index, Path, Name, Pattern (true/false, for Dispatch or Cull Pattern) and Address (indices in the same tree as the input).

![An item sent to the output](images/2-HoverList-sent-item.png)

## HoverSource

Place it on the canvas. No wires are needed.

- **Hover** any preview to see the component it comes from, its type, size and radius.
- **Duplicates** in the same place are listed too.
- **Click** a preview to jump to its component on the canvas. Click again for the next one in the same place.
- Set the **Click** input to False to only hover.

![Duplicates listed by HoverSource](images/3-HoverSource-duplicates.png)

## Good to know

- All inputs are optional, including text sizes and colours. Connect Number Sliders and Colour Swatches to change them.
- Only geometry whose preview is switched on reacts to the mouse.
- On items connected to HoverList, a click selects the item. Use Alt+click to jump to its component.

![Both components on the canvas](images/4-Canvas.png)

## Installation

**With the Package Manager (easiest):** type `PackageManager` in Rhino, search for Hoverfly, click Install and restart Rhino.

**By hand:**

1. Download the file for your Rhino version from the Releases section of this page: Rhino 8 or Rhino 9, on Windows.
2. Right-click the file, choose Properties and tick Unblock if it is shown.
3. In Grasshopper, open File > Special Folders > Components Folder and copy the file there. Use only one of the two files.
4. Restart Rhino. Both tools are in the Hoverfly tab.

## Licence

Proprietary and free to use. The source code is not included here. Copyright (c) 2026 Md Toki Tazwar.

Built with the help of Claude, an AI model by Anthropic.
