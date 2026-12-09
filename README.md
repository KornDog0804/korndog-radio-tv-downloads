# KornDog Radio TV - staging downloads

Test builds of the KornDog Radio TV Android TV app. **Staging only, not a release.**

- `KornDogRadioTV-staging.apk`: the current staging build (always the same file name)
- `SHA256SUMS.txt`: checksum to verify the download

The APK contains no passwords, server keys or tokens. Source code lives in a private repository.

Build: staging 16, UI refinement (ui/vintage-radio, source commit 0bbb670, CI 1d6ebe2).

Current test build (Downloader code 2961699): `KornDogRadioTV-staging-17.apk`. The filename is permanent so the code never changes; the file now holds staging build 23 (GhostReader Radio) (real Cloudflare pairing and playback, source ca2f443+06c48ef). Build 16 above is unchanged.

Update (Dec 9, 2026): `KornDogRadioTV-staging-17.apk` now holds staging build 38: the VU meters and equalizer follow the real audio (source 5c663c2, branch feature/true-audio-meters).
