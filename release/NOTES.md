PunchPaw 0.1.1 (test build). A free, open source punch compressor for drums and bass (VST3).

**New in 0.1.1:** on Linux there is now one file to double click, `linux/PunchPaw-Setup`. It installs the plugin, the app and the manual, also for DAWs from Flathub, without a password. No sound changes.

One zip: installers for Windows (.exe), macOS (.pkg with an Uninstall app) and Linux (PunchPaw-Setup, double click it), the PDF manual with an interface tour, INSTALL.txt and SHA256SUMS. Everything works offline; the plugin collects nothing.

The installers are not code-signed or notarised. Windows may say "unknown publisher" (More info, Run anyway); macOS may need Privacy and Security, Open Anyway. This is not a sign of harm: the code is open and the zip has SHA256SUMS to check it.

This is a test build: automated tests and pluginval pass in CI, but it has not been checked by ear in real hosts or installed on real Windows and macOS machines yet. See ROADMAP.md.
