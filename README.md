# Volunteers and faces: enrol and identify

![Android 7+](https://img.shields.io/badge/Android-7.0%2B-3DDC84) ![on-device](https://img.shields.io/badge/inference-on--device-orange)

## What's new

**0.1.0** — first cut

- Enrol and identify entirely on the device
- Quality and duplicate checks on enrolment
- Liveness-gated 1:N search
- Delete one or clear everything

**Unreleased** — planned

- Edit name and note in place
- Search and page through the gallery
- Bulk import from a folder of photos
- Show the top three candidates, not only the best

## About

Keeps a small on-device gallery of volunteers: enrol someone once, then ask who is this for any photo. Checks volunteers in for a shift so coordinators know who is actually on the ground.

Built on the on-device FaceOnLive SDK ([Android SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)). Nothing is uploaded for the check itself.

## Getting started

1. Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`.
2. Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`.
3. Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
4. Run it on a real arm64 phone. The emulator camera is not good enough for liveness.
5. Enrol one person from a photo, then use *Who is this?* with a different photo of them.

## Links

Want the document and the face checked together? That is what [idv-agent](https://github.com/faceonlive/idv-agent) is for.
