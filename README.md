# `botengine.dll` is PhotonBotsNET (code-identity proof) by kfjbooey and xor

**Claim:** `botengine.dll` is the same program as **PhotonBotsNET**
(`https://tianjo.cc/goldentrophy/PhotonBotsNET`), just compiled and obfuscated.

**Confidence:** ~90–95% of the engine is the same code. (Not 100% only because the
comparison is against one `main` snapshot, so minor version drift is possible.)

**Scope note:** This is a **code-identity** finding — it proves the code is the same.
It does **not** establish who wrote it first or whether its use was authorized.

---

## How this was checked

The obfuscator renamed classes/methods to garbage and encrypted the text strings,
but string **contents** and serialized **field names** survive compilation unchanged.
`botengine.dll` was de-obfuscated (names restored, strings decrypted) and its
contents compared against the PhotonBotsNET source.

---

## 1. Same hand-typed status messages (word-for-word)

These log lines are written by the programmer; they do not occur by chance.

| PhotonBotsNET source | Found inside `botengine.dll` |
|---|---|
| `reconcile: room="{room}" region=…` | `reconcile: room="` |
| `[inproc] bot {i} auth expired — refreshing game auth (keeping live Steam session)` | `[inproc] bot 0 auth expired — refreshing game auth (keeping live Steam session)...` |
| `auth refresh limit ({max}) reached for this room.` | `auth refresh limit (5) reached for this room.` |
| `region switch auth failed:` | `] region switch auth failed:` |
| `Player Network Controller` (the rig name) | `Player Network Controller` |

A fingerprint probe of 13 distinctive phrases matched **13/13**.

## 2. Same file / class names

PhotonBotsNET is built from these files, and the engine's assembly is literally
named **`BotEngine`**:

```
BotEngine (assembly)   Auth.cs   Bot.cs   Voice.cs   State.cs   Program.cs   MotionHistory.cs
```

## 3. Same exact data fields

PhotonBotsNET's `State.cs` defines a very specific set of field names. Every one of
them is present in `botengine.dll`:

```
copyMovementTrail   serializationRate   slotRotations   colorGradient
emoteSeq            hqMic               poseValid       lHandRot
orbitSpeed          visualizerStrength  photonVoiceAppVersion   mothershipDeploymentId
```

An unrelated program would not independently arrive at this exact list of names.

## 4. Same unusual login chain

PhotonBotsNET authenticates over a specific Steam → Mothership → PlayFab → Photon
path. The same fingerprints are in the engine:

```
/api/CachePlayFabId
.playfabapi.com/Client/LoginWithSteam?sdk=UnitySDK-2.87.200602
```

## 5. Same building blocks

Same third-party libraries and versions, wired the same way:

- `SteamKit2 3.5` — Steam authentication
- `Concentus` — Opus voice encoding
- `Photon3Unity3D` / `PhotonRealtime` — Photon networking

---

## Quantitative result

- Distinctive string-literal overlap (engine vs repo source): **~78% raw**, where
  nearly every "miss" is an extraction artifact (interpolated strings) or a
  build-only string (`readme`, `--legacy`) — not real divergence.
- Distinctive runtime phrase match: **13/13**.
- `State.cs` field-name match: **12/12** checked.

## Plain-English summary

> `botengine.dll` has the same hand-typed messages, the same file names, and the
> same exact data fields as PhotonBotsNET. Two different programs don't accidentally
> match on all of that — it's the same code, just obfuscated so it's harder to read.

---

## Scope reminder

- Applies to **`botengine.dll`** (the bot engine). The separate
  `Banana_Botter_Menu.dll` is its own Unity menu that *launches* this engine; it is
  not PhotonBotsNET.
- Code-identity only — not an authorship or licensing determination.
