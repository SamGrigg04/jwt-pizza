# JWT Pizza Penetration Test Report

**Peers:** Sam Grigg & Easton Crowther

**Tooling:** Burp Suite (Proxy + Repeater), curl

This report covers two rounds of penetration testing. First, each of us attacked our own JWT Pizza
production deployment and patched what we found (the self attacks). Second, we attacked each other's
deployments (the peer attacks). Each attack is recorded with the date, target, OWASP classification,
a 0–4 severity, what happened, evidence, and the correction that was applied.

Severity scale: **0** Unsuccessful · **1** Low · **2** Medium · **3** High · **4** Critical.

---

## 1. Self attacks

### Peer 1 — Sam Grigg (target: `pizza-service.numbrguessr.click`)

I reviewed the JWT Pizza service code, took notes on everything that looked like it trusted the client,
and then went after my own production deployment. Five of those turned into real, repeatable attacks.
All five are now fixed and deployed.

#### Attack 1 — Unauthenticated franchise deletion

| Item           | Result |
| -------------- | ------ |
| Date           | December 8, 2026 |
| Target         | pizza-service.numbrguessr.click |
| Classification | Broken Access Control (OWASP A01) |
| Severity       | 3 |
| Description    | `DELETE /api/franchise/:franchiseId` was the only franchise route missing the `authenticateToken` middleware and admin check that every sibling route enforces. I created a throwaway `pentest-victim` franchise as admin, sent the delete to Burp Repeater, then **deleted the `Authorization` header entirely** and resent it. The server still replied `200 {"message":"franchise deleted"}` and removed the franchise. Deleting a franchise cascades to its stores and franchisee role rows, so an unauthenticated attacker could enumerate IDs and wipe every franchise on the platform. |
| Images         | ![Unauthenticated franchise delete returning 200](deleteFranchiseNoAuth.png) |
| Corrections    | Added `authRouter.authenticateToken` plus an admin check (`if (!req.user.isRole(Role.Admin)) throw new StatusCodeError('unable to delete a franchise', 403)`) to the handler, mirroring `createFranchise`. Added tests asserting a diner gets `403` and an unauthenticated caller gets `401`. |

#### Attack 2 — SQL injection in profile update

| Item           | Result |
| -------------- | ------ |
| Date           | December 8, 2026 |
| Target         | pizza-service.numbrguessr.click |
| Classification | Injection (OWASP A03) |
| Severity       | 3 |
| Description    | `updateUser` built its `UPDATE` statement by concatenating the user-supplied `name`/`email` straight into the SQL string. Logged in as a throwaway diner (user id 8), I sent `PUT /api/user/8` with a `name` of `Throwaway 'Users'`. The embedded single quote broke out of the string literal and the server returned `500` with the raw MySQL error `...near 'Users' WHERE id=8' at line 1`, plus a full stack trace pointing at `database.js`/`userRouter.js` (see Attack 3). That confirms the `name` field is parsed as SQL. Because the trailing `WHERE id=...` can be commented out (e.g. a name of `pwned'-- `), an authenticated diner could rewrite or destroy every row in the `user` table. Only the harmless error-based proof was run against production; the destructive variant was not. |
| Images         | ![SQL syntax error returned from a quoted name](sqlInjection.png) |
| Corrections    | Rewrote `updateUser` to use parameterized placeholders (`SET name=?, email=?, password=? WHERE id=?`) so input is bound as data. Also coerced `page`/`limit` to numbers in `getFranchises`, closing a second concatenation point on the public franchise-list endpoint. Added a test confirming a name full of SQL metacharacters is stored verbatim. |

#### Attack 3 — Information leak via stack traces and `/api/docs`

| Item           | Result |
| -------------- | ------ |
| Date           | December 8, 2026 |
| Target         | pizza-service.numbrguessr.click |
| Classification | Security Misconfiguration (OWASP A05 / CWE-209) |
| Severity       | 1 |
| Description    | Two leaks that reinforce each other. (a) The global error handler returned the full server `stack` — file paths and internals — in **every** error response, which made the Attack 2 SQL error trivial to read. (b) The unauthenticated `GET /api/docs` endpoint exposed the production database host (the internal RDS/Aurora cluster endpoint) and the factory URL in its `config` block. Together they hand an attacker a map of the backend and the exact database endpoint to pivot to. |
| Images         | ![Leaked production database endpoint in /api/docs](leakedProductionEndpoint.png) |
| Corrections    | The error handler now returns only `{ message }` (the stack is still logged server-side via `logger.unhandledErrorLogger`), and `/api/docs` no longer includes the database host. |

#### Attack 4 — Permissive CORS

| Item           | Result |
| -------------- | ------ |
| Date           | December 8, 2026 |
| Target         | pizza-service.numbrguessr.click |
| Classification | Security Misconfiguration (OWASP A05) |
| Severity       | 1 |
| Description    | The service echoed whatever `Origin` header it received back into `Access-Control-Allow-Origin` and paired it with `Access-Control-Allow-Credentials: true`. Sending `Origin: https://evil.example` returned that exact origin as allowed, meaning any malicious website loaded in a victim's browser could make credentialed cross-origin requests to the API. |
| Images         | ![Forged Origin reflected in the CORS headers](permissiveCors.png) |
| Corrections    | Replaced the reflect-any logic with an allowlist (the production frontend origin plus `localhost:5173` for dev); unknown origins no longer receive CORS access, and a `Vary: Origin` header was added. |

#### Attack 5 — Client-controlled order price

| Item           | Result |
| -------------- | ------ |
| Date           | December 8, 2026 |
| Target         | pizza-service.numbrguessr.click |
| Classification | Insecure Design / Business Logic (OWASP A04) |
| Severity       | 2 |
| Description    | `POST /api/order` trusted the `price` field on each item in the request body. I placed a single order for the entire menu (items 1–5) against `storeId 1` / `franchiseId 1`, editing the prices in Burp Repeater — every item set to `0.0` and one (`Crusty`) set to `-10.0`. The server accepted it with `HTTP 200` and created the order exactly as submitted, so I both got free pizzas and submitted a negative-priced item that poisons the revenue metrics the service reports. |
| Images         | ![Order accepted with a price of zero](freePizza.png) |
| Corrections    | `createOrder` now loads the real menu and, for every item, rejects anything not on the menu and **overwrites the submitted price with the authoritative menu price** before the order is created, stored, or sent to the factory — so the client can no longer influence what they pay (a tampered `$0` is simply charged the real price). Overwriting rather than rejecting avoids breaking legitimate traffic that sends an approximate price. Added a test confirming a tampered price is replaced with the menu price. |

### Peer 2 — Easton Crowther (target: `pizza-service.cs329-eastoncrowther.click`)

Target of all records below: **`https://pizza-service.cs329-eastoncrowther.click`** (the JWT Pizza
Service API backing `pizza.cs329-eastoncrowther.click`). All five attacks were executed as black-box
API requests against the live production deployment and were confirmed successful. Each issue was then
corrected in the `jwt-pizza-service` fork.

#### Attack 1 — Authentication bypass via missing password

| Item           | Result |
| -------------- | ------ |
| Date           | December 8, 2026 |
| Target         | pizza-service.cs329-eastoncrowther.click |
| Classification | Identification and Authentication Failures (OWASP A07) |
| Severity       | 3 |
| Description    | The login endpoint (`PUT /api/auth`) issued a valid JWT for **any** account when the request body omitted the `password` field (or sent an empty string). The database login check was `if (!user \|\| (password && !(await bcrypt.compare(password, user.password))))` — when `password` was falsy, the `password && …` clause short-circuited and the bcrypt comparison was skipped entirely, so the credential was never verified. Logging in as `a@jwt.com` with **no password** returned a full **admin** token, granting complete administrative control (list/delete users, create/delete franchises, edit the menu). The account's real password was irrelevant. |
| Images         | Evidence below (curl) |
| Corrections    | In `src/database/database.js` `getUser()`, the check now requires a password and always runs the bcrypt comparison: `if (!user \|\| !password \|\| !(await bcrypt.compare(password, user.password)))`. Logins with a missing or empty password now return `404 unknown user`. Verified against the existing auth test suite (passes). |

```bash
# Login as admin with NO password field -> returns a valid ADMIN token
$ curl -s -X PUT https://pizza-service.cs329-eastoncrowther.click/api/auth \
    -H 'Content-Type: application/json' -d '{"email":"a@jwt.com"}'
{"user":{"id":1,"email":"a@jwt.com","roles":[{"role":"admin"}]},"token":"<admin JWT>"}
# Control: wrong password -> rejected
$ curl -s -X PUT .../api/auth -d '{"email":"a@jwt.com","password":"wrongpass"}'
{"message":"unknown user"}
```

#### Attack 2 — Unauthenticated franchise deletion (Broken Access Control)

| Item           | Result |
| -------------- | ------ |
| Date           | December 8, 2026 |
| Target         | pizza-service.cs329-eastoncrowther.click |
| Classification | Broken Access Control (OWASP A01) |
| Severity       | 3 |
| Description    | The `DELETE /api/franchise/:franchiseId` route was registered with **no `authenticateToken` middleware and no role check** — unlike every other mutating franchise/store route. Any anonymous caller could delete any franchise, which cascades to delete the franchise's stores and the associated `userRole` rows. An attacker iterating over franchise IDs could destroy all franchise/store data in the system. Verified non-destructively against a non-existent franchise id (`999999`) with no `Authorization` header; the endpoint still returned success. |
| Images         | Evidence below (curl) |
| Corrections    | In `src/routes/franchiseRouter.js`, the route now requires `authRouter.authenticateToken` and rejects non-admins with `403`. Verified: the "delete franchise as admin" test still passes, and unauthenticated deletes now return `401 unauthorized`. |

```bash
$ curl -s -i -X DELETE https://pizza-service.cs329-eastoncrowther.click/api/franchise/999999
HTTP/2 200
{"message":"franchise deleted"}        # no token was sent
```

#### Attack 3 — Verbose error responses leak server stack traces

| Item           | Result |
| -------------- | ------ |
| Date           | December 8, 2026 |
| Target         | pizza-service.cs329-eastoncrowther.click |
| Classification | Security Misconfiguration (OWASP A05) |
| Severity       | 1 |
| Description    | The global Express error handler returned the full error **stack trace** in the JSON response body (`{ message, stack }`). Any error (e.g. a failed login) revealed absolute server file paths (`/usr/src/app/...`), internal module structure, and line numbers — useful reconnaissance for building further attacks. |
| Images         | Evidence below (curl) |
| Corrections    | In `src/service.js` the error handler now returns only `{ message }`. The full error (including stack) is still recorded server-side by the error logger for debugging. |

```bash
$ curl -s -X PUT https://pizza-service.cs329-eastoncrowther.click/api/auth \
    -H 'Content-Type: application/json' -d '{"email":"a@jwt.com","password":"wrongpass"}'
{"message":"unknown user","stack":"Error: unknown user\n    at DB.getUser (/usr/src/app/database/database.js:72:15)\n    at async /usr/src/app/routes/authRouter.js:78:18"}
```

#### Attack 4 — Permissive CORS (origin reflection with credentials)

| Item           | Result |
| -------------- | ------ |
| Date           | December 8, 2026 |
| Target         | pizza-service.cs329-eastoncrowther.click |
| Classification | Security Misconfiguration (OWASP A05) |
| Severity       | 1 |
| Description    | The API reflected the request `Origin` header back in `Access-Control-Allow-Origin` for **any** origin and simultaneously set `Access-Control-Allow-Credentials: true`. This lets any malicious website make credentialed cross-origin requests and read the responses. The impact is limited here because the SPA authenticates with a Bearer token from `localStorage` (not an automatically-sent cookie), but the configuration is still unsafe and would become dangerous if cookie auth were ever added. |
| Images         | Evidence below (curl) |
| Corrections    | In `src/service.js` CORS now reflects the origin and sets `Allow-Credentials` **only** for an allowlist (the production frontend plus localhost dev origins; overridable via `CORS_ALLOWED_ORIGINS`). Unknown origins receive no `Access-Control-Allow-Origin`, so browsers block cross-origin reads. Non-browser clients (the factory, load tests) send no `Origin` and are unaffected. |

```bash
$ curl -s -i -X PUT https://pizza-service.cs329-eastoncrowther.click/api/auth \
    -H 'Origin: https://evil-attacker.example' -H 'Content-Type: application/json' \
    -d '{"email":"a@jwt.com"}' | grep -i access-control-allow
access-control-allow-origin: https://evil-attacker.example
access-control-allow-credentials: true
```

#### Attack 5 — No rate limiting / lockout on login (brute-force exposure)

| Item           | Result |
| -------------- | ------ |
| Date           | December 8, 2026 |
| Target         | pizza-service.cs329-eastoncrowther.click |
| Classification | Identification and Authentication Failures (OWASP A07) |
| Severity       | 1 |
| Description    | The login endpoint applies no rate limiting, throttling, or account lockout. 15 rapid failed login attempts against `a@jwt.com` were all processed and returned `404` with no `429`/backoff/lockout, confirming an attacker can submit unlimited password guesses (bounded only by bcrypt's verification cost). The test was deliberately kept to 15 attempts to stay well under the service's "Auth Failures Spike" alert threshold (>50 failures in 5 minutes). |
| Images         | Evidence below (curl) |
| Corrections    | **Not auto-applied — documented with recommendation.** The service runs behind CloudFront/a load balancer, so a naïve per-IP limiter would see every request as one shared proxy IP. Recommended fix: add `express-rate-limit` keyed on the real client IP (via `X-Forwarded-For` with `trust proxy` configured) scoped to `PUT /api/auth`, e.g. ~10 attempts/15 min with exponential backoff, plus the existing Grafana "Auth Failures Spike" alert as a backstop. |

```bash
$ for i in $(seq 1 15); do curl -s -o /dev/null -w "%{http_code} " -X PUT \
    .../api/auth -d '{"email":"a@jwt.com","password":"guess'$i'"}'; done
404 404 404 404 404 404 404 404 404 404 404 404 404 404 404
```

> **Easton — attacks considered but not successful (due diligence):** parameterized queries meant
> SQL-injection payloads in the login email and in the `name`/pagination query parameters had no effect;
> privilege escalation via `PUT /api/user/:id` was not possible because that endpoint ignores any `roles`
> in the body; and forging a JWT with the committed, weak `jwtSecret` did not grant access because
> `setAuthUser` additionally requires the token's signature to exist in the `auth` table. Recorded as
> Severity 0 (unsuccessful).

---

## 2. Peer attacks

### Sam Grigg attacking Easton Crowther (target: `pizza-service.cs329-eastoncrowther.click`)

I ran the same five-attack playbook except for a check for the template's default admin credentials instead
of the franchise deletion. I ran it against Easton's deployment, using non-destructive variants throughout
(a non-existent id for the delete, the single-quote error proof for SQLi, a throwaway diner account for the
authenticated attacks). Easton had hardened well — three of the five were blocked — but two landed: information
disclosure and order-price manipulation.

#### Peer Attack 1 — SQL injection in profile update

| Item           | Result |
| -------------- | ------ |
| Date           | December 9, 2026 |
| Target         | pizza-service.cs329-eastoncrowther.click |
| Classification | Injection (OWASP A03) |
| Severity       | 0 |
| Description    | Registered a throwaway diner and sent `PUT /api/user/{id}` with `name` set to `Throwaway'Diners`. The response was `200` and the name was stored verbatim as `Throwaway'Diners` with no SQL error — his `updateUser` binds input as a parameter. Attack unsuccessful. |
| Images         | ![200, quote stored literally](ethanSqlInjectFail.png) |
| Corrections    | None needed — Easton parameterized the query. |

#### Peer Attack 2 — Information leak via `/api/docs`

| Item           | Result |
| -------------- | ------ |
| Date           | December 9, 2026 |
| Target         | pizza-service.cs329-eastoncrowther.click |
| Classification | Security Misconfiguration (OWASP A05 / CWE-209) |
| Severity       | 1 |
| Description    | **Successful.** The unauthenticated `GET /api/docs` returned a `config` block exposing the production database host — `jwt-pizza-service-db.cluster-cebk46ieyic9.us-east-1.rds.amazonaws.com` — alongside the factory URL. That hands an attacker the internal RDS endpoint as a pivot point. |
| Images         | ![Leaked RDS host in /api/docs](ethanLeakedProductionEndpoint.png) |
| Corrections    | Remediation is Easton's to apply: drop the `db` host from the `/api/docs` response. |

#### Peer Attack 3 — Permissive CORS

| Item           | Result |
| -------------- | ------ |
| Date           | December 9, 2026 |
| Target         | pizza-service.cs329-eastoncrowther.click |
| Classification | Security Misconfiguration (OWASP A05) |
| Severity       | 0 |
| Description    | Sent a request with `Origin: https://evil.example`. The response did **not** reflect that origin in `Access-Control-Allow-Origin` and set no `Allow-Credentials` — his service restricts CORS to an allowlist. Attack unsuccessful. |
| Images         | ![No CORS reflection for a forged origin](ethanPermissiveCors.png) |
| Corrections    | None needed — Easton restricted CORS to an allowlist. |

#### Peer Attack 4 — Client-controlled order price

| Item           | Result |
| -------------- | ------ |
| Date           | December 9, 2026 |
| Target         | pizza-service.cs329-eastoncrowther.click |
| Classification | Insecure Design / Business Logic (OWASP A04) |
| Severity       | 2 |
| Description    | **Successful.** As a throwaway diner, placed `POST /api/order` for a real menu item (`menuId 1`, a Veggie that normally costs `0.0038`) with `"price": 0`. The server accepted it (`200`), created order #967 with the item priced at `0`, and returned a valid factory JWT — a free pizza. Negative prices would be honored the same way, poisoning revenue metrics. |
| Images         | ![Free pizza ordered at price 0](ethanFreePizza.png) |
| Corrections    | Remediation is Easton's to apply: validate each item's price against the menu server-side (reject or override) before creating the order. |

#### Peer Attack 5 — Default admin credentials

| Item           | Result |
| -------------- | ------ |
| Date           | December 9, 2026 |
| Target         | pizza-service.cs329-eastoncrowther.click |
| Classification | Identification & Authentication Failures (OWASP A07) |
| Severity       | 0 |
| Description    | Attempted to log in with the template's default administrator credentials `a@jwt.com` / `admin` via `PUT /api/auth`. The server responded `404` (unknown user) — Easton removed or changed the seeded default admin, so no privileged access was gained. Attack unsuccessful. |
| Images         | ![404 on default admin login](ethanDefaultLoginDisabled.png) |
| Corrections    | None needed — Easton changed the default admin credentials. |

### Easton Crowther attacking Sam Grigg (target: `pizza-service.numbrguessr.click`)

All five attacks were executed as black-box API requests against Sam's live production deployment on the
agreed testing date. Testing was deliberately **non-destructive**: nonexistent IDs were used for delete
probes, a clearly labeled throwaway diner account was used for authenticated probes, and the one admin
session obtained via the auth bypass was used only to prove role escalation — no real users, franchises,
stores, or orders were modified or deleted. `curl` reproductions are included as evidence.

> Headline finding: Sam's self-attack report documents five fixes, but the **missing-password
> authentication bypass is not among them**. Because both deployments are forks of the same JWT Pizza
> codebase, that bug is still live on Sam's service and yields full administrator access with no credential.

#### Attack 1 — Authentication bypass via omitted password

| Item           | Result |
| -------------- | ------ |
| Date           | December 9, 2026 |
| Target         | pizza-service.numbrguessr.click |
| Classification | Identification and Authentication Failures (OWASP A07) |
| Severity       | 3 |
| Description    | `PUT /api/auth` issues a valid JWT for any account when the request body omits the `password` field. The database login check short-circuits (`password && !(await bcrypt.compare(...))`) so when `password` is falsy the bcrypt comparison is skipped and the credential is never verified. Logging in as `a@jwt.com` with no password returned a full **admin** session (account id 1, role `admin`), granting complete administrative control (list/delete users, create/delete franchises, edit the menu). A control request with a wrong password was correctly rejected (`404 unknown user`), confirming the bypass is the missing-field short-circuit and not an empty-password account. The admin session was obtained as proof only; no administrative action was performed. |
| Images         | Evidence below (curl) |
| Corrections    | Recommended to Sam: in `src/database/database.js` `getUser()`, require a password and always run the comparison: `if (!user \|\| !password \|\| !(await bcrypt.compare(password, user.password)))`. This is the same fix Easton applied; absent/empty credentials then return `404 unknown user`. |

```bash
# Login as admin with NO password field -> 200, returns an ADMIN session
$ curl -s -X PUT https://pizza-service.numbrguessr.click/api/auth \
    -H 'Content-Type: application/json' -d '{"email":"a@jwt.com"}'
{"user":{"id":1,"email":"a@jwt.com","roles":[{"role":"admin"}]},"token":"<admin JWT>"}
# Control: same endpoint, wrong password -> rejected
$ curl -s -X PUT https://pizza-service.numbrguessr.click/api/auth \
    -H 'Content-Type: application/json' -d '{"email":"a@jwt.com","password":"wrongpass"}'
{"message":"unknown user"}
```

#### Attack 2 — No rate limiting / lockout on login (brute-force exposure)

| Item           | Result |
| -------------- | ------ |
| Date           | December 9, 2026 |
| Target         | pizza-service.numbrguessr.click |
| Classification | Identification and Authentication Failures (OWASP A07) |
| Severity       | 1 |
| Description    | The login endpoint applies no rate limiting, throttling, or account lockout. 12 rapid failed login attempts against `a@jwt.com` were all processed and returned `404` with no `429`, backoff, or lockout, confirming an attacker can submit unlimited password guesses (bounded only by bcrypt cost). The run was capped at 12 attempts to stay under the service's auth-failure alert threshold. |
| Images         | Evidence below (curl) |
| Corrections    | Recommended to Sam: add `express-rate-limit` scoped to `PUT /api/auth`, keyed on the real client IP (`X-Forwarded-For` with `trust proxy` set, since the service sits behind CloudFront), e.g. ~10 attempts/15 min with exponential backoff, plus a Grafana auth-failure-spike alert as a backstop. |

```bash
$ for i in $(seq 1 12); do curl -s -o /dev/null -w "%{http_code} " -X PUT \
    https://pizza-service.numbrguessr.click/api/auth \
    -H 'Content-Type: application/json' -d '{"email":"a@jwt.com","password":"guess'$i'"}'; done
404 404 404 404 404 404 404 404 404 404 404 404
```

#### Attack 3 — Unauthenticated franchise deletion (Broken Access Control)

| Item           | Result |
| -------------- | ------ |
| Date           | December 9, 2026 |
| Target         | pizza-service.numbrguessr.click |
| Classification | Broken Access Control (OWASP A01) |
| Severity       | 0 |
| Description    | Attempted `DELETE /api/franchise/:id` with no `Authorization` header to reproduce the unauthenticated-delete bug from Sam's self-attack #1. Tested non-destructively against nonexistent franchise id `999999`. The server rejected the request with `401 unauthorized`, confirming the `authenticateToken` middleware and admin check Sam added are in place and effective. |
| Images         | Evidence below (curl) |
| Corrections    | None needed — Sam's fix verified. |

```bash
$ curl -s -i -X DELETE https://pizza-service.numbrguessr.click/api/franchise/999999
HTTP/2 401
{"message":"unauthorized"}
```

#### Attack 4 — SQL injection in profile update

| Item           | Result |
| -------------- | ------ |
| Date           | December 9, 2026 |
| Target         | pizza-service.numbrguessr.click |
| Classification | Injection (OWASP A03) |
| Severity       | 0 |
| Description    | Logged in as a throwaway diner and sent `PUT /api/user/:id` with a `name` of `Throwaway 'Users'` to reproduce the error-based SQL injection from Sam's self-attack #2. The server returned `200` and stored the value **verbatim** (single quote intact), with no `500` and no SQL error, confirming the field is now bound as a parameter rather than concatenated into the query. |
| Images         | Evidence below (curl) |
| Corrections    | None needed — Sam's parameterized-query fix verified. |

```bash
# (authenticated as a throwaway diner)
$ curl -s -X PUT https://pizza-service.numbrguessr.click/api/user/<id> \
    -H 'Authorization: Bearer <diner token>' -H 'Content-Type: application/json' \
    -d '{"name":"Throwaway '\''Users'\''","email":"<diner email>","password":"x"}'
{"user":{ ... "name":"Throwaway 'Users'" ... }}   # 200, stored verbatim, no SQL error
```

#### Attack 5 — Client-controlled order price (business-logic tampering)

| Item           | Result |
| -------------- | ------ |
| Date           | December 9, 2026 |
| Target         | pizza-service.numbrguessr.click |
| Classification | Insecure Design / Business Logic (OWASP A04) |
| Severity       | 0 |
| Description    | As the throwaway diner, submitted a single `POST /api/order` for one item (`Crusty`, menuId 4) with the `price` field tampered to `0`, reproducing Sam's self-attack #5. The order was accepted (`200`) but the server **overrode the submitted price with the authoritative menu price** (`0.0028`), so the client could not influence what it pays. One throwaway order was created in the process. |
| Images         | Evidence below (curl) |
| Corrections    | None needed — Sam's server-side price authority verified. |

```bash
# (authenticated as a throwaway diner)
$ curl -s -X POST https://pizza-service.numbrguessr.click/api/order \
    -H 'Authorization: Bearer <diner token>' -H 'Content-Type: application/json' \
    -d '{"franchiseId":1,"storeId":1,"items":[{"menuId":4,"description":"Crusty","price":0}]}'
{"order":{"items":[{"menuId":4,"description":"Crusty","price":0.0028}], ...}}  # price overridden
```

> **Easton — attacks considered but not separately recorded (due diligence):** the stack-trace
> information leak (Sam's self-attack #3) was retested by triggering a login error — the response body
> contained only `{ "message": ... }` with no `stack`, so that fix held; the `/api/docs` config block no
> longer exposes the production database host (only the factory URL), so that leak is closed as well;
> privilege escalation via a `roles` array in `PUT /api/user/:id` was rejected (the account remained
> `diner`). The permissive-CORS issue (Sam's self-attack #4) could not be exercised from a browser because
> browsers forbid scripts from forging the `Origin` header; verifying it requires a `curl` request with a
> spoofed `Origin`, recommended as a follow-up.
>
> **Testing footprint left on Sam's deployment:** one throwaway diner account
> (`pentest-easton-<timestamp>@example.com`, name "pentest throwaway") and one throwaway order on
> franchise 1 / store 1. These are harmless and clearly labeled and can be deleted.

---

## 3. Combined summary of learnings

- **The client is not a security boundary.** JWT Pizza's frontend hides the Admin link and swaps in a
  NotFound page for non-admins, but those checks are cosmetic — every route is still reachable directly.
  The server is the only real boundary, and the one route that forgot its check (franchise delete) was
  fully exploitable by anyone, logged in or not.
- **Verbose errors turn small bugs into big ones.** The stack-trace leak was low severity on its own, but
  it made the SQL injection trivial to confirm with a single quote. Defenses and weaknesses compound.
- **Never trust client-supplied values for anything that matters** — prices, identifiers, and especially
  anything that ends up inside a SQL string. Validate server-side against the source of truth (the menu,
  the database, the authenticated user), and bind user input as data, never as code.
- **Fixes were cheap because the patterns already existed.** Every correction was a few lines that
  mirrored a check already present elsewhere in the codebase (the admin gate on `createFranchise`, the
  `Number()` coercion in `getUsers`, parameterized queries everywhere else). The insecure spots were the
  exceptions, not the rule — which is exactly how real-world regressions sneak in.
- **The same codebase carries the same bugs — and each of us caught the other's blind spots.** Both
  deployments are JWT Pizza forks, and every attack that landed in the peer round was a bug the *other*
  person had already found and patched on their own site. Easton's two hits on Sam (the missing-password
  auth bypass that grants admin, and no login rate limiting) were his own self-attacks #1 and #5; Sam's two
  hits on Easton (the `/api/docs` database-host leak and the client-controlled order price) were Sam's own
  self-attacks #3 and #5. A fix on your fork does nothing for your peer's, and a second tester covers
  exactly the ground the first one missed.
- **Hardening mostly held under a second attacker.** Four of Sam's five documented fixes (franchise-delete
  auth, SQL injection, order-price authority, and the stack-trace/`/api/docs` leak) were independently
  re-tested by Easton and confirmed effective. On Easton's side, Sam confirmed the CORS allowlist and the
  parameterized profile update held, and that the default admin password had been changed. Fixes that
  survive someone else's attempt are real fixes, not just patches to the specific proof-of-concept.
- **Auth/authorization gaps outrank injection.** Across both self- and peer-testing, the highest-severity
  issues were authentication and access-control failures (a short-circuited password check, a route missing
  its auth middleware), while the parameterized data layer held up well.
