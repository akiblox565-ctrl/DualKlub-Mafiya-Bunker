# Realistic 3D bunker preview

This folder is a separate visual prototype. It does not replace the existing index.html game and is not yet part of the Android APK.

## Run
Serve this folder with a static web server or GitHub Pages. It requires internet access for Three.js and the avatar GLB.

## Asset credits and notices
- Three.js 0.170.0, MIT: https://github.com/mrdoob/three.js
- Daniel formal GLB character from https://github.com/memoriesrohit/avatar-studio
- The avatar project says its characters and motion capture derive from the Microsoft Rocketbox Avatar Library, MIT licence, copyright Microsoft Corporation. Retain the upstream notice when redistributing the GLB: https://github.com/memoriesrohit/avatar-studio/blob/main/THIRD_PARTY_NOTICES.md

## Current limitations
- This is an environment and animation preview, not a complete playable Mafia match.
- Existing Dual Klub game logic and main index.html are unchanged.
- The external model needs internet. Production APK should bundle locally optimized assets and Three.js modules, then be tested on target phones.
- One rigged model is cloned for eight preview seats to limit downloads. A production roster needs varied models.
