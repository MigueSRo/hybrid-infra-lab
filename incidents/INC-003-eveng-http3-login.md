# INC-003: EVE-NG login silently failed behind Cloudflare because of HTTP/3

| | |
|---|---|
| **Date** | Late November 2026 |
| **Impact** | EVE-NG unusable through `eve.example.com`; direct access by IP worked |
| **Trigger** | Publishing EVE-NG through Cloudflare Tunnel + Access |

## Symptoms

- Through Cloudflare, the login form accepted the credentials, the server logged a successful login, and **nothing happened**. No error, no redirect.
- The same credentials over the internal IP worked normally.
- No errors on the server side.

## Investigation

Server-side causes were checked first (cookies, client IP handling behind the proxy). They were a detour: the server was doing its job.

The useful clue was in the browser DevTools: the response to the login call came back **200**, protocol **`HTTP/3`**.

EVE-NG's AngularJS login controller checks:

```js
if (response.status == '200' && response.statusText == 'OK') {
```

## Root cause

`statusText` is the HTTP **reason phrase** (`OK`). It exists in HTTP/1.1 only. HTTP/2 and HTTP/3 have no reason phrase, so browsers expose `statusText` as an empty string.

| Path | Protocol to browser | `statusText` | Result |
|---|---|---|---|
| Direct by IP | HTTP/1.1 | `"OK"` | Login works |
| Through Cloudflare | HTTP/3 | `""` | Condition fails silently |

The application compared on a field that modern protocols do not carry. Cloudflare negotiates HTTP/3 with the browser and there is no practical way to force HTTP/1.1 end to end, so the fix had to be in the client code.

## Resolution

1. Backed up the AngularJS directory.
2. Removed every `&& <x>.statusText == '...'` clause across the controllers with a scoped `sed`, keeping the status-code comparison intact.
3. Purged the Cloudflare cache and hard-reloaded the browser, since the old `loginCtrl.js` was being served from cache.
4. Reverted an earlier, unnecessary server-side change made during the detour, to keep EVE-NG as close to stock as possible.

## Lessons

- **"Works by IP, fails through the proxy" is a protocol question before it is an auth question.** Check what the browser actually negotiated.
- **Revert your detours.** Changes made while chasing the wrong hypothesis should not stay in production.

## Action items

- [x] Patch documented; it is lost on any EVE-NG upgrade. If the symptom returns after an upgrade, it is this.
- [ ] Report upstream or keep a re-apply script
