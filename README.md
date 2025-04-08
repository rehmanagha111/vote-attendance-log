# Members and faces: audit trail

Logs every decision for the members to an append-only file, with no images, and can purge by age.

Sample-quality code written against the SDK's Kotlin reference. Pin the aar build you use.

## Recipes

### 1. Run it

- [ ] Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
- [ ] Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`.
- [ ] Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
- [ ] Deploy to a phone, not an emulator.
- [ ] Identify a few photos, then watch the history fill. *Purge* removes old entries.

### 2. Change the threshold

Edit `Policy.kt`. The match limit is 0.82 and liveness is 0.55. Move them in small steps and re-test with the same photos each time.

### 3. Adapt it to your own member flow

Checks that a member voting in person at a meeting is on the roll, once. Change the strings and the decision callback; the engine calls stay the same. Rolls change between meetings. Rebuild the gallery from the current roll each time instead of carrying the old one.

### 4. Hook it up to something

The decision comes back as plain Kotlin, so wiring it to a door, a server or another screen is a few lines. For a complete verification service with documents, see https://github.com/faceonlive/idv-agent.

## Credit

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.
