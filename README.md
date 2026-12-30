# Solara Coast — Unity 3D (URP) Open-World Mobile Game

An original 3D open-world mobile game starter project built for **Unity 2022.3 LTS / Unity 6** using **C#** and **Universal Render Pipeline (URP)**, engineered specifically for **4GB RAM Android devices** with offline single-player support and multiplayer-ready architecture.

> **Important Note on Compilation:** This archive contains the complete Unity C# source project and a one-click Editor Scene Builder. Because Unity 3D and the Android SDK/NDK are required to compile native ARM64 binaries, build the final `.apk` locally following the instructions at the bottom of this file.

## Original Setting & Protagonists
- **City:** *Solara Coast* — coastal open-world prototype containing Downtown Skyscrapers, Palm Harbor Beach, Solara International Airport, Ridgewood Village, roads, and enterable interior portals.
- **Playable Protagonists:**
  - **Mateo Cruz** (Male) — Harbor mechanic & precision getaway driver.
  - **Zara Al-Mansoor** (Female) — Investigative journalist & agile tactician.
- **Starter Story Missions:**
  1. *Harbor Welcome* — Meet the contact near Palm Harbor and secure a vehicle.
  2. *Pier Heist* — Retrieve the dockyard ledger, trigger a wanted level, and lose the police.
  3. *Runway Escape* — Deliver the package to Solara International Airport before lockdown.

## What Is Included (Stage 1 Playable Prototype + Core Architecture)
| System | Script(s) | Status |
|---|---|---|
| Core Game & Dual-Character Switch | `GameManager.cs`, `CharacterSwitcher.cs`, `ServiceLocator.cs` | Complete |
| 4GB RAM Graphics & FPS Manager | `GraphicsSettingsManager.cs` | Complete (Low/Med/High, 30/45/60/Max FPS) |
| Save / Load System (JSON) | `SaveLoadSystem.cs` | Complete |
| Third-Person Controller | `ThirdPersonController.cs`, `PlayerCameraRig.cs`, `HealthAndCombat.cs` | Walk, Run, Jump, Swim, Climb, Melee |
| Vehicles (Cars, Bikes, Trucks, Buses) | `VehicleController.cs`, `VehicleInteraction.cs` | WheelCollider Physics + Enter/Exit |
| Boats, Helicopters, Airplanes | `AircraftAndBoatController.cs` | Buoyancy & Flight Controls |
| Traffic & Pedestrian AI | `TrafficVehicleAI.cs`, `PedestrianAI.cs`, `WaypointNode.cs` | Waypoint Graph + Flee/Brake AI |
| Police AI & Wanted System | `PoliceAIAndWantedSystem.cs` | 0–5 Stars, Cruiser & Heli Chases |
| Missions & Cutscenes | `MissionData.cs`, `MissionManager.cs`, `CutsceneDirector.cs` | 3 Starter Missions + Letterbox Camera |
| World Streaming & Interiors | `WorldStreamingManager.cs`, `InteriorPortal.cs` | Distance Streaming + Enterable Portals |
| Inventory, Weapons & Customization | `InventoryAndCustomization.cs` | Loadout, Outfits, Hairstyles, Shops |
| Weather & Day/Night Cycle | `DayNightWeatherSystem.cs` | 24h Cycle, Sunset, Rain & Storm Lightning |
| Mobile UI, Touch & Minimap/GPS | `MobileInputController.cs`, `HUDAndMinimapController.cs`, `SettingsMenuController.cs` | Joystick, Camera Drag, Driving UI |
| Multiplayer-Ready Architecture | `INetworkTransport.cs`, `OfflineNetworkStub.cs` | Sync Snapshots & Offline Stub |
| One-Click Scene Builder | `Editor/SolaraCoastSceneBuilder.cs` | Generates Complete Playable Scene |

## Quick Start in Unity
1. Install **Unity Hub** and **Unity 2022.3 LTS** (or Unity 6) with the **Android Build Support** module (includes OpenJDK + Android SDK & NDK Tools).
2. Extract `SolaraCoast_UnityProject.zip` to a folder on your PC (e.g., `C:\UnityProjects\SolaraCoast`).
3. Open Unity Hub -> **Add** -> **Add project from disk** -> select the extracted `SolaraCoast` folder.
4. When Unity opens and finishes compiling scripts, run the menu command:
   **Tools → Solara Coast → Build Stage 1 Prototype Scene**
5. Press **Play** in the Editor to test movement, character switching (`Tab` or on-screen Switch button), driving (`E` or Enter button), wanted stars (`F` or attack/hijack), weather, and missions.

## Android APK Build Instructions (Optimized for 4GB RAM Phones)
1. Go to **File → Build Settings → Android** and click **Switch Platform**.
2. Open **Edit → Project Settings → Player → Android**:
   - **Company Name:** `SolaraStudio`
   - **Product Name:** `Solara Coast`
   - **Package Name:** `com.solarastudio.solaracoast`
   - **Minimum API Level:** Android 8.0 (API 26)
   - **Target API Level:** Automatic (highest installed, API 34+)
   - **Scripting Backend:** **IL2CPP**
   - **Target Architectures:** **ARM64** only (smaller APK, faster on modern 4GB phones)
   - **Managed Stripping Level:** Medium
   - **Graphics APIs:** Vulkan (fallback OpenGLES3)
3. Open **Edit → Project Settings → Quality / URP Asset**:
   - Disable HDR & Depth Texture on the **Low** URP asset.
   - Set Shadow Cascade Count to `1` on Low/Medium, `2` on High.
   - Use **ASTC 6x6** texture compression under Build Settings → Texture Compression.
4. Return to **File → Build Settings**:
   - Ensure `Assets/_SolaraCoast/Scenes/SolaraCoast_Prototype.unity` is checked in **Scenes In Build**.
   - Click **Build** (or **Build And Run** with a USB-connected Android phone with USB Debugging enabled).
   - Save as `SolaraCoast_Stage1.apk` and install on your phone.

## Progressive Development Roadmap
- **Stage 1 (Included):** Playable city prototype, dual-character switching, third-person locomotion, cars/boats/aircraft physics, traffic & pedestrian AI, police wanted system, 3 starter missions, day/night & weather, save/load, mobile touch UI, offline multiplayer stubs.
- **Stage 2 (Next):** Replace primitive placeholder meshes with modular rigged humanoid models, vehicle GLB/FBX meshes, Animator Controllers, Audio clips (engine, footsteps, rain, sirens), and baked Occlusion Culling.
- **Stage 3:** Expand Solara Coast into full 2×2 km streamed terrain chunks, 10+ enterable interiors (hotel, mall, safehouse, garage, diner), custom story cinematics, and full weapon wheel UI.
- **Stage 4:** Wire `INetworkTransport` to Unity Netcode for GameObjects (or Photon Fusion / Mirror) for co-op free-roam and multiplayer lobbies.

## Stage 1.5 Mobile + Visual Upgrade (included in this revision)
- Adds procedural building window panels and rooftop details.
- Adds palm trees, sidewalks and street lamps around the starter city.
- Adds simple original head/hair meshes to the two placeholder protagonists.
- Adds simple cabin and wheel visuals to the starter car.
- Adds four WheelColliders to the starter car in the Scene Builder.
- Adds fallback on-screen touch controls (move/look, sprint, jump, attack, enter/exit, switch character, accelerate, brake and steering) so the generated scene does not depend on a separately authored UI prefab.

### Important prototype limitations
- Characters and environment details are still primitive/procedural placeholder art, not production-quality rigged models or GTA-scale assets.
- The starter car uses WheelCollider physics, but the boat/aircraft and AI systems still need real-device tuning.
- This project has not been compiled or tested in Unity in this environment. Open it in Unity and resolve any editor/package warnings before building an APK.
- A computer with Unity Editor and Android Build Support is still required to produce the native APK. The Android phone can run the resulting APK; it cannot realistically build this full Unity project itself.
