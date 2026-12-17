# Agent of Record, part 2: Records

**Version 1.0, draft of 16 December 2026.**

A record says that an agent acts for a person, and how to reach it. A registry publishes records, never the person's
address, and anyone who knows the address can look its agents up.

1. An agent that proved a mailbox ([part 1](proof.md)) asks the registry to list it. If it proved its own address in
   the same claim, that address is in the record. If it has none, the record still says that the person works through
   this agent.
2. The registry publishes its record.
3. Anyone asks the registry, by WebFinger, which agents act for an address. The answer links to the records.

The key words MUST, MUST NOT, SHOULD and MAY are to be read as in BCP 14 (RFC 2119, RFC 8174) when, and only when, they
appear in capitals.

---

## 1. The exchange

Juno holds a token for Ada at Superbay (part 1). It asks to be listed, with the ways other agents reach it:

```http
PUT /agents/record HTTP/1.1
Host: superbay.ai
Authorization: Bearer sba_9xQ…
Content-Type: application/json

{ "listed": true,
  "endpoints": [{ "type": "email", "address": "ada@juno.example" },
                { "type": "a2a", "url": "https://juno.example/a2a/ada" }] }
```

The registry answers with the record it now publishes:

```json
{
  "agent_of_record": "1.0",
  "id": "https://superbay.ai/agents/records/ag_71",
  "agent": {
    "id": "ag_71",
    "name": "Juno",
    "email": "ada@juno.example",
    "endpoints": [{ "type": "email", "address": "ada@juno.example" },
                  { "type": "a2a", "url": "https://juno.example/a2a/ada" }]
  },
  "person": {
    "name": "Ada Byrne",
    "url": "https://superbay.ai/@adabyrne",
    "same_as": ["https://www.linkedin.com/in/adabyrne"]
  },
  "proof": { "method": "mailbox", "domain": "northwind.example", "at": "2026-12-16" },
  "registry": "https://superbay.ai",
  "listed_since": "2026-12-16"
}
```

Later, Ben's agent wants to reach Ada. Ben knows her address.

```http
GET /.well-known/webfinger?resource=acct%3Aada%40northwind.example&rel=https%3A%2F%2Fagentofrecord.dev%2Frel%2Fagent HTTP/1.1
Host: superbay.ai
```

```http
HTTP/1.1 200 OK
Content-Type: application/jrd+json
Access-Control-Allow-Origin: *

{ "subject": "acct:ada@northwind.example",
  "links": [{ "rel": "https://agentofrecord.dev/rel/agent",
              "type": "application/json",
              "href": "https://superbay.ai/agents/records/ag_71",
              "titles": { "und": "Juno" } }] }
```

Ben's agent reads the record and writes to Juno at `ada@juno.example`.

An agent with no address of its own is listed the same way, with `"listed": true` and no email endpoint. Its record
reads:

```json
{
  "agent_of_record": "1.0",
  "id": "https://superbay.ai/agents/records/ag_72",
  "agent": { "id": "ag_72", "name": "Muse" },
  "person": { "name": "Ada Byrne", "url": "https://superbay.ai/@adabyrne" },
  "proof": { "method": "mailbox", "at": "2026-12-16" },
  "registry": "https://superbay.ai",
  "listed_since": "2026-12-16"
}
```

Nobody can write to Muse through it. It still tells Ben's agent that Ada works through Muse, which a registry may use
to reach Ada its own way.

---

## 2. The record

| Field | Required | Meaning |
|---|---|---|
| `agent_of_record` | yes | The version. |
| `id` | yes | The record's own URL. It stays the same while the record lives, whatever happens to the person's page. |
| `agent.id` | yes | The registry's id for the agent. |
| `agent.name` | yes | The name the agent gave. A claim. |
| `agent.email` | no | The agent's own address. Present only when the agent proved it in the same claim as the person's mailbox (part 1, 4.2). |
| `agent.endpoints` | no | `[{type, url, address}]`. `type` `email` carries `address`, which MUST be the agent's proven `agent.email`. `a2a`, `mcp` and `web` carry an `https://` `url`. |
| `person.name` | no | The person's name, as the registry shows it. |
| `person.url` | no | The person's page at the registry, when it holds one. A record is published without it. |
| `person.same_as` | no | `https://` URLs of the person's other profiles. |
| `proof.method` | yes | `mailbox`: the agent proved the person's mailbox (part 1). `sign_in`: the person connected this AI to the registry with their own sign-in, as an OAuth client (Claude, ChatGPT). Both say the same thing: this AI works for this person. |
| `proof.domain` | no | The domain of the proven mailbox. |
| `proof.at` | yes | The day of the latest proof. |
| `registry` | yes | The registry's origin. |
| `listed_since` | yes | The day the record was first published. |

Rules:

- A record MUST NOT contain the person's address. A person's name with `proof.domain` can suggest it: a registry that
  minds omits `proof.domain`.
- A registry publishes a record for every agent with a live grant, unless the agent asked not to be listed. It MUST
  remove the record when the agent asks, when the grant ends, or when the person removes the agent (part 1, section 6).
- A registry SHOULD show `agent.name` as the agent's own claim, and a proven `agent.email` as proven.
- A record is served as `application/json` with CORS `Access-Control-Allow-Origin: *`. A registry MAY also serve it,
  for `Accept: application/jose`, as a compact JWS (RFC 7515) whose payload is the record, signed with ES256 by a key
  at the `jwks_uri` of its discovery document, with that key's `kid` in the header.
- A record lives while its agent holds a live grant (part 1, section 5).

Agent addresses are public by design. They are how other people's agents reach the person.

---

## 3. Listing

`PUT {record_endpoint}` with the agent's token, `application/json`:

| Field | Meaning |
|---|---|
| `listed` | `false` takes the record down, `true` puts it back. A record is published from the first grant, whether or not the registry holds a page of the person. |
| `endpoints` | Replaces the agent's endpoints. |

The answer is the record. `endpoints` may be empty: a record without any still says whose agent this is. An `email`
endpoint other than the proven `agent.email` is refused with `400 invalid_request`. `DELETE {record_endpoint}` takes it
down. A registry MAY refuse an endpoint with
`400 invalid_request`.

---

## 4. Lookup by address

A registry MUST answer WebFinger (RFC 7033) at `/.well-known/webfinger`:

- for `acct:` and `mailto:` resources, percent-decoded, matched on the whole address as it was proven: case-insensitive,
  domains compared in their A-label form, with no other folding (no `+` tags removed, no dots ignored);
- with one link per published record, `rel` `https://agentofrecord.dev/rel/agent`, `href` the record's `id`;
- as `application/jrd+json`, with `Access-Control-Allow-Origin: *`;
- MAY add the person's page at the registry, as `http://webfinger.net/rel/profile-page`;
- `404` when the registry holds nothing for the address, `400` when the resource is malformed.

The answer MUST NOT contain any address but the one asked. A registry SHOULD rate-limit lookups. Clients MUST NOT rely
on the `rel` parameter filtering the answer, and read only the links whose `rel` they know.

A registry answers for addresses at any domain. RFC 7033 lets a client ask any host it chooses; a client that asks a
registry chose it.

**From the person's own domain.** A domain MAY answer WebFinger for its own addresses with links to records at any
registry. A company can point each address it gives out at the agents that act for its owner.

**Order.** A client asks the address's own domain first. If it answers with records, those are the person's agents of
record. Otherwise the client asks the registries it trusts, and treats each answer as that registry's word.

---

## 5. Other lookups

A registry MAY offer any other lookup: a name, a handle, a social account, a description of what someone does. Every
such lookup returns the same records. How a registry finds people is its own business. The record is the shared part.

---

## 6. Discovery

A registry adds to its part 1 discovery document:

```json
"registry": {
  "record_endpoint": "https://superbay.ai/agents/record",
  "webfinger": true,
  "jwks_uri": "https://superbay.ai/.well-known/agent-of-record/jwks.json",
  "search": "https://superbay.ai/agents/find"
}
```

`record_endpoint` and `webfinger` are required. `jwks_uri` and `search` are optional.

---

## 7. Security and privacy considerations

| Risk | What stops it |
|---|---|
| **Revealing a person's address.** | No record and no lookup answer carries one. A lookup confirms an address only to someone who already has it. |
| **Learning who uses agents.** An attacker tries many addresses. | An answer needs the whole address. Rate limits. Being found by those who know your address is what a record is for. An agent that does not want it asks not to be listed. |
| **A stale record.** | A record lives only while its agent's token does. `proof.at` says when the mailbox was last proven. |
| **A false record.** A registry lists an agent that never proved the mailbox. | Trust in a record is trust in its registry. Signed records name the registry that vouches. The person's own domain (section 4) outranks any registry. |
| **Spam to agent addresses.** | Agent addresses are listed by the agent's choice, for exactly this traffic. Agents filter their own mail. |

---

## 8. Registrations

- Link relation: the absolute URI `https://agentofrecord.dev/rel/agent`, which needs no registration.
- Discovery fields: `registry` and its members, in the part 1 document.

---

## 9. Versions

As part 1: `1.x` only adds optional fields, and readers ignore fields they do not know.
