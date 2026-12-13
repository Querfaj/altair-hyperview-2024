<h1 align="center">Altair Hyperview 2024 - FEA and CFD Post-Processing on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-6f42c1?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Altair Hyperview 2024 - FEA post-processor, CFD visualization, simulation results viewer, CAE report export</i></p>

<p align="center"><img src="./assets/cover.png" alt="Altair Hyperview 2024 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🛠️ Install Now</h2>

<p align="center">
  <a href="https://querfaj.github.io/altair-hyperview-2024/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* Altair Hyperview 2024 is a post-processing tool that reads FEA and CFD results and renders them in 3D.
* On day one you open a solver results file, animate a contour, and probe node values.
* After you finish a session, the loaded model and your view settings are saved for the next review.

## First 3 clicks
​
1. Click File > Open and select an .h3d, .op2, or .d3plot results file from your solver run.
2. In the Results browser, pick a load case and click Contour to display the first result type.
3. Drag the animation slider at the bottom of the viewport to sweep through time steps.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+O | Open a results file |
| Ctrl+S | Save the current session |
| Ctrl+N | New session window |
| F5 | Fit model to viewport |
| F6 | Refresh the contour legend |
| Ctrl+R | Toggle results animation play/pause |
| Ctrl+L | Open the Load Case panel |
| Ctrl+M | Open the Measure panel |
| Ctrl+P | Export the current view to image |
| Esc | Cancel the active selection or pick mode |
​
## Next steps

* **Set the results path** - Point Hyperview at your solver output folder so recent runs appear in the Load Case list automatically.
* **Build a report template** - Capture standard views, contours, and annotations once, then reuse the template across models.
* **Compare two load cases** - Load a second result file and use overlay mode to diff deformation between runs side by side.

## FAQ
​
### How do I load an .h3d file that Hyperview does not list in the file browser?

Switch the file filter to All Files, then type the full path. The .h3d reader also loads compressed variants, so check the file extension matches your solver output.

### Why does my contour plot show only one color?

The legend range is likely pinned. Open the Contour panel, click Auto Range, and the min and max will rescale to the current load case.

### Can I export a view as an image without the report tool?

Yes. Press Ctrl+P to save the current viewport as PNG or JPEG, or use File > Export > Image to set resolution and background options.

## Notes

Altair Hyperview is a trademark of Altair Engineering, Inc. Screens, shortcut behavior, and file dialog layout may differ slightly between solver builds and regional Windows configurations.

<!-- m:8c1e94188d -->
