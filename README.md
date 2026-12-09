# UltraZoom 200

A mobile camera web app with 0.5×–200× zoom, real-time enhancement, glass-inspired controls, and no simulated Dynamic Island.

## Publish on GitHub Pages
1. Create a new public repository called `ultrazoom-camera`.
2. Upload the contents of this folder (not the folder itself) to its root and commit to `main`.
3. In Settings → Pages, select Deploy from a branch, `main`, `/(root)`, and Save.
4. Open the HTTPS Pages URL shown in Settings → Pages. Allow camera access.
5. On iPhone in Safari, tap Share → Add to Home Screen to install the web app.

## Limitations
Camera access and hardware zoom depend on the device/browser; 200× uses digital magnification, 0.5× needs compatible camera hardware. Portrait and Cinematic are simulated blur effects, Pano is a wide single frame, and recording is silent. The glass UI is web-based, not Apple's native renderer. The real device's system privacy indicator may remain visible. No server upload of camera media is required. Offline app shell is cached after first successful load on HTTPS.
