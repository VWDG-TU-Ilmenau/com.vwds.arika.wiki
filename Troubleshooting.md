# Troubleshooting

## The avatar does not hold the phone

- Make sure `IKControl.ikActive` is on.
- The Animator layer needs **IK Pass** enabled (it is in the included controllers; check it if you use your own controller).
- `IKControl` starts 3 seconds after the scene loads. Wait a moment after AR tracking starts.
- Check that `Handedness` matches the hand target you assigned.

## The avatar jumps around or turns too often

Widen the thresholds on `Move`: raise `MaximumHeadRotation`, lower `MinimumPhoneDistanceFromUser` or raise `MaximumPhoneDistanceFromUser`. See [Using ARIKA](Using-ARIKA#common-tweaks).

## The avatar slides instead of walking, or walks in place

Adjust `Move.VelocityMultiplyer`. Increase `FramesWindow` for steadier but slower reaction.

## The avatar is floating or below the floor

ARIKA places the root at world `y = 0`. Make sure your XR Origin sits at floor level, or (for DPIK) that the `ARWorldBehavior` object is at floor height.

## ARIKA Sample shows missing scripts

The ARIKA Sample scene uses **AR Session Origin**, which has been deprecated since AR Foundation 5 in favour of **XR Origin**. If the scene shows missing scripts in your Unity version, delete `AR Session Origin` and add **GameObject → XR → XR Origin (Mobile AR)** instead.

## Ready Player Me samples do not compile

Install the Ready Player Me Unity SDK first, or delete the imported Ready Player Me sample folders if you don't need them. See [Custom Avatars and Ready Player Me](Custom-Avatars-and-Ready-Player-Me) for the status of the Ready Player Me service.

## DPIK components missing in a device build

`MoveFace.cs` and `FaceTrackingToAvatar.cs` are wrapped in `#if UNITY_IOS && UNITY_EDITOR`. The classes only exist in the Editor while the build target is iOS. In a player build on the iPhone `UNITY_EDITOR` is not defined, so the components are stripped.

Workaround until this is changed in the package: change the guard in both files (and the matching one in `ArikaRpmAvatarLoader.cs`) to `#if UNITY_IOS`.

## DPIK: avatar does not move / NullReferenceException in MoveFace

- Add a GameObject with `ARWorldBehavior` to the scene. `MoveFace` reads `ARWorldBehavior.Instance`.
- Load an avatar. `MoveFace` is only enabled after `ArikaRpmAvatarLoader` finishes loading.
- Check that `FaceTrackingToAvatar.FaceObject` is assigned and actually follows the face (via `DisplayFaceInfo.faceControlledObject`).

## DPIK: NullReferenceException in DisplayFaceInfo

`DisplayFaceInfo` writes to `m_DistanceText` every frame when a face-controlled object is set. Assign a TextMeshPro text to **Distance Text**, or remove the debug component.

## DPIK: no face tracking

- The device must support face tracking with the world-facing camera (TrueDepth camera, A12 or newer). `DisplayFaceInfo` reports this on screen.
- `ARCameraManager.requestedFacingDirection` must be **World**.
- Face tracking must be enabled in the Apple ARKit XR settings.

## Face expressions don't show

The avatar's blend shapes must be named `jawOpen`, `smileLeft`, `smileRight`, `browDownLeft`, `browDownRight`, `blinkLeft`, `blinkRight`, or you must edit the mapping. See [Custom Avatars and Ready Player Me](Custom-Avatars-and-Ready-Player-Me#blend-shapes-for-dpik).

## Warnings about FindObjectOfType

Unity 6 marks `FindObjectOfType` as obsolete. The warnings are harmless; the calls can be replaced with `FindAnyObjectByType`.
