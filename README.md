# SUTAR releases

Public home for the SUTAR Android builds and the update feed each app checks.
The source code lives in a private repository; nothing here is source.

| File | What it is |
| --- | --- |
| `SUTAR.apk` | The yard owner's build (`com.twwios.sutar`). |
| `SUTAR-Aditya.apk` | Aditya's build (`com.twwios.sutar.aditya`). Installs alongside the yard app and reads the same ledger. |
| `feed/latest.json` | What the yard app reads to check for an update. |
| `feed/aditya/latest.json` | What SUTAR Aditya reads. |

Both APKs are published as releases by the build workflow in the private repo,
and the workflow rewrites the feeds at the same time. They are signed with the
same release key as every earlier version, so they install over the copy already
on the phone.

## Do not edit the feeds by hand

The workflow takes `version`, `url` and `size` from the APK it just built. A feed
whose `version` does not match the APK it points at makes the app offer the same
update forever.
