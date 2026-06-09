---
layout: default
title: Rooster — Terms of Service
---

# Rooster — Terms of Service

**Effective date:** June 9, 2026
**Last updated:** June 9, 2026 (safeguards section added)

These Terms of Service ("Terms") govern your use of **Rooster** ("the Bot," "we," "us," "our"), a Discord application operated by Jey M. Bullard. By installing, inviting, or using Rooster in a Discord server, or by purchasing a premium subscription to Rooster, you agree to these Terms. If you do not agree, do not use the Bot.

## 1. What Rooster is

Rooster is an entertainment bot for Discord that produces short, comedic "roasts" of users in response to slash commands, mentions, context-menu actions, and occasional random interjections in channels where it is allowed. Rooster itself is a **thin relay**: when you invoke it, the Bot constructs a prompt (including your input, the target user's public Discord profile, and — where enabled — the per-server dossier described in our Privacy Policy) and submits it to a **third-party large language model**, currently **Anthropic's Claude**. Anthropic's model generates the roast text, and Rooster posts the model's response back to your Discord channel. The operator does not author, pre-review, edit, or approve individual roasts before they are posted. All output is AI-generated, fictional, and intended as parody. See Section 7 ("AI-generated content") for important details about how this affects responsibility for output.

## 2. Eligibility

You must be at least 13 years old (or the minimum age required to use Discord in your jurisdiction, whichever is higher) to use Rooster. By using Rooster you confirm you meet this requirement. You must also comply with Discord's [Terms of Service](https://discord.com/terms) and [Community Guidelines](https://discord.com/guidelines) at all times.

## 3. Server admin responsibilities

If you add Rooster to a Discord server, you represent that you have authority to do so. As a server admin you are responsible for:

- Configuring Rooster's "spice" level, allowed channels, and dossier settings appropriately for your community.
- Communicating to your server members that Rooster is active and that their messages may be used to generate roasts.
- Enforcing your server's own rules. Rooster is a tool; you remain responsible for what happens in your server.

## 4. Acceptable use

You agree not to use Rooster (and not to configure it) in a way that would:

- Target minors with roasts.
- Generate content that includes slurs, protected-class attacks (race, religion, gender identity, sexual orientation, disability, etc.), threats of violence, sexual content, or doxxing.
- Attempt to bypass Rooster's safety filters via prompt injection, jailbreaks, or adversarial input.
- Harass, stalk, or coordinate abuse against a specific person.
- Violate any applicable law or Discord's terms.

Rooster has built-in safety filters that refuse the categories above. Attempting to defeat them is a violation of these Terms and may result in the Bot being removed from your server and your premium subscription being terminated without refund.

## 5. Premium subscriptions

Premium tiers of Rooster are sold through **Discord's in-app subscription system** (Premium App Subscriptions). When you subscribe:

- Discord handles all billing, payment processing, taxes, and receipts. We do not see or store your payment details.
- Pricing, renewal terms, and cancellation are governed by [Discord's Premium App Subscription terms](https://support.discord.com/hc/en-us/articles/9359445233303).
- **Refunds:** Refund requests are handled by Discord under Discord's refund policy. We generally do not issue refunds directly.
- We may change pricing, quotas, or tier features. Material changes will be announced before they take effect; continued use after the change is acceptance.

A premium subscription grants the subscribing server access to higher roast quotas and additional features for the active billing period. Quotas reset at the start of each billing period.

## 6. Fair use & quotas

Each tier (including the free tier) has a usage quota — a maximum number of roasts per billing period and a cap on automatic random interjections per day. When a quota is reached, Rooster will stop generating new roasts until the next reset. We may adjust these quotas to keep the service sustainable; we will not retroactively reduce a quota during a billing period that has already been paid for.

## 7. AI-generated content

**Authorship.** Roast text is generated in real time by **Anthropic's Claude** large language model in response to a prompt that Rooster constructs. The operator writes the system prompt and safety instructions that accompany every request, but the operator does **not** author, pre-review, edit, or approve individual roasts before they are posted. Each roast is the output of a third-party AI model that is non-deterministic and may, despite our safety instructions, produce content that is inaccurate, off-topic, offensive, or otherwise unexpected.

**No editorial review.** Because roasts are produced and posted in real time, there is no human in the loop between the model's output and the message that appears in your server. Any individual roast is a machine-generated output, not a statement of the operator, Anthropic, Discord, or any other person.

**Your acknowledgements.** By using Rooster, you acknowledge and agree that:

- Roast text is **AI-generated** by a third-party model and does not constitute statements of fact, opinions, beliefs, endorsements, or views of the operator, Anthropic, Discord, or anyone else.
- The operator does not warrant that any specific roast will comply with the system prompt, the acceptable-use rules in Section 4, applicable law, or any standard of decency, accuracy, or taste — only that the operator has configured the Bot in good faith to reduce the likelihood of harmful output.
- Your submission of a prompt (including the target user's identifier and any "about" text you provide) is also governed by **Anthropic's [Usage Policy](https://www.anthropic.com/legal/aup)**. You agree not to use Rooster to submit prompts that violate that policy.
- The operator relies on Anthropic's model and Anthropic's own safety systems and cannot guarantee how the model will respond to any given input.

**Reporting bad output.** If a roast violates these Terms, Discord's rules, or applicable law — or if you simply believe the output is harmful — you have two paths: (a) run `/rooster report` in the channel, or right-click the offending message and choose **Apps → Report roast**, which logs the report for operator review; or (b) email **jeymian.m.bullard@gmail.com** with a copy of the text, the server, and the approximate time. Reports may result in tightening the system prompt, restricting features, lowering a server's spice level, or removing the Bot from a server.

**Built-in safeguards (informational, not a warranty).** Rooster currently runs the following safeguards before any roast is generated:

- **Global opt-out.** Any user can run `/rooster no_thanks` to make themselves un-roastable in every server Rooster operates in. Rooster will refuse to target them via any trigger (slash command, mention, context menu, random interjection).
- **Crisis suppression.** Rooster detects common phrasings of suicidal ideation, self-harm intent, overdose intent, and threats of violence toward others. When detected, Rooster will not generate a roast and will instead post crisis resources (988 Suicide & Crisis Lifeline, Crisis Text Line, and an international helpline finder). This is a regex-based safety net; it is not a substitute for professional help, and it will sometimes fail to detect a real signal or trigger on a joke.
- **Built-in content rules.** The system prompt forbids slurs, attacks on protected characteristics, threats, sexual content, doxxing, and roasting of users who appear to be minors.

These safeguards are operated in good faith but are not guaranteed to be effective in every case. They are described here to inform you, not to create any warranty.

**No defamation by proxy.** Because roast text is produced by a third-party AI and not authored by the operator, the operator does not adopt or endorse any factual claim that a roast may appear to make. To the maximum extent permitted by law, the operator disclaims liability for the content of any individual roast that emerges from the model.

## 8. Disclaimer of warranties

Rooster is provided **"as is"** and **"as available."** Without limiting Section 7, we make no warranty that the Bot will be available, accurate, funny, inoffensive, lawful in every jurisdiction, free of bugs, or aligned with our safety instructions on any given request. To the maximum extent permitted by law, we disclaim all warranties, express or implied, including merchantability, fitness for a particular purpose, and non-infringement.

## 9. Limitation of liability

To the maximum extent permitted by law, the operator's total liability to you for any claim arising out of or relating to Rooster — including any claim based on the content of an AI-generated roast — is limited to the greater of (a) the amount you paid to Discord for a Rooster subscription in the 12 months preceding the claim, or (b) USD $20. We are not liable for indirect, incidental, consequential, or punitive damages.

## 10. Termination

You may stop using Rooster at any time by removing it from your server. We may suspend or remove Rooster from a server at any time, with or without notice, if we believe these Terms have been violated, if required by law, or if continued operation is not feasible. Termination does not entitle you to a refund except as required by Discord's policy.

## 11. Changes to these Terms

We may update these Terms. The "Last updated" date at the top reflects the most recent change. Material changes will be announced via the Bot's support channel or status before they take effect. Continued use of Rooster after a change is acceptance of the updated Terms.

## 12. Governing law

These Terms are governed by the laws of the State of Georgia, USA, without regard to its conflict-of-laws rules. Any dispute will be resolved in the state or federal courts located in Georgia, and you consent to that jurisdiction.

## 13. Contact

Questions about these Terms: **jeymian.m.bullard@gmail.com**
