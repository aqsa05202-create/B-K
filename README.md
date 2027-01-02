# PAKISTAN LIFE 3D — Complete Mobile Unity Project (Procedural City Edition)

This is a Unity **source project**, not a prebuilt APK. It combines the original Solara Coast gameplay systems with a larger procedural city art pass. The world is original and fictional, inspired by Pakistani coastal city streets; it does not reproduce a real city map.

## Included gameplay systems
- Third-person character controller, sprint, jump, melee and dual-character switching.
- Vehicle entry/exit and vehicle physics controller; boat and airplane controller foundations.
- Traffic and pedestrian AI foundations, police wanted-level system.
- Mission framework with three starter missions and cutscene director.
- Save/load, inventory/customization framework, weather and day/night cycle.
- World streaming/interior portal framework, minimap/HUD and mobile input controller.
- Graphics settings manager with quality/FPS presets.

## New procedural visual pass
- Road grid, dashed lane markings, sidewalks, boulevard, zebra crossings and signalized junction details.
- Downtown building blocks with window grids and rooftop utility details.
- Residential street, hospital, police HQ, fuel station and harbor terminal landmarks.
- Park, promenade, beach, ocean, palm trees, streetlights, bus stops, parked cars, shopfronts, street furniture and moving traffic.
- Fog, ambient lighting, warm directional sunlight and camera tuning.

## Stage 2 upgrade included in this same ZIP
- Market shop row with shutters, display windows and awnings.
- Zebra crossings, pedestrian refuge islands and traffic signal props.
- Roadside trees, planters, benches and litter bins.
- Five moving traffic cars following a waypoint loop on the boulevard.
- The upgrade is integrated into the existing city builder; no second project or separate ZIP is needed.

## Build the city scene
1. Open the `SolaraCoast` folder in **Unity 2022.3 LTS** (recommended) or a compatible Unity 6 release.
2. Allow Unity Package Manager to install URP and the listed packages.
3. In Unity, choose **Tools → Pakistan Life 3D → Build Complete City Scene**.
4. The generated scene is saved to `Assets/_SolaraCoast/Scenes/SolaraCoast_Prototype.unity`.
5. Open that scene and press Play to test the prototype systems.

## Android build
A native Android APK must be compiled by Unity with Android Build Support, Android SDK/NDK and OpenJDK. Set the target architecture to ARM64 and build for Android. This ZIP does not contain a compiled APK and cannot be run by simply opening the ZIP on Android.

## Important visual/technical limits
The city geometry is generated from Unity primitive meshes and procedural materials. It gives a larger, more detailed playable prototype but is **not photorealistic GTA V-level art**. Production-quality realism requires authored/appropriately licensed character and vehicle models, texture maps, animations, sound, optimized lighting, QA and device profiling. The source project is a starter framework; some systems are foundations and need scene-level integration and testing before a release build.

## Mobile performance
Use the included graphics manager and begin testing on Low/Medium quality. Keep shadows, realtime lights and draw distance conservative on 4 GB RAM devices. Higher settings may be suitable for stronger phones but must be profiled on-device.
