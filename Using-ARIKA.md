# Using ARIKA

## Fastest path: the sample

1. Import **ARIKA Sample** ([Installation](Installation)).
2. Open `Assets/Samples/ARIKA/<version>/ARIKA Sample/Scenes/SampleScene.unity`.
3. Build and run on a phone.

## Add ARIKA to your own scene

### 1. Set up AR

Your scene needs the standard AR Foundation objects:

- **AR Session**
- **XR Origin (Mobile AR)** with an **AR Camera Manager** on its camera

Add them with **GameObject → XR → AR Session** and **GameObject → XR → XR Origin (Mobile AR)**.

### 2. Add the avatar

Drag `Packages/ARIKA/Runtime/Prefabs/ARIKA Avatar.prefab` into the scene, at the origin.

The prefab is already wired:

```
ARIKA Avatar
├── PhoneModel           PhoneModelBehaviour (follows the AR camera)
│   ├── Model            phone mesh
│   ├── Right Grabbing Point   ← IKControl.rightHandObj
│   ├── Left Grabbing Point    ← IKControl.leftHandObj
│   ├── Looking Point          ← IKControl.lookObj
│   └── Standing Point   FollowObject (Target = PhoneModel) ← Move.EndMarker
└── Y Bot                Animator (Avatar.controller), IKControl, Move
```

`PhoneModelBehaviour` finds the `ARCameraManager` in the scene by itself, so there is nothing else to assign.

### 3. Build

Build to iOS or Android. When the session starts, the avatar stands about 40 cm behind and 1 m below the phone, holds it in its right hand and walks when you walk.

> `IKControl` waits 3 seconds after start before it looks up the phone (`InitializeIK`). This gives AR tracking time to start.

## Common tweaks

All on the **Y Bot** object unless noted.

| Goal | Change |
|---|---|
| Left-handed user | `IKControl → Handedness = LeftHanded` |
| Both hands on the phone | `IKControl → Handedness = BothHands` |
| Turn IK off (pure animation) | `IKControl → ikActive = false` |
| Avatar turns with the phone sooner or later | `Move → MaximumHeadRotation` (degrees, default 55) |
| Avatar re-positions less often | Widen `Move → MinimumPhoneDistanceFromUser` / `MaximumPhoneDistanceFromUser` (default 0.3195 m to 0.35 m) |
| Walk animation too strong or weak | `Move → VelocityMultiplyer` (default 1) |
| Smoother but laggier walking | Increase `Move → FramesWindow` (default 10) |
| Different body offset from the phone | Move the **Standing Point** under PhoneModel. `FollowObject` currently uses a hard-coded offset of (0, -1, -0.4), so change it in code too. |
| Grip looks wrong for your phone or avatar | Move **Right/Left Grabbing Point** under PhoneModel |

## Showing the avatar to others (VR / remote users)

`Move.isVR = true` switches the avatar to a smooth-follow mode: the body lerps toward the Standing Point and turns when the difference is larger than 40°. Use this for the copy of an AR user's avatar that a remote (for example VR) user sees, as in UniteXR. Networking is not part of this package: sync the phone pose to the remote client and drive `PhoneModel` from it.

## Next

- Add gestures: [Emotes and Gestures](Emotes-and-Gestures)
- Use your own character: [Custom Avatars and Ready Player Me](Custom-Avatars-and-Ready-Player-Me)
- Upgrade to face tracking: [Using DPIK](Using-DPIK)
