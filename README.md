# KornDog Radio TV - staging downloads

Test builds of the KornDog Radio TV Android TV app. **Staging only, not a release.**

- `KornDogRadioTV-staging.apk`: legacy staging build 16 (unchanged).
- `KornDogRadioTV-staging-17.apk`: current test build, permanent filename for Downloader code **2961699**.
- `SHA256SUMS.txt`: checksums to verify downloads.

The APK contains no passwords, server keys or tokens. Source code lives in a private repository.

Build: staging 16, UI refinement (ui/vintage-radio, source commit 0bbb670, CI 1d6ebe2).

Current test build (Downloader code 2961699): `KornDogRadioTV-staging-17.apk`. The filename is permanent so the code never changes; it previously held staging build 23 (GhostReader Radio) (real Cloudflare pairing and playback, source ca2f443+06c48ef).

Update (Dec 9, 2026): staging build 38 added VU meters and equalizer following the real audio (source 5c663c2, branch feature/true-audio-meters).

Update (Dec 30, 2026): staging build 39 adds six selectable TV themes while retaining the original radio theme, playback core and signing identity. APK built in Termux; unit tests, package, version, checksum and certificate verified. On-TV smoke testing is still pending. Install as an update without uninstalling or clearing data.

Previous build 38 remains available in Git history at commit `6975d9f4d78e8ce395b70a0bd2e3652cd7a352c9` for server-side rollback (Android does not normally allow downgrades).
