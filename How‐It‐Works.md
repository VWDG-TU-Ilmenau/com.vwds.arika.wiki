# How It Works

## ARIKA: single-point IK

The only thing a smartphone AR app knows about its user is where the phone is. ARIKA turns that one tracked point into a believable full-body avatar.

1. **Phone proxy.** `PhoneModelBehaviour` copies the AR camera's position and rotation to a `PhoneModel` object every frame.
2. **Hands.** `IKControl` uses Unity's humanoid IK (`OnAnimatorIK`) to put the avatar's right (or left, or both) hand on grabbing points attached to the phone model, so the avatar is holding the phone.
3. **Head.** `IKControl` makes the head look at a `Looking Point` on the phone.
4. **Body.** A `Standing Point` sits at a fixed offset from the phone (1 m down and 0.4 m back). `Move` snaps the avatar's root there, at floor height, when:
   - the phone turns more than `MaximumHeadRotation` (55° by default) away from the avatar's facing direction, or
   - the head-to-phone distance leaves the `MinimumPhoneDistanceFromUser`…`MaximumPhoneDistanceFromUser` range (0.32 m to 0.35 m).
5. **Legs.** `Move` measures the avatar's velocity, filters it over a window of frames (`FramesWindow`, 10 by default) with outlier removal and a median, and feeds it to the animator's `Forward Direction` and `Side Direction` parameters. A blend tree plays idle, walk, walk backward and strafe animations.

This is the technique evaluated in the ISMAR 2022 paper.

## DPIK: dual-point IK

DPIK adds a second tracked point: the user's face, seen by the front camera while the back camera keeps world tracking (ARKit "user face tracking" in a world-tracking session).

1. **Phone and hands** work as in ARIKA.
2. **Face pose.** The `ARFaceManager` tracks the face relative to the camera. A `FaceObj` follows the tracked face.
3. **Body position.** `MoveFace` places the avatar's root directly under the tracked face, at the height of the AR world (`ARWorldBehavior`), instead of using a fixed offset.
4. **Head rotation.** `FaceTrackingToAvatar` combines the phone's world rotation with the face's rotation and applies it to the avatar's head bone.
5. **Expressions.** ARKit blend shape coefficients (jaw open, smile, brow down, blink) are copied to the avatar's matching blend shapes.
6. **Look-at is off.** With `IKControl.IsFaceTracked` enabled, the look-at-the-phone behaviour is skipped, because the head is driven by the real face.

In the published evaluation DPIK was more accurate than ARIKA for 18 of 19 joints, cut head rotation error by more than 9°, and received higher user experience ratings. See [Publications](Publications).
