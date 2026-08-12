# Privacy Policy for voxclone

**Effective date:** 12 Aug 2026

voxclone is a free, open-source, local-AI voice-cloning app for iOS and Android. This policy
explains what happens to your data when you use it.

## The short version

voxclone does not collect, transmit, or store your voice recordings, cloned voice profiles, or any
personal data on any server, because voxclone has no server. Every recording and every generated
clip is processed entirely on your device. The only thing voxclone ever sends over the network is a
one-time download of an AI model file — never your voice or your data.

## What voxclone does with your voice

When you record or import a reference clip, it is transcribed and cloned entirely on your device by
on-device AI models (a speech-to-text model and a neural voice-cloning model running locally via
[`@qvac/sdk`](https://github.com/qvac) on your device's CPU/GPU). The recording, the resulting voice
profile, and every clip you generate from it never leave your device — voxclone has no backend to
send them to.

## What data voxclone collects

None. voxclone has no analytics SDK, no crash reporting service, and no telemetry of any kind. We
do not know how many people use the app, what they record, or how they use it — there is no channel
for that information to reach us.

## Network access

The only network request voxclone ever makes is a one-time download of the AI model file(s) from
the QVAC model registry the first time you set up voice cloning, or if you switch models. This is a
one-way download of a public model file — it does not transmit any of your data, and once the model
is downloaded, cloning and generation work fully offline.

## Permissions

voxclone requests the following permissions, used only for the stated purpose — none of them result
in data leaving your device:

| Permission | Platform | Purpose |
|---|---|---|
| Microphone | iOS, Android | Record a reference clip to clone your voice |
| Internet | iOS, Android | One-time AI model download from the QVAC registry only — never used for your voice or usage data |

## Voice profiles and generation history

Every voice profile you create and every clip you generate is stored locally on your device only.
It is never synced, backed up, or transmitted to any server — voxclone has no server-side sync
feature and never will (this is a hard architectural rule of the project, not just a policy
promise). Deleting a voice or clearing your data in Settings removes it from the device permanently.

## Data sharing

voxclone shares no data with anyone, because voxclone collects no data to share. There are no
third-party analytics providers, advertising networks, or data brokers integrated into the app. If
you use the app's Share action on a generated clip, that file is handed to whatever app or service
you explicitly choose on your device — the same as sharing any file from any app.

## Open source

voxclone is open source. You (or anyone) can inspect exactly what the app does, including
everything described in this policy, in the public source repository.

## Children's privacy

voxclone does not knowingly collect data from anyone, including children, because it does not
collect data from anyone, regardless of age. Cloning another person's voice without their
permission is against this app's intended use, regardless of the age of the person doing it.

## Changes to this policy

If this policy changes, the updated version will be posted at this URL with a new "Effective date"
above.

## Contact

Questions about this policy: ngoctam121191work@gmail.com
