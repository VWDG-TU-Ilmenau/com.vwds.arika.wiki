# ARIKA Wiki

**ARIKA** is a Unity package that gives a smartphone AR user a full-body avatar driven by the phone in their hand. It also contains **DPIK** (dual-point IK, also called ARIKA 2), which adds front-camera face tracking for more accurate head and body placement and live facial expressions.

## Which technique should I use?

| | ARIKA | DPIK |
|---|---|---|
| Platforms | iOS and Android | iOS only (ARKit) |
| Cameras used | Back camera (world tracking) | Back camera **and** front camera at the same time |
| Head | Looks toward the phone | Real head rotation and facial blend shapes |
| Body placement | Fixed offset behind the phone | Under the tracked face |
| Accuracy | Baseline | Better positional accuracy for 18 of 19 joints and about 9° less head rotation error than ARIKA (see [Publications](Publications)) |
| Setup effort | Drop in a prefab | Prefab plus a few scene references |

Use **ARIKA** when you need Android support or the simplest setup. Use **DPIK** when you target modern iPhones and want the most accurate and expressive avatar.

## Pages

1. [Installation](Installation)
2. [How It Works](How-It-Works)
3. [Using ARIKA](Using-ARIKA)
4. [Using DPIK](Using-DPIK)
5. [Emotes and Gestures](Emotes-and-Gestures)
6. [Custom Avatars and Ready Player Me](Custom-Avatars-and-Ready-Player-Me)
7. [Component Reference](Component-Reference)
8. [Troubleshooting](Troubleshooting)
9. [Publications](Publications)

## Package at a glance

```
com.vwds.arika
├── Runtime
│   ├── Prefabs          ARIKA Avatar, ARIKA-Emote Avatar Variant, PhoneModel
│   ├── Scripts          Move, IKControl, EmoteController, FollowObject, PhoneModelBehaviour
│   │   ├── arika-face   DPIK: MoveFace, FaceTrackingToAvatar, DisplayFaceInfo
│   │   └── Utils        ARWorldBehavior
│   ├── Animations       Avatar / Avatar-Emote controllers, walk and gesture clips (Mixamo)
│   └── Models           Y Bot
└── Samples~
    ├── ARIKA Sample
    ├── ReadyPlayerArika (Ready Player Me Sample)
    └── ARIKA-Face (ARIKA 2 - Face Sample, DPIK)
```

All runtime code is in the `com.vwds.arika` namespace (DPIK in `com.vwds.arika.face`).
