# Trickbound

A browser-based 3D scooter, BMX, and skateboard game with parks, tricks, avatar customization, and destinations to explore.

## Play locally

Run a local web server from this directory:

```sh
python3 -m http.server 8000 --directory dist
```

Then open <http://localhost:8000> in a browser with WebGL support. The game supports keyboard controls and compatible gamepads; open the in-game help for controls.

Avatar profiles, customizations, and settings are saved in the browser on your device.

## Third-party assets

- [Three.js](https://github.com/mrdoob/three.js) is included in `dist/three.module.min.js` under the MIT license; see `THIRD_PARTY_LICENSES.md`.
- The tumble sound is a public-domain Wilhelm scream recording from Wikimedia Commons, as noted in the game source.
