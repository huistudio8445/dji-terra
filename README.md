<h1 align="center">Dji Terra - Drone Mapping and 3D Modeling Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-44cc11?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Dji Terra - drone mapping software, 2D orthomosaic, 3D model reconstruction, aerial surveying</i></p>

<p align="center"><img src="./assets/cover.png" alt="Dji Terra on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Windows Setup Button</h2>

<p align="center">
  <a href="https://huistudio8445.github.io/dji-terra/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Dji Terra

DJI Terra is photogrammetry and drone mapping software from DJI. It processes flight images into 2D maps, 3D models, and point clouds for surveying, construction, and inspection teams working on Windows desktops.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Intel Core i5 quad-core | Intel Core i7 or higher, 8+ cores |
| RAM | 16 GB | 32 GB or more |
| GPU | 4 GB VRAM, OpenGL 3.3 | NVIDIA GTX 1060 / RTX series, 6 GB+ VRAM |
| Storage | 50 GB free SSD space | 500 GB NVMe SSD for image caches |
| Mission data | Single-battery photo set | Multi-battery sets with RTK corrections |

## Recipes

### Recipe N: Build a 2D orthomosaic from a mapping flight

Turn a folder of nadir images into a georeferenced map you can measure on.

1. Open the project and choose **New Mission**, then select **2D Map** as the reconstruction type.
2. Click **Add Photos** and point to the folder holding the JPGs from the flight, then confirm the EXIF GPS data loaded.
3. Set output resolution and tick **GeoTIFF** and **Google Tiles** under the output formats.
4. Click **Start Reconstruction** and wait for the quality report to finish.
​
**Gotcha:** Images without GPS EXIF entries cause the reconstruction to fail georeferencing, so check the import list before running.

### Recipe N: Reconstruct a 3D model for a building facade

Generate a textured mesh suitable for inspection walkthroughs.

1. Create a **New Mission** and pick **3D Model** as the reconstruction type.
2. Import the oblique and nadir photo sets together, keeping all images from the same flight in one folder.
3. Under **Advanced Settings**, raise the mesh quality and enable texture mapping.
4. Run **Start Reconstruction** and preview the mesh in the built-in viewer when it completes.
​
**Gotcha:** Mixing images from different flights without matching camera intrinsics degrades the tie-point matching and produces warped geometry.

### Recipe N: Import RTK corrections to tighten absolute accuracy

Apply base station or network RTK data so outputs align with known control.

1. After adding photos, open **Advanced Settings** and locate the **RTK** section.
2. Load the base station observation file or enable the network RTK option if the flight used it.
3. Confirm the coordinate system matches your project datum and set the antenna height offset.
4. Start reconstruction and review the reported accuracy in the quality report.

**Gotcha:** A wrong coordinate system silently offsets the whole model, so cross-check the EPSG code against your survey control before running.

### Recipe N: Export a point cloud for CAD or GIS

Deliver a LAS or PLY point cloud into downstream software.

1. Open a finished 3D reconstruction and go to the **Export** panel.
2. Choose **Point Cloud** and select LAS, LAZ, or PLY depending on the target application.
3. Set the sampling density and confirm the coordinate system.
4. Pick the output folder and click **Export**.

**Gotcha:** Very dense point clouds can produce multi-gigabyte LAS files that some CAD tools refuse to load, so lower the density for those targets.

### Recipe N: Plan a waypoint mission for a site survey

Lay out a flight path before leaving the office.

1. Open **Mission Planning** and draw the survey boundary on the map.
2. Set flight altitude, front and side overlap, and camera model.
3. Add a takeoff point and check the estimated flight time and image count.
4. Save the mission and export it to the aircraft or remote controller.

**Gotcha:** Overlap below 70 percent on a windy day leaves gaps in the photo set, so keep front and side overlap at 75 percent or higher.

### Recipe N: Run a change detection comparison between two flights

Compare two reconstructions of the same site to spot movement.

1. Reconstruct both flights as separate 2D maps using the same coordinate system.
2. Open the **Compare** or analysis view and load the earlier map as the reference.
3. Align the maps by control points or shared coordinates.
4. Review the difference output and export the result.

**Gotcha:** If the two flights used different datums or RTK modes, the alignment step will show false differences, so verify both projects share the same datum first.

## FAQ

### Can DJI Terra process images from non-DJI drones?

Terra is tuned for DJI camera models and their EXIF metadata. Other cameras may import, but calibration profiles and RTK handling are not guaranteed to work.
​
### How many photos can one reconstruction handle?

Practical limits depend on RAM and GPU VRAM. Large multi-battery sets often benefit from tiling or splitting into sub-areas rather than one giant run.

### Does DJI Terra need an internet connection?

Reconstruction runs locally, but license activation and some update or cloud features require a connection at least once.

### What file formats can I export from a finished project?

Typical outputs include GeoTIFF, OBJ, PLY, LAS/LAZ, and B3DM depending on the reconstruction type and license tier.

## Notes
​
DJI Terra is a commercial product of DJI. DJI, Terra, and related marks belong to their respective owners. Feature availability and licensing depend on the edition and version you run; confirm specifics against DJI's official documentation for your release.

<!-- m:7343b65329 -->
