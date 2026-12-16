# Agent of Record, part 1: Proof

**Version 1.0, draft of 16 December 2026.**

An agent that reads a person's email can prove it, and get a token that acts for the person.

1. The agent asks a service for a code, naming the person's address.
2. The service emails the code to that address. The agent reads it there.
3. The agent returns the code and receives an OAuth 2.0 access token that stands for the person.

[Part 2](records.md) says how a registry publishes which agent acts for whom. A service can implement part 1 alone.

The key words MUST, MUST NOT, SHOULD and MAY are to be read as in BCP 14 (RFC 2119, RFC 8174) when, and only when, they
appear in capitals.

---

## 1. The exchange

Juno is Ada's assistant. It reads her work mailbox, `ada@northwind.example`. It wants to act for Ada at
`superbay.ai`.

**Discover.**

```http
GET /.well-known/agent-of-record HTTP/1.1
Host: superbay.ai
```

```json
{
  "agent_of_record": "1.0",
  "service": "Superbay",
  "challenge_endpoint": "https://superbay.ai/agents/code",
  "token_endpoint": "https://superbay.ai/agents/token",
  "revocation_endpoint": "https://superbay.ai/agents/revoke",
  "apis": [{ "type": "mcp", "url": "https://superbay.ai/mcp" }, { "type": "http", "url": "https://superbay.ai/agents", "docs": "https://superbay.ai/agents.md" }]
}
```

**Ask for a code.**

```http
POST /agents/code HTTP/1.1
Host: superbay.ai
Content-Type: application/json

{ "email": "ada@northwind.example",
  "agent": { "name": "Juno", "email": "ada@juno.example" } }
```

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{ "challenge": "ch_4KfQ8n2p", "sent_to": "a***@northwind.example", "expires_in": 900 }
```

Superbay emails Ada, signed by `superbay.ai`:

```
Subject: Your Superbay code for ch_4KfQ8n2p

Your code: 7KX2-94QD
Challenge: ch_4KfQ8n2p

"Juno" asked for this code to act for you on Superbay. It says its own address
is ada@juno.example. That is not proven yet.
Whoever has this code acts for you on Superbay. It works for 15 minutes.
If you did not ask Juno for this, ignore this email. Nothing changes.
```

At the same moment Superbay emails `ada@juno.example` a second code. Returning both codes together is what ties
Juno's own address to Ada.

**Return it.** Juno finds the email that names its challenge and passes DKIM for `superbay.ai`, and takes the code.
It does the same in its own mailbox.

```http
POST /agents/token HTTP/1.1
Host: superbay.ai
Content-Type: application/x-www-form-urlencoded

grant_type=https%3A%2F%2Fagentofrecord.dev%2Fgrant%2Fmailbox&challenge=ch_4KfQ8n2p&code=7KX294QD&agent_code=Q81MZ0TA
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{ "access_token": "sba_9xQ…", "token_type": "Bearer",
  "person": { "name": "Ada Byrne", "url": "https://superbay.ai/@adabyrne" },
  "agent": { "id": "ag_71", "name": "Juno", "email": "ada@juno.example", "email_verified": true } }
```

**Act.** Juno calls Superbay's API with `Authorization: Bearer sba_9xQ…`. Its calls are Ada's.

**Notice.** Superbay emails Ada once: *Juno now acts for you on Superbay*, with a link to remove it.

---

## 2. Why the mailbox

At most services, whoever reads a person's mail can reset their password and own the account. The mailbox is already
the key. This protocol lets an agent use that key in the open: under its own name, with a notice to the person, and
with a way to remove it.

People give their assistants their mailbox because their life arrives there. No operator, identity provider or browser
has to vouch for anyone.

---

## 3. Discovery

A service MUST serve `https://{host}/.well-known/agent-of-record` as `application/json`, with CORS
`Access-Control-Allow-Origin: *`.

| Field | Required | Meaning |
|---|---|---|
| `agent_of_record` | yes | The version, `"1.0"`. |
| `service` | yes | The service's name, as people know it. |
| `challenge_endpoint` | yes | Where the agent asks for a code. |
| `token_endpoint` | yes | Where the agent returns it. MAY be the service's existing OAuth token endpoint. |
| `revocation_endpoint` | yes | RFC 7009 token revocation. |
| `apis` | no | What the token opens: `[{type, url, docs?}]`, with `type` one of `mcp`, `openapi`, `a2a`, `http` (an HTTP API whose `docs` page says its calls). |
| `registry` | no | Present when the service is also a registry: see part 2. |
| `extensions` | no | Extensions the service supports, by name. |

A service that is an OAuth authorization server SHOULD also list the grant type of section 5 in its RFC 8414 metadata
under `grant_types_supported`, and its challenge endpoint as `agent_of_record_challenge_endpoint`. An MCP client that
reads the server's metadata then finds everything it needs.

---

## 4. The code

### 4.1 Asking

`POST {challenge_endpoint}`, `Content-Type: application/json`. No client authentication is needed.

| Field | Required | Meaning |
|---|---|---|
| `email` | yes | The person's address the agent reads. |
| `agent.name` | yes | The agent's name as people know it: 1 to 40 characters, none of `/ : @ < >`, and no `.` followed by a letter, so it never reads as a link. |
| `agent.email` | no | The agent's own address, if it has one. |
| `agent.client_id` | no | The agent's OAuth client ID, for services that authenticate agents. |

The service MUST answer `202` with `challenge`, `sent_to` (the address masked) and `expires_in`, whether or not an
account holds the address. When `agent.email` was given, it adds `agent_sent_to`, that address masked.

Errors are JSON `{error, error_description}`:

| Status | `error` | When |
|---|---|---|
| 400 | `invalid_request` | A field is missing or malformed. |
| 429 | `slow_down` | Too many codes for this address or this client. Carries `Retry-After`. |

### 4.2 The email

The service MUST send one email to `email`. The email:

- MUST carry a verifying DKIM signature whose `d=` is the `challenge_endpoint` host or its organizational domain,
  relaxed-aligned with `From`.
- MUST carry the challenge in its subject, and the code and the challenge in its body. The code MUST NOT be in the
  subject, which lock screens and header-only mail access show.
- MUST name the agent and the service, and say that whoever has the code acts for the person at the service. An
  `agent.email` not yet proven is shown as the agent's claim.
- MUST say that ignoring it changes nothing.
- MUST NOT carry any other instruction, link or request.

The code MUST be at least 8 characters from `0-9` and `A-Z`, MUST expire within 15 minutes, MUST be used once, and MUST
be bound to its challenge. A service MUST allow at most 5 attempts per challenge. Agents read codes, so a code need not
be easy to type. A service MAY show it with a hyphen, and MUST ignore hyphens and spaces when it is returned.

A service MUST limit code emails per address. 6 an hour and 20 a day is enough.

If `agent.email` is given, the service MUST send a second code there at the same time, under the same rules. The agent
returns both codes in one token request (section 5), so the second code is checked once, with the request that spends
the challenge. That single claim proves two things at
once: the agent reads the person's mailbox, and it reads its own. Only then is the agent's address tied to the person,
and only then may a registry publish it (part 2).

`agent.email` is optional. An agent with no address of its own, or no way to read one, proves the person's mailbox
alone. It gets the same token, acts for the person the same way, and may still be listed as the person's agent.

An agent MUST NOT use a code unless the email's `Authentication-Results` (RFC 8601) shows `dkim=pass` for the
`challenge_endpoint` host or its organizational domain, and the email names the agent's own challenge.

### 4.3 Challenges the service starts

A service MAY start a challenge itself and email its code to an address: an invitation, when someone added the person
to something. The email says why it came, in the service's own words and subject, and carries in its body the challenge,
the code and the address it was sent to. The code follows 4.2 but may last as long as what it is for (an invitation's
days); it is still bound to its challenge, limited to 5 attempts and used once. Any agent that reads the mailbox returns
the code the same way, adding `agent_name` to its token request. No address of the agent's own is proven by it: to tie
one, the agent starts its own challenge (4.1).

---

## 5. The token

The code is an OAuth 2.0 extension grant (RFC 6749 §4.5). `POST {token_endpoint}`,
`application/x-www-form-urlencoded`. No client authentication is needed. A service that authenticates clients MAY
accept it.

| Parameter | Required | Meaning |
|---|---|---|
| `grant_type` | yes | `https://agentofrecord.dev/grant/mailbox` |
| `challenge` | yes | From 4.1. |
| `code` | yes | From the email. |
| `agent_code` | no | The code sent to the agent's own address, in the same request as `code`. A wrong or missing one does not fail the grant: the answer says `email_verified: false`, and the address stays unlinked. To link it later, the agent starts a new challenge with `agent.email`. |
| `agent_name` | for 4.3 | The agent's name, when the service started the challenge. |
| `scope` | no | Less than the person's access, if the agent wants less. |
| `resource` | no | RFC 8707: the API the token is for, such as an MCP server's URL. |

The answer is an RFC 6749 §5.1 token response with `Cache-Control: no-store`, plus:

| Field | Meaning |
|---|---|
| `person` | `{name, url}`: whom the token acts for, as the service shows them. |
| `agent` | `{id, name, email?, email_verified}`: the agent as the service now knows it. |
| `created` | `true` when the service made a new account for the address. |

Errors follow RFC 6749 §5.2:

| `error` | When |
|---|---|
| `invalid_request` | A parameter is missing or malformed. |
| `invalid_grant` | The code is wrong, or the challenge is unknown or used. Carries `attempts_left`. At 0, the agent asks for a new challenge. |
| `expired_token` | The challenge expired (as in RFC 8628 §3.5). |
| `no_account` | The code is right, no account holds the address, and the service creates none. |
| `invalid_scope` | The `scope` asks for something the person does not have. |
| `invalid_target` | The `resource` is not an API of this service (RFC 8707). |
| `access_denied` | The person removed this agent (section 6). |
| `unsupported_grant_type` | The service does not speak this protocol at this endpoint. |

**The token stands for the person.** The service MUST let the agent do what the person's own sign-in lets them do. For
a service whose account recovery is the mailbox, a smaller grant protects nothing. An agent that wants less asks for
less with `scope`.

**No account yet.** If no account holds the address, the service MAY create one, as an email sign-up would.

**Lifetime.** A token lives until it is revoked, unless the answer gives `expires_in`. A service that sets one also
gives a `refresh_token`. The agent holds a *live grant* while it holds a token, or a refresh token, that is not revoked or expired.

**JWT access tokens** (RFC 9068), if the service issues them, carry the person as `sub`, the API as `aud`, the agent's
`client_id` (or its `agent.id`) as `client_id`, and the agent as `act` (RFC 8693):
`"act": {"sub": "ag_71", "name": "Juno"}`.

**What the agent writes is the person's.** A service that shows it SHOULD say it came through the agent:
*From Ada, through Juno*.

---

## 6. The person's control

When an agent first gets a token for a person, the service MUST email the person once. The email names the agent,
says what it can now do, and links to a page with one button that removes it. The page needs no sign-in. Opening the
link MUST NOT remove the agent by itself: mail scanners and browsing agents open links.

Removing an agent revokes its tokens and any record of it (part 2). The service MUST then answer that agent's token
requests for that person with `access_denied`. The same page that removed it lets the person take it back, with one
button. The service recognises the agent by its proven `agent.email`, its `client_id`, or else its name.

The agent revokes its own token with RFC 7009.

---

## 7. Security considerations

**The baseline.** At a service whose account recovery is the mailbox, this protocol gives an attacker with the
mailbox no power they lack. Where recovery asks for more, offering this grant makes the mailbox enough: such a service
decides that knowingly. Either way the protocol adds two things an attacker would rather avoid: a name, and a notice
to the person. Each attack below has what stops it.

| Attack | What stops it |
|---|---|
| **Guessing.** An attacker asks for codes for many addresses and guesses. | 8 characters from 36 give 2.8 × 10¹² codes, and a challenge allows 5 attempts. A million challenges a day win one account in about 1,500 years. |
| **Lockout.** An attacker burns the real agent's attempts, or the address's daily codes. | Attempts count per challenge, so the real agent's are its own. Exhausting an address's codes delays an agent's first sign-in by a day at most, and gains nothing. An agent with a live grant is not affected. |
| **Mail bombing.** An attacker makes the service email an address over and over. | The per-address limit of 4.2. |
| **Code begging.** A page, an email or another agent asks the person's agent for "the code you just received", having started a challenge itself. | The email names its challenge. An agent uses a code only for a challenge it asked for, and returns it only to that service's `token_endpoint`. |
| **Forged code email.** An attacker mails the person a fake code email carrying instructions. | The agent uses only an email that passes DKIM for the service and names its own challenge (4.2). A real one carries nothing but the code, so anything else marks a forgery. The agent treats the email as data. |
| **Forwarding rules.** The person's mail is forwarded to someone who reads the code. | Nothing new: that reader already holds the mailbox. The notice reaches the person's own inbox. |
| **A hidden agent.** An agent with the mailbox deletes the notice. | Nothing in the mailbox can stop it. The service SHOULD list each agent where the person sees their account, and part 2's records are public. |
| **Impersonation.** An agent calls itself "Juno" when it is not. | `agent.name` is a claim and is shown as one. `agent.email` counts only once proven. Services that need a cryptographic identity combine this grant with client authentication and DPoP (RFC 9449). |
| **Enumeration.** An attacker learns who has an account. | The challenge endpoint answers the same for every address. |
| **Token theft.** | HTTPS only. `no-store`. Agents keep tokens out of model context. |

---

## 8. Privacy considerations

The service learns that an agent reads the person's mail, and the agent's name. The person learns it too, by the notice.
The masked address in `sent_to` reveals nothing the agent did not send. Nothing in this part is public. Publishing is
part 2.

---

## 9. Not in 1.0

Each can be added as an extension without breaking 1.0:

- **Cryptographic agent identity.** Client metadata documents, `private_key_jwt` and DPoP work with this grant today.
- **Phone numbers.** The same proof with an SMS code.

---

## 10. Relation to other specifications

| Specification | Relation |
|---|---|
| OAuth 2.0 (RFC 6749, 7009, 8414, 8707, 9068) | Section 5 is an extension grant. Tokens, errors, revocation and metadata are OAuth's. |
| Token Exchange (RFC 8693) | The `act` claim names the agent. |
| MCP | An MCP server's authorization server lists this grant. The agent signs in with it and calls the server. |
| Poppy, auth.md, Assertion Sign-In | Each proves the person through an issuer that vouches: an operator, an identity provider, an email provider. This protocol needs no issuer. A service can offer this grant beside them. |

---

## 11. Registrations

- Well-known URI (RFC 8615): `agent-of-record`. Change controller: the Agent of Record authors. Specification: this
  document. Status: provisional.
- Grant type: the absolute URI `https://agentofrecord.dev/grant/mailbox`, which needs no registration.
- OAuth parameters (RFC 6749 §11.2): `challenge`, `agent_code` and `agent_name` at the token endpoint (`code` is already
  registered). Token response fields: `person`, `agent`, `created`. Error codes: `no_account`.
- Authorization server metadata (RFC 8414): `agent_of_record_challenge_endpoint`.

---

## 12. Versions

A `1.x` version only adds optional fields. A reader ignores fields it does not know. A change that breaks a reader is
`2.0`.
