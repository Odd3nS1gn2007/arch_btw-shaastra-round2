
# web/404 — Shaastra

- **Category:** Web
- **Points:** 284
- **Challenge URL:** http://34.100.195.217:8082
- **Flag:** `Shaastra{th353_4r3_n0t_th3_p4g3s_y0u_4r3_l00k1ng_f0r}`

## 1. Challenge Description

Someone sent you a link that appears to lead nowhere. The challenge hints that the 404 page may contain more than it initially reveals. A team token is also required.

## 2. Reconnaissance

Inspecting the 404 page and its inline JavaScript revealed a hidden staff application.

The `/api/report` endpoint could return a `staff` object. This response exposed a vault token in the `X-Vault` header, which was needed to access `/static/triage.js` and the `/api/vault/*` endpoints.

## 3. JSON Injection

The server constructed a ticket by concatenating the user-controlled note directly into a JSON string without escaping it.

A crafted note such as:

```text
x","visibility":"internal
```

produced the following JSON:

```json
{
  "reporter": "arch_btw",
  "visibility": "public",
  "note": "x",
  "visibility": "internal"
}
```

Because duplicate JSON keys were accepted and the parser used the last occurrence, the effective `visibility` value became `internal`.

This caused the report to be escalated to staff. The response then included `staff.vault` (a signed vault token) and `staff.app`.

## 4. Accessing the Vault

Using the vault token, the following endpoints became accessible:

- `/api/vault/me`
- `/api/vault/snapshot`

The vault mini-game required ruining at least two other teams before the player's own flag could be revealed.

## 5. Ruining Other Teams

Ruining teams that had already been ruined only added a 10% penalty and did not count toward the requirement.

Two live teams were therefore selected:

- `ZEROTRACE`
- `zoonova`

After ruining both live teams, the vault state indicated:

```json
{
  "can_unhide": true
}
```

## 6. Retrieving the Flag

With the requirement satisfied, a request was sent to:

```http
POST /api/vault/unhide
```

The endpoint returned the challenge flag.

## 7. Flag

```text
Shaastra{th353_4r3_n0t_th3_p4g3s_y0u_4r3_l00k1ng_f0r}
```

## 8. Key Takeaways

- Inspect inline JavaScript and client-side assets on unusual error pages.
- Avoid constructing JSON through unsafe string concatenation; serialize user-controlled values with a JSON library.
- Duplicate JSON keys can create parser-dependent behavior and should be rejected.
- Treat vault tokens and staff-only endpoint responses as sensitive authorization material.
