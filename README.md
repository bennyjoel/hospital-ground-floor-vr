# Hospital Ground-Floor — WebXR Walkthrough (Meta Quest 3)

1:1 metric interactive VR walkthrough exported from the exact AutoCAD PDF (`HOSPITAL MEDIPALLY FLOOR PLANS_30-11-2026-Model.pdf`).

## Features
- **Meta Quest 3 WebXR (`Enter VR`):** Zero cables, zero PC, zero app install. Open the GitHub Pages HTTPS link in **Meta Quest Browser**.
- **VR Controls:** Right/Left **Trigger** to teleport · **Thumbstick** for 45° snap-turn · exact AutoCAD wall collision prevents clipping.
- **Desktop / Mobile Fallback:** Mouse drag to orbit, `WASD` to walk (`Shift` sprint), room quick-jump menu, and **Hide Roof** cutaway toggle for plan review.
- **Baked GI + AO Lighting:** 1024×1024 baked multi-light irradiance + wall-contact ambient occlusion directly on the terrazzo floor, sealed acoustic drop ceiling with recessed `600×600` emissive LED troffers.
- **Quest 3 Performance:** Single merged binary `.glb` (`14` material draw calls total — target **72–90 FPS**).

## GitHub Pages Deployment
1. Push this folder to a GitHub repository (e.g. `hospital-ground-floor-vr`).
2. In GitHub repo → **Settings → Pages → Source: GitHub Actions** (uses `.github/workflows/pages.yml`) *or* deploy from branch `main` root (`/`).
3. Open `https://<your-username>.github.io/<repo-name>/` inside **Meta Quest Browser** and click **ENTER VR**.

> **If a future scene exceeds GitHub's 100 MB single-file limit:** Deploy this exact folder to **Cloudflare Pages** (free HTTPS, unlimited bandwidth) or split into streamed floor `.glb` chunks.
