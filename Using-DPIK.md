# Using DPIK

DPIK (dual-point IK, also "ARIKA 2") tracks the phone with the back camera and the user's face with the front camera at the same time. It is **iOS only**.

## Requirements

- iPhone or iPad with a TrueDepth camera and an A12 Bionic chip or newer
- Build target: **iOS**, with **ARKit** enabled in XR Plug-in Management
- **Face Tracking** enabled in **Project Settings → XR Plug-in Management → Apple ARKit** (the ARKit face tracking option)
- The Ready Player Me SDK, or your own avatar with ARKit-style blend shapes (see [Custom Avatars and Ready Player Me](Custom-Avatars-and-Ready-Player-Me))

> **Important:** the DPIK scripts (`MoveFace`, `FaceTrackingToAvatar`) are wrapped in `#if UNITY_IOS && UNITY_EDITOR`. Switch the build target to iOS before opening the sample, or the components show as missing scripts. See [Troubleshooting](Troubleshooting#dpik-components-missing-in-a-device-build) for device builds.

## Fastest path: the sample

1. Switch the build target to iOS.
2. Import the Ready Player Me SDK, then the **ARIKA 2 - Face Sample**.
3. Open `Assets/Samples/ARIKA/<version>/ARIKA-Face/ARIKA2 RPM.unity`.
4. Add an `ARWorldBehavior` (step 2 below) and an avatar URL or model, then build to a device.

## Scene setup

### 1. XR Origin and face tracking

On **XR Origin (Mobile AR)**:

- Add an **AR Face Manager**. Set **Maximum Face Count** to 1.
- On the camera's **AR Camera Manager**, set **Facing Direction = World**. ARKit then runs world tracking on the back camera and face tracking on the front camera together.
- Optional: add **DisplayFaceInfo** for an on-screen debug panel (supported face count, tracking mode, face-to-phone distance). It needs an AR Session and TextMeshPro text fields.

### 2. World height anchor

`MoveFace` puts the avatar's feet at the height of `ARWorldBehavior.Instance`. Add an empty GameObject at floor level (for example at the XR Origin) and add the **ARWorldBehavior** component to it. Exactly one is allowed; extra copies destroy themselves.

### 3. Avatar prefab

Place `ARIKA-2 RPM Avatar` (from the sample). It contains:

| Component | Setting |
|---|---|
| `IKControl` | `ikActive = true`, `Handedness = RightHanded`, **`IsFaceTracked = true`** |
| `MoveFace` | `PhoneObject` = PhoneModel, `EndMarker` = Standing Point |
| `FaceTrackingToAvatar` | `FaceObject` = FaceObj |
| `ArikaRpmAvatarLoader` | `isFace = true` |
| `PhoneModelBehaviour` | on PhoneModel |

### 4. Wiring checklist

These references are empty in the prefab. The `ARIKA2 RPM` sample scene already sets the first three; in your own scene, set them yourself:

- [ ] `FaceTrackingToAvatar.faceManager` → the **AR Face Manager** on XR Origin
- [ ] `FaceTrackingToAvatar.phoneCamera` → the **AR Camera Manager** on the Main Camera
- [ ] `FaceObj` should follow the tracked face. In the sample this is done by `DisplayFaceInfo.faceControlledObject`; assign **FaceObj** there.
- [ ] An `ARWorldBehavior` exists in the scene
- [ ] `FaceTrackingToAvatar.avatarRenderer` and `MoveFace.AvatarFace` are filled in automatically when `ArikaRpmAvatarLoader` loads the avatar. With your own avatar, assign the face `SkinnedMeshRenderer` and head bone yourself and call `SetAvatarRenderer(renderer)`.

### 5. Load the avatar

`ArikaRpmAvatarLoader.LoadAvatar(url)` is not called automatically (the call in `Start` is commented out). Call it from your UI or a script:

```csharp
using com.vwds.arika.readyplayerme;

public class LoadOnStart : UnityEngine.MonoBehaviour
{
    public ArikaRpmAvatarLoader loader;
    public string avatarUrl;

    void Start() => loader.LoadAvatar(avatarUrl);
}
```

Until an avatar is loaded, `Move`/`MoveFace` stay disabled and `FaceTrackingToAvatar` does nothing.

## What gets driven

| Avatar part | Source |
|---|---|
| Hand | Phone pose (IK), same as ARIKA |
| Root position | Tracked face position projected to floor height |
| Root rotation | Phone yaw, when the phone turns past `MaximumHeadRotation` |
| Head bone rotation | Phone rotation × face rotation |
| Blend shapes | ARKit `JawOpen`, `MouthSmileLeft/Right`, `BrowDownLeft/Right`, `EyeBlinkLeft/Right` → `jawOpen`, `smileLeft/Right`, `browDownLeft/Right`, `blinkLeft/Right` |
| Legs | Velocity-based walk blend tree, same as ARIKA |

To drive more expressions, extend `GetBlendShapeName` in `FaceTrackingToAvatar` with more `ARKitBlendShapeLocation` cases.
