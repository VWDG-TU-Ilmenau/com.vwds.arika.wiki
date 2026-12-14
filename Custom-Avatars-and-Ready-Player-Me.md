# Custom Avatars and Ready Player Me

## Using your own humanoid character (ARIKA)

ARIKA works with any character rigged as a Unity **Humanoid**.

1. Import your model and set **Rig → Animation Type = Humanoid**.
2. Duplicate `ARIKA Avatar.prefab` (or use **Prefab Variant**).
3. Replace the **Y Bot** child with your model, or put your model's Humanoid Avatar on the existing Animator.
4. On the new character object add (or keep) **Animator** (controller `Avatar` or `Avatar-Emote`), **IKControl** and **Move**, and assign:
   - `IKControl.rightHandObj` / `leftHandObj` → the grabbing points under PhoneModel
   - `IKControl.lookObj` → Looking Point
   - `Move.EndMarker` → Standing Point
   - `Move.PhoneObject` → PhoneModel
   - `Move.AvatarFace` → the character's head bone (used for the phone distance check)
5. Adjust the grabbing points so the hands meet the phone naturally for your character's proportions.

The `ARIKA/Avatar` ScriptableObject (**Create → ARIKA → Avatar**) stores a name and height. `Move.ChangeAvatarHeight` is a placeholder and does not scale the avatar yet.

## Ready Player Me

The **Ready Player Me Sample** and **ARIKA 2 - Face Sample** load avatars at runtime with `ArikaRpmAvatarLoader`, which uses the Ready Player Me Unity SDK (`ReadyPlayerMe.Core`, `AvatarObjectLoader`).

What the loader does after loading:

1. Parents the downloaded avatar under the ARIKA object.
2. Copies its Humanoid Avatar to the ARIKA Animator and removes the avatar's own Animator.
3. Sets `Move.AvatarFace` (or `MoveFace.AvatarFace` when `isFace` is on) to the head bone and enables the movement script.
4. For DPIK, passes the avatar's `SkinnedMeshRenderer` to `FaceTrackingToAvatar.SetAvatarRenderer`.

> **Service status:** Ready Player Me was acquired by Netflix in December 2025 and its public avatar service has been shut down ([TechCrunch](https://techcrunch.com/2025/12/19/netflix-acquires-gaming-avatar-maker-ready-player-me/), [Unity Discussions](https://discussions.unity.com/t/end-of-services/1698428)). Avatar URLs such as `https://api.readyplayer.me/v1/avatars/....glb` may no longer download. Options:
> - Use avatars you already exported as `.glb`/`.fbx`, import them as Humanoid and set them up as described above.
> - Use another avatar provider and replace `AvatarObjectLoader` in `ArikaRpmAvatarLoader` with that provider's loader, keeping steps 1–4.

## Blend shapes for DPIK

`FaceTrackingToAvatar` looks blend shapes up by name on the avatar's `SkinnedMeshRenderer`:

`jawOpen`, `smileLeft`, `smileRight`, `browDownLeft`, `browDownRight`, `blinkLeft`, `blinkRight`

If your character uses other names (for example the ARKit names `mouthSmileLeft`, `eyeBlinkLeft`), edit `GetBlendShapeName` in `FaceTrackingToAvatar.cs`. Shapes that are not found are skipped. ARKit coefficients (0–1) are multiplied by 100 to match Unity's blend shape weight range.
