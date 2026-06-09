---
layout: default
title: Rooster — Privacy Policy
---

# Rooster — Privacy Policy

**Effective date:** June 9, 2026
**Last updated:** June 9, 2026

This Privacy Policy explains what data **Rooster** ("the Bot," "we," "us") collects when you use it in a Discord server, how we use that data, who we share it with, and the rights you have over it. Rooster is operated by Jey M. Bullard.

## 1. Who we are

Rooster is a Discord bot that generates comedic roasts. The Bot runs on infrastructure controlled by the operator and uses Anthropic's API to generate roast text.

## 2. What we collect

We collect only the minimum needed to make the Bot work. Specifically:

| Category | What | Why |
|---|---|---|
| **Server config** | Discord guild (server) ID, your chosen spice level, interjection rate, dossier on/off, allowed channels, premium subscription status | To remember each server's preferences and entitlements |
| **User dossier** *(if enabled)* | Discord user ID, plus a short text "facts" summary and recent "quotes" extracted from messages in channels where Rooster is active | To personalize roasts about a user (e.g. inside jokes, recurring themes) |
| **Roast log** | Guild ID, channel ID, target user ID, and the roast text Rooster produced, with a timestamp | For abuse review, debugging, and quota enforcement |
| **Usage counters** | Per-server roast counts within the current billing period | To enforce the tier quota |
| **Subscription records** | Discord-provided SKU ID, tier, expiration timestamp | To unlock premium features for paying servers |

We do **not** collect:

- Your Discord email address, password, IP address, or payment details.
- Messages in channels Rooster has no access to.
- Voice, video, or attachments.
- Direct messages, unless you DM the Bot directly.

## 3. How dossiers work

When the dossier feature is enabled for a server (it can be turned off by a server admin), Rooster passively reads messages in channels it has access to and builds a small per-user text summary. The dossier is **specific to that server** — your dossier in Server A is not shared with Server B. The dossier is short (a few hundred characters of distilled "facts" and "quotes") and is used only as context when generating a roast about that user in that server.

## 4. Sub-processors

We share data with the following third parties strictly as needed to operate the Bot:

- **Anthropic, PBC** — When Rooster generates a roast, it sends the relevant prompt (which may include the target's username, the requesting user's input, and the target's dossier for that server) to Anthropic's Claude API. Anthropic processes this data to return the generated roast. See [Anthropic's Privacy Policy](https://www.anthropic.com/legal/privacy).
- **Discord, Inc.** — Rooster runs on Discord's platform. Discord delivers the messages and events Rooster reacts to and handles all premium subscription billing. See [Discord's Privacy Policy](https://discord.com/privacy).
- **GitHub, Inc.** — Hosts this Privacy Policy and our Terms of Service (no user data is sent to GitHub).

We do not sell your data, and we do not share it with advertisers.

## 5. Retention

- **Server config:** kept while the Bot is in your server; deleted when the Bot is removed.
- **Dossiers:** kept until wiped via the commands below, until the dossier feature is disabled for the server, or until the Bot is removed from the server.
- **Roast log:** retained up to 90 days for abuse review, then deleted.
- **Usage counters:** reset at the end of each billing period; historical counts purged after 90 days.
- **Subscription records:** retained while the subscription is active and for up to 1 year after expiration for accounting purposes.

We may keep anonymized, aggregated statistics (e.g. "total roasts generated this month across all servers") indefinitely; these contain no user or server identifiers.

## 6. Your rights and controls

You have controls built directly into the Bot:

- **`/rooster dossier_optout`** — wipes your own dossier in the server where you run it. Future messages will rebuild it unless you re-run the command or a server admin disables the dossier feature.
- **`/rooster dossier_wipe @user`** — server moderators can wipe any user's dossier in their server. Regular users can use this command to wipe their own dossier.
- **Server admins** can disable the dossier feature entirely, restrict Rooster to specific channels, or lower the spice level at any time.
- **Removing Rooster from your server** deletes that server's config, dossiers, and usage counters within 30 days.

For any other request — access, correction, deletion of data we hold about you that you can't address with the commands above — email **jeymian.m.bullard@gmail.com** from the address associated with your Discord account or include your Discord user ID. We will respond within a reasonable time, typically within 30 days.

If you are in the EU/UK, you have rights under the GDPR / UK GDPR (access, rectification, erasure, restriction, portability, objection). If you are in California, you have rights under the CCPA/CPRA. To exercise any of those rights, use the contact above.

## 7. Children

Rooster is not directed at children under 13 (or the minimum age to use Discord in your jurisdiction). We do not knowingly collect data from children under that age. If you believe a child has used Rooster, contact us and we will delete the data. Server admins are responsible for ensuring Rooster is not used in servers populated by users below the minimum age.

## 8. Security

We use commercially reasonable measures to protect the data Rooster stores, including access controls on the underlying database and TLS for API calls. No system is perfectly secure; we cannot guarantee absolute security.

## 9. International users

Rooster is operated from the United States. By using Rooster, you understand that your data may be processed in the United States and other jurisdictions where our sub-processors operate.

## 10. Changes to this Policy

We may update this Privacy Policy. The "Last updated" date at the top reflects the most recent change. Material changes will be announced via the Bot's support channel or status before they take effect.

## 11. Contact

Privacy questions or requests: **jeymian.m.bullard@gmail.com**
