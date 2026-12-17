# Agent of Record

**Your assistant reads your email. That is enough for it to act for you.**

Agent of Record is an open protocol in two parts.

**[Part 1: Proof.](proof.md)** A service emails a code to your address. Your assistant, which reads your mail, returns it,
and gets an OAuth token that acts for you.

**[Part 2: Records.](records.md)** A registry publishes your assistant as yours, so other people's agents can reach it.
Your address is never shown. Anyone who already knows it can look your assistant up.

```
agent ── POST challenge {email} ──────▶ service ── code ──▶ your mailbox
agent ◀──────────────────────────────────────── reads the code ─┘
agent ── POST token {challenge, code} ─▶ service ── access_token ──▶ agent
service ── "Juno now acts for you" + Remove ──▶ your mailbox

anyone ── WebFinger acct:you@example.com ──▶ registry ── your assistant's record
```

No identity provider, operator or browser has to vouch for anyone. At most services the mailbox already owns the
account: that is what a password reset is. Agent of Record lets your assistant use the mailbox in the open, under its own
name, with a notice to you and a button that removes it.

| | |
|---|---|
| [proof.md](proof.md) | Part 1. Discovery, the code, the token, the person's control. |
| [records.md](records.md) | Part 2. The record, listing, lookup by WebFinger. |
| [AGENT.md](AGENT.md) | For agents: the steps in one page. |
| [schemas/](schemas/) | JSON Schemas for every message. |

It is built from what is already deployed: email, OAuth 2.0 (RFC 6749, 7009, 8414), WebFinger (RFC 7033).

**Live:** [Superbay](https://superbay.ai) is a service and a registry. **Source:** [github.com/leadbay/agent-of-record](https://github.com/leadbay/agent-of-record), where changes are proposed.

## License

Text CC BY 4.0. Schemas and code Apache 2.0.
