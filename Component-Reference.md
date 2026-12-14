# Component Reference

Namespace `com.vwds.arika` unless noted.

## PhoneModelBehaviour

Copies the AR camera's pose to this object every frame. Put it on the phone proxy.

| Field | Description |
|---|---|
| `cameraManager` (`ARCameraManager`) | Found automatically in `Start` with `FindObjectOfType` |

| Method | Description |
|---|---|
| `UpdateTransform()` | Copies position and rotation from the camera |

## FollowObject

Places this object at a fixed offset `(0, -1, -0.4)` in the yaw-only frame of `Target`, then unparents it. Used for the **Standing Point** where the avatar's root goes.

| Field | Description |
|---|---|
| `Target` | The phone proxy |

| Method | Description |
|---|---|
| `UpdateTransform()` | Recomputes the position. Called by `Move` / `MoveFace` when the avatar re-positions. |

## IKControl

`[RequireComponent(typeof(Animator))]`. Drives hand IK and head look-at in `OnAnimatorIK`. The Animator layer must have **IK Pass** enabled.

| Field | Default | Description |
|---|---|---|
| `ikActive` | false (true in prefabs) | Master switch for IK |
| `rightHandObj`, `leftHandObj` | | IK targets for the hands |
| `lookObj` | | Look-at target for the head (weight 0.5) |
| `Handedness` | `RightHanded` | `LeftHanded`, `RightHanded` or `BothHands` |
| `IsPointing` | false | Set by `EmoteController` |
| `IsFaceTracked` | false | When true, skips look-at so face tracking can drive the head (DPIK) |
| `isCrouch` | false | Reserved, not used |

| Method | Description |
|---|---|
| `InitializeIK()` | Finds the `PhoneModelBehaviour`. Invoked 3 s after `Start`. |
| `PointHand()` | Sets the Animator bool `Point` from `IsPointing` |
| `GetAnimator()` | Returns the Animator |

## Move (ARIKA)

Positions the avatar from the phone and drives locomotion animation.

| Field | Default | Description |
|---|---|---|
| `EndMarker` | | Standing Point with `FollowObject` |
| `PhoneObject` | | Phone proxy |
| `AvatarFace` | | Head bone, used for the head-to-phone distance |
| `VelocityMultiplyer` | 1 | Scales velocity sent to the Animator |
| `isVR` | false | Smooth-follow mode for viewing the avatar from VR / remote |
| `FramesWindow` | 10 | Frames per velocity filter window |
| `MinimumHeadRotation` | 30 | Reserved |
| `MaximumHeadRotation` | 55 | Phone/avatar yaw difference (°) that triggers a turn |
| `MinimumPhoneDistanceFromUser` | 0.3195 | Re-position when head-phone distance is below this (m) |
| `MaximumPhoneDistanceFromUser` | 0.35 | Re-position when head-phone distance is above this (m) |
| `offset` | | Reserved |

Animator parameters written: `Forward Direction`, `Side Direction` (float).

## EmoteController

See [Emotes and Gestures](Emotes-and-Gestures). Methods `OnWave`, `OnBeckon`, `OnConfirm`, `OnDecline`, `OnPointStart`, `OnPointing`, `OnPointEnd`; matching `UnityEvent`s `Wave`, `Beckon`, `Confirm`, `Decline`, `PointStart`, `Pointing`, `PointEnd`.

## Avatar (ScriptableObject)

**Create → ARIKA → Avatar**. Fields `Name`, `Height`. `AvatarProperty` is a serializable `(blendName, value 0–100)` pair. Both are data holders for your own use.

## ARWorldBehavior (global namespace)

Singleton (`ARWorldBehavior.Instance`) that marks the AR world's floor height. Required by `MoveFace`.

## DPIK components (`com.vwds.arika.face`, iOS only)

### MoveFace

Same fields and behaviour as `Move`, except that in AR mode the avatar root is placed at the tracked face's x/z position and at `ARWorldBehavior.Instance` height every frame. The distance-based re-positioning is disabled. Requires `FaceTrackingToAvatar` on the same object.

### FaceTrackingToAvatar

| Field | Description |
|---|---|
| `avatarRenderer` | Face `SkinnedMeshRenderer`. Set via `SetAvatarRenderer`. |
| `phoneCamera` | `ARCameraManager` of the AR camera |
| `FaceObject` | Object that follows the tracked face |
| `faceManager` | `ARFaceManager` |

| Method | Description |
|---|---|
| `SetAvatarRenderer(SkinnedMeshRenderer)` | Assigns the renderer, caches the head bone and starts driving the face |

In `LateUpdate` it copies ARKit blend shapes to the avatar and sets the head bone rotation to `phoneCamera.rotation × FaceObject.rotation`.

### DisplayFaceInfo (`UnityEngine.XR.ARFoundation.Samples`)

Adapted from the AR Foundation samples. Requires `ARFaceManager` and `XROrigin`. Shows face tracking support and status in TextMeshPro fields and moves `faceControlledObject` to the tracked face pose before rendering.

## ArikaRpmAvatarLoader (sample, `com.vwds.arika.readyplayerme`)

| Field | Description |
|---|---|
| `avatarUrl` | Ready Player Me avatar URL or shortcode |
| `isFace` | true for DPIK (`MoveFace`), false for ARIKA (`Move`) |

| Method | Description |
|---|---|
| `LoadAvatar(string url)` | Downloads the avatar and connects it to ARIKA. Not called automatically. |
