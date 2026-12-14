# Installation

## Requirements

| | Version |
|---|---|
| Unity | 6000.0.22f1 or newer |
| AR Foundation | 6.0.3 (installed automatically) |
| ARKit XR Plugin | 6.0.2 (installed automatically) |
| ARCore XR Plugin | 6.0.2 (installed automatically) |
| TextMeshPro | Needed by `DisplayFaceInfo` (part of Unity UI in Unity 6) |

**Devices**

- ARIKA: any ARKit or ARCore phone.
- DPIK: an iPhone or iPad with a TrueDepth front camera and an A12 Bionic chip or newer, so ARKit can run world tracking and face tracking at the same time.

## Add the package

### Option A: Package Manager

1. Open **Window → Package Manager**.
2. Click **+ → Add package from git URL…**
3. Enter `https://github.com/VWDG-TU-Ilmenau/com.vwds.arika.git`

To use a specific release, append its tag: `...arika.git#2.0.3`. Released tags are listed on the [releases/tags page](https://github.com/VWDG-TU-Ilmenau/com.vwds.arika/tags).

### Option B: manifest.json

Add this line to `Packages/manifest.json`:

```json
"com.vwds.arika": "https://github.com/VWDG-TU-Ilmenau/com.vwds.arika.git#2.0.3"
```

## Configure XR

1. **Edit → Project Settings → XR Plug-in Management**.
2. On the iOS tab tick **ARKit**. On the Android tab tick **Google ARCore**.
3. For iOS, set a **Camera Usage Description** in **Player Settings → Other Settings**.
4. For Android, set **Minimum API Level** to what ARCore requires and use **IL2CPP / ARM64**.

## Import samples

In the Package Manager select **ARIKA**, open the **Samples** tab and click **Import** next to a sample:

| Sample | Needs |
|---|---|
| ARIKA Sample | Nothing extra |
| Ready Player Me Sample | Ready Player Me Unity SDK (`ReadyPlayerMe.Core`) |
| ARIKA 2 - Face Sample | Ready Player Me Unity SDK, iOS build target |

Samples are copied to `Assets/Samples/ARIKA/<version>/`.

> The Ready Player Me samples will not compile until the Ready Player Me SDK is in the project. If you only need ARIKA, import just the **ARIKA Sample**. See [Custom Avatars and Ready Player Me](Custom-Avatars-and-Ready-Player-Me).

Next: [Using ARIKA](Using-ARIKA) or [Using DPIK](Using-DPIK).
