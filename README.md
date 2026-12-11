# Swagger UI remote spec loading PoC (?url=)

Benign OpenAPI spec used to show that the production Swagger UI at `https://subsidie.cultureelerfgoed.nl/swagger/index.html` loads and renders an attacker-controlled spec from the `?url=` query parameter (GHSA-qrmm-w75w-3wpx). Swagger UI version on target: 3.40.0. The `/swagger/` path is served without a Content-Security-Policy.

This is content spoofing / phishing on a trusted government origin. It is not XSS: 3.40.0 is past the DOMPurify fix (< 3.38.0).

## Files

- `evil-spec.json` - benign PoC spec. All links and servers point to `attacker.example` (reserved, never resolves). No data is collected.

## Reproduce

1. Open in a browser:

   https://subsidie.cultureelerfgoed.nl/swagger/index.html?url=https://raw.githubusercontent.com/banshpalharsh/swagger-ui-poc/main/evil-spec.json

2. The page title, description, DigiD-style link and server list from `evil-spec.json` render under the `subsidie.cultureelerfgoed.nl` origin (check the address bar).

`raw.githubusercontent.com` returns `Access-Control-Allow-Origin: *`, so the browser fetch from the target origin succeeds.

## Remediation

Disable Swagger UI in production or put it behind authentication. If it stays, upgrade swagger-ui, set `queryConfigEnabled: false` (or stop reading `url` from the query string), and apply the app's CSP to `/swagger/`.
