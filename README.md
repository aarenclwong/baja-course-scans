# Baja Course Scans

Interactive 3D viewer of Baja SAE competition courses (Butler 2024, Michigan 2024, Pennsylvania 2024, Arizona 2025),
scanned with a walking LiDAR backpack (two Velodyne VLP-16s, Inertial Sense IMU, RealSense camera) and a custom
LiDAR-inertial SLAM pipeline. Race replays put the team's CAD car on the scanned ground, driven by the on-car logs.

`public/` is the static site: `index.html` (three.js) plus the scan data packed as lossless PNG blobs, JSON metadata,
textured terrain tiles and short video clips. GitHub Actions (`.github/workflows/pages.yml`) deploys it to GitHub Pages
on every push to `main`.

Keys in the viewer: Space play/pause, ← → step, [ ] playback speed, 1 2 3 race cameras, T/O top/oblique, P hide panel, ? help.

The processing pipeline that produces `public/` lives outside this repository (`src/site_sync.ps1` mirrors it here).
