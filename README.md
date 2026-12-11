# Cycles for 3ds Max — Beta Feedback

Report bugs, request features, and follow fixes for **Cycles for 3ds Max**, a free Windows beta for **3ds Max 2025, 2026, and 2027**, developed by **MyArtsBox**.

[Download the beta on Gumroad](https://myartsbox.gumroad.com/l/tappq) · [Browse issues](https://github.com/imanshirani/Cycles-for-3ds-max-feedback/issues) · [Open an issue](https://github.com/imanshirani/Cycles-for-3ds-max-feedback/issues/new)

## Report a bug

Search the existing issues first. If you find a match, add any new details to that issue. Otherwise, open a new issue and include:

- **Plugin version** and **3ds Max version**
- **Render backend** used, such as CPU, CUDA, or OptiX
- **GPU model and driver version**, if the issue involves GPU rendering
- **Steps to reproduce** the problem
- **Expected result** and **actual result**, including any error message

A small `.max` scene that reproduces the issue is especially helpful. Issues are public, so share only files and screenshots you have permission to make public.

## Request a feature

Describe what you’re trying to do in 3ds Max, where you get stuck, and what behavior would help. One request per issue makes it easier to discuss and track.

## Follow a fix

Select **Subscribe** on any issue to follow the discussion through GitHub. When a fix ships, I’ll post the version that includes it on the issue.

Thanks for testing the beta and sharing feedback.


Cycles for 3ds Max Beta 0.1.2
Render live USD stages, manage lighting from the new Light Lister, and preview render passes and material AOVs while an interactive render is still sampling.
Phase 8 updates
- 8.1 · Native Teapot rendering — Render the built-in 3ds Max Teapot directly, without converting it to Editable Poly.
- 8.2 · Native Checker map — Use the 3ds Max Checker in Cycles color and scalar inputs. The supported setup preserves repeating UVs, tiling, offset, and map connections on the two checker colors with Soften set to zero.
- 8.3 · Standard light Include/Exclude — Cycles honors the native 3ds Max lists for illumination and shadow casting independently.
- 8.4 · Light Lister — Edit enabled state, power or multiplier, color, and light and shadow linking from Render Setup or the Cycles Render Window. Edits support Max Undo and update interactive renders. Named light-group passes can be exported to EXR for compositing.
- 8.5 · Mipmapped TX and UDIM textures — Load .tx textures directly, including UDIM tile sets.
- 8.5.1 · Auto TX Cache and batch conversion — Generate and reuse mipmapped TX files during previews and renders, or use Convert to TX in the Render Window to convert images in batches. If cache creation fails, rendering continues from the source image.
- 8.8 · Live USD Stage rendering — Render native Autodesk USD Stages with references, variants, payloads, instancing, animation, and stage-derived cameras. Supported workflows include USD Preview Surface, relative and UDIM textures, selected MaterialX standard_surface graphs, Rect and Distant lights, and OpenVDB Density and Temperature fields. Textured export and reopen workflows were tested with USD, USDA, USDC, and USDZ. Requires Autodesk USD for 3ds Max. On Max 2025, use a live Stage if native USD Import leaves a MaterialX assignment empty.
More improvements
- Shadow Catcher — Enable it per object with the Cycles Object Properties modifier. Ground shadows are preserved in the Combined alpha, with separate shadow ratio and RGBA matte passes available for compositing.
- Interactive passes and AOVs — Select and view requested passes and material AOVs while the render is sampling. Export is available once the current render completes.
- Automatic Material ID and Object ID — Material IDs distinguish the sub-materials used on a mesh. Object IDs distinguish scene objects even when they share geometry or materials. EXR preserves the numeric IDs, and the Render Window shows a color preview.
- Texture paths and Slate — Browse with the native file picker, drag a texture in from Explorer, or open its containing folder. If a single image is missing at its saved path, Cycles looks for the same filename in the textures folder beside the scene. The update also improves UV channel handling and gives untouched Normal Map nodes a flat tangent-space default.
- Viewport gizmos — Resize icons per object for Cycles cameras, lights, environments, link sets, and geometry. The updated 3D camera gizmo rotates with the camera and reflects its perspective field of view.
- Device switching and diagnostics — Switching to a backend or GPU that cannot run the saved OptiX or DLSS denoiser clears that denoiser and shows a message. Worker errors now report the selected devices, denoiser, and exit code. Scenes using native Max OSL maps can render on CPU or use baked textures for GPU rendering.
- Help and licenses — The illustrated English guide has searchable web and offline editions. The About dialog shows the installed version, feedback links, and third-party licenses.
