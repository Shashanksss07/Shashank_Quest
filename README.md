# Shashank_Quest

My personal website — the home base for **Shashank Shekhar** (builder, educator, creator of Smart Notes).

The whole site is a single self-contained `index.html`: an interactive workspace/desktop experience with an About, Projects, Smart Notes, journey timeline, Darshan Labs, values, reading list, and a mini terminal — no build step, no framework, no third-party requests. It was moved out of the [100 small apps portfolio](https://shashanksss07.github.io/My-100-small-app-portfolio/) (where it started life as project #52) to be managed on its own under a proper domain.

## The room

The landing page uses the embedded Three.js r160 renderer. Walk through the doorway, or tap to skip. **Enter my computer** and the monitor both lead straight to the desktop. **Explore room** clears the introduction and centers the desk.

- Drag to orbit. Use the wheel or pinch to zoom.
- Choose a **+** or tap an object for a close-up, then open its app. The arrows cycle through all nine views, including objects outside the current crop.
- Select the walnut frame to inspect the Kashi print. Tap the picture again or use **View print** for the full artwork. Close it with × or Escape. The Darshan Labs desktop app also offers **View Kashi print**.
- The notebook opens Smart Notes. The clock shows Indian Standard Time and opens My journey.
- Use the sun or moon button to change the lighting. Web Audio ambience is opt-in. Haptics are available on devices with vibration support.
- Keyboard controls include left and right arrows to change objects, + and − to zoom, Escape to step back, and 0 to reset the room.

The renderer caps pixel count and reuses shadow maps between foliage updates. Reduced motion skips the entry, camera flights and ambient animation. The desktop remains accessible when WebGL is unavailable.

## Artwork

The 1024 × 1536 Darshan Labs print is embedded once in the `#kashi-print` image. The 3D frame and the full-screen viewer share this image. When replacing the artwork, use a 2:3 portrait and update the alt text.

## Running locally

Just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying

`index.html` at the repo root is deploy-ready for GitHub Pages, Vercel, Netlify, or any static host — point your domain at it.
