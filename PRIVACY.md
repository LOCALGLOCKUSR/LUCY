# What Lucy sends, and when

The browser extension works on your device. Here is the **complete** list of what it sends to blckwall's servers.

| What is sent | When | What it contains |
|---|---|---|
| List download | Automatically, every 12 hours | Nothing about you. The lists are signed by blckwall and checked by the extension. |
| Scam check | When you open a site Lucy does not know | The first few characters of a hash of the site's name, never the address. The server answers with every matching entry and the extension decides locally. |
| Privacy policy text | Only when you press “Analyse” | The text of the policy and your display language, plus your device token if the extension is linked (to check your plan). Not the page you were on, nothing about your browsing. |
| Account link | When you choose to link the extension to your blckwall account | The browser name (for example “Chrome extension”), then a device token. |
| Update check | At most every 6 hours, or when you press “Check for updates” | Nothing: no cookie, no referrer, no identifier. The answer is signed by blckwall; an answer with a wrong signature is ignored. |
| Announcements (news, maintenance) | Every 6 hours | Nothing: a signed list, shown once. |
| Plan check | Every 6 hours, and when you open the Lucy popup | Linked: the device token and the extension version. Not linked: nothing (it only asks whether paid features are locked). |

What is **never** sent: the addresses you visit, your history, the content of pages, cookies, what you type in forms.

Lists, announcements and the update notice are kept signed on your device and checked again at every start: a copy altered on your computer is ignored.

Scores and the history of the last 30 days stay in your browser. In the full tool, Lucy can list a site's cookies (name, domain, lifetime) and delete them when you ask; cookie values are never shown or sent. Settings → “Clear local data” erases them.

## Your account
- If you connect Discord on the account page, Lucy asks only for your username and your list of servers (`identify`, `guilds`). The tokens are encrypted; the server list is read when you open the page, never stored.
- Before any change to a server's Lucy settings, we check with Discord that you still have the "Manage server" permission.
- Passkeys: only the public key is stored.

## Discord bot
- Reads messages only to check links and file names. Message content is not stored; for the settings page it keeps the last 30 alerts as kind and time only.
- One exception, **off by default**: the deletion log. When a server admin turns it on, Lucy announces it to the server, and copies are deleted after 1 to 30 days.
- `/privacy` explains all this inside Discord.

The website [blckwall.tech](https://blckwall.tech) uses no trackers and loads nothing from third parties.

Payments are handled by Stripe: your card number never reaches blckwall.
