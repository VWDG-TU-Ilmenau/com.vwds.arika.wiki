# Emotes and Gestures

Use the **ARIKA-Emote Avatar Variant** prefab (`Runtime/Prefabs`) to let the user trigger gestures. It adds an `EmoteController` and uses the **Avatar-Emote** animator controller, which plays gestures on an upper-body layer so the legs keep walking.

## Available emotes

| Method | Animator parameter | Animation | Event |
|---|---|---|---|
| `OnWave()` | `Wave` (trigger) | Wave | `Wave` |
| `OnBeckon()` | `Beckoning` (trigger) | Beckoning | `Beckon` |
| `OnConfirm()` | `ThumbsUp` (trigger) | Thumbs up | `Confirm` |
| `OnDecline()` | `ThumbsDown` (trigger) | "No" | `Decline` |
| `OnPointStart()` | `Point` = true | Pointing pose | `PointStart` |
| `OnPointing()` | none | none | `Pointing` |
| `OnPointEnd()` | `Point` = false | back to normal | `PointEnd` |

Each method also fires a `UnityEvent` you can hook up in the Inspector, for example to send the emote over the network or play a sound.

## Hooking up UI buttons

1. Add a Canvas with buttons.
2. In each button's **On Click ()**, drag in the avatar object that has `EmoteController` and pick the method (for example `EmoteController.OnWave`).

For pointing, call `OnPointStart` on press and `OnPointEnd` on release (for example with an `EventTrigger` for Pointer Down / Pointer Up), and `OnPointing` while held if you need continuous updates.

## From code

```csharp
using com.vwds.arika;

var emotes = avatar.GetComponent<EmoteController>();
emotes.OnWave();
emotes.Confirm.AddListener(() => Debug.Log("User confirmed"));
```

## Adding your own emote

1. Add the clip to the `UpperBody` layer of `Avatar-Emote.controller` (use the `UpperBody.mask`).
2. Add a trigger parameter and a transition from the layer's default state.
3. Add a method and a `UnityEvent` to `EmoteController` that calls `animatorController.SetTrigger("YourTrigger")`.

The `Crouch` / `isCrouching` parameters and the `IKControl.isCrouch` field exist in the controllers but are not used by the scripts yet.
