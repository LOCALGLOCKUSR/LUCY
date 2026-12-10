# Lucy by blckwall

Lucy is a privacy companion. She sits in your browser and on your Discord servers, and tells you what a website collects and shares, before you hand anything over.

> **Status: beta.** The browser extension and the Discord bot are being tested. Install Lucy from [blckwall.tech/install](https://blckwall.tech/install/): Firefox gets a build signed by Mozilla that updates itself; Chrome, Edge, Brave and Opera get an unlisted Chrome Web Store listing as soon as it is approved. Follow the news on [blckwall.tech](https://blckwall.tech) or on our [Discord server](https://discord.gg/NYY7gwRBSk).

## What Lucy does

### In your browser (Chrome, Edge, Brave, Opera, Firefox)
- **Page score out of 100**: trackers, third-party cookies, third-party requests and fingerprinting techniques (canvas, WebGL, audio, fonts) seen on the page.
- **Optional tracker blocking**, which you can turn off site by site.
- **Privacy policy reader**: press “Analyse” and Lucy summarises what the policy announces about sharing, sale of data, transfers outside the EU, retention and your rights.
- **Scam and lookalike warnings**: known scam sites and addresses that imitate well-known brands (for example `dlscord.com` instead of `discord.com`).
- **Warning before you type** a password or a card number on an unencrypted page or a lookalike address.

### On Discord
- **Server bot**: scam links, fake Nitro, suspicious files (double extensions, executables), raid waves, and a deletion log that is **off by default** and announced to members when an admin turns it on.
- **User app**: `/check link`, `/check file` in any conversation.

Lucy describes what she **observes** (“this page loads 14 trackers”, “the policy announces sharing with partners”). She never accuses a website of anything.

## Privacy first
The extension analyses pages **on your device**. The pages you visit, your history and page contents are never sent to blckwall. The short list of what is sent, and when, is in [PRIVACY.md](PRIVACY.md).

## Skills
Lucy will be extensible with **skills**: small, declarative rule files (no code) that teach her to spot new things. See [skills/](skills/README.md).

## Report something
- A website wrongly flagged, or a scam Lucy missed: [open an issue](../../issues/new/choose).
- A security problem: see [SECURITY.md](SECURITY.md). Please do not open a public issue.

---
© 2026 TACTICOOL (TCT), operator of blckwall.tech. All rights reserved: see [LICENSE](LICENSE).
“blckwall”, “Lucy”, the blckwall logo and the Lucy mascot are trademarks: see [TRADEMARKS.md](TRADEMARKS.md).
