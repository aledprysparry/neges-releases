# Neges releases

Signed Android builds of Neges, a Welsh translation app. Each release holds one APK.

`latest.json` names the newest build. Installed copies of Neges read it at most once a day and offer the update. Neges checks each download against the sha256 in `latest.json`, and Android installs an update only when it is signed with the same key as the app already on the phone.

Builds are published by `scripts/publish.sh` in the Neges repository, and only after the emulator smoke test has passed for that exact file.
