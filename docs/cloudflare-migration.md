# Cloudflare hosting migration

The production Worker is `boccia-website`, in Cloudflare account
`1424d7fb0777bebe6c4d4a25dacb8bd5`. GitHub main pushes trigger the
existing Cloudflare Workers build (`npm run build`, then `npx wrangler deploy`).
The asset directory and custom domains are declared in `wrangler.jsonc`.
The workers.dev URL remains available for verification and troubleshooting:
https://boccia-website.queenahmk.workers.dev/.

## Production cutover — 29 November 2026, Hong Kong time

- The latest website fixes were deployed successfully from commit
  `7c8e00970503300b57286a5ca2c95f61c534ed29`.
- Cloudflare zone `8c1520e6018d58f8e211f75fbb67dbc8` is active.
- HKDNR saved the nameserver change under reference `MNS1007377`, at
  approximately 21:39 HKT. The saved nameservers are exactly:
  - `houston.ns.cloudflare.com`
  - `lilyana.ns.cloudflare.com`
- Public DNS-over-HTTPS confirms the Cloudflare nameservers and Cloudflare
  IPv4/IPv6 addresses. Some resolvers still cache the former DNS answers.
- Universal SSL validation reports `active`. Production HTTPS was verified
  at a published Cloudflare IP with normal certificate validation, and
  responses include `server: cloudflare` and `cf-ray`.
- Both `hkboccia.com.hk` and `www.hkboccia.com.hk` are attached to the Worker.
- The complete HKDNR inventory was reviewed: four apex A records pointing
  to GitHub Pages, a www CNAME pointing to `queenahmk-art.github.io`, and
  the Google site verification TXT record. No MX records were configured.
- The Google verification TXT record is preserved in Cloudflare. Website
  records are now managed by the Worker custom domains. During Cloudflare
  activation, DNS-only GitHub records temporarily maintained the previous
  origin; the Worker was reattached after certificate validation succeeded.
- A zone redirect ruleset `834f926ee5db4136a886ae7221ff67d3` sends HTTP and
  www requests to the HTTPS apex domain with status 301, preserving paths
  and query strings. This zone rule is managed separately from Wrangler.
- After explicit approval, the old HKDNR DNSSEC DS was removed at approximately
  01:38 HKT. Google and Cloudflare DNS-over-HTTPS returned no DS record.
- The original DS TTL was 28,800 seconds (eight hours). Google, Cloudflare
  and the local resolver returned no old DS before the nameserver cutover.
- Cloudflare DNSSEC signing is enabled, but the parent DS has intentionally
  not been published yet: old NS answers had a TTL of 604,800 seconds
  (seven days), and an actual query still reached HKDNR during propagation.
- The local resolver had a negative DNS cache during verification. Direct
  Cloudflare-IP checks retain normal TLS validation; these do not prove that
  every resolver has finished propagating.

## Content verification before the GitHub update

On 29 November 2026, the local build was compared with the production
Cloudflare endpoint using SHA-256 hashes. All 50 public build files matched
byte for byte, including the 23 prerendered routes, both localized error
pages, images, CSS, JavaScript, robots.txt, sitemap and verification file.
The error documents were checked through nonexistent routes; Cloudflare's
canonical redirect was followed for the Google verification file. The
internal Vite manifest and GitHub Pages CNAME metadata were excluded.
TLS validation remained enabled when resolving the production hostname to
its published Cloudflare IP while the local resolver retained stale data.

The website source under `src`, `public` and `scripts`, the HTML entry point,
package files and Vite configuration were unchanged from GitHub main
`7c8e00970503300b57286a5ca2c95f61c534ed29`. The repository update only records
the Worker custom domains and this operational runbook.

Build, SEO audit, workflow security audit and all nine security tests passed.
The Codex Security plugin diff scan could not start because it did not
recognize the Git worktree; no successful plugin scan is claimed.

## Remaining propagation and DNSSEC checks

1. Recheck normal DNS resolution from independent resolvers and the local
   network. Leave the original GitHub Pages website available while old
   nameserver/address caches expire.
2. Verify the Worker domains and certificate state. Test apex and www HTTPS,
   bilingual deep links and reloads, assets, sitemap, robots, contact links,
   and HTTP 404 for nonexistent routes and assets. Check that responses
   actually come from Cloudflare rather than the former GitHub origin.
3. After the previous nameserver caches expire, add Cloudflare's generated
   DS at HKDNR and verify the complete validation chain.
   Publishing the new DS while old nameservers are still cached can cause
   DNSSEC failures. The observed former NS TTL is seven days: for this
   cutover, conservatively recheck on or after **6 December 2026 at 22:00 HKT**.
   Retrieve the current DS from Cloudflare again rather than assuming the
   following saved value is still current:

   ```text
   Key tag: 2371
   Algorithm: 13
   Digest type: 2
   Digest: AF739E54226F7C90327D284BED5EDAB3D0AA6FBDF562E1C50B7F3A65EA088EC7
   ```

4. Once old hosting is no longer needed, retire the GitHub Pages deploy job.
   Retain build, SEO and security checks in GitHub Actions.

## Existing hosting rollback reference

The previous authoritative nameservers are `ns9.hkdnr.net.hk`,
`ns10.hkdnr.net.hk`, `ns11.hkdnr.net.hk`, and `ns12.hkdnr.net.hk`.
The previous apex A values are `185.199.108.153`, `185.199.109.153`,
`185.199.110.153`, and `185.199.111.153`; www pointed to
`queenahmk-art.github.io`. Preserve the TXT record during any rollback.
Do not restore an old DS without checking that it matches the currently
authoritative provider's DNSKEY and that nameserver propagation is complete.

## References

- https://developers.cloudflare.com/dns/dnssec/
- https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/
- https://developers.cloudflare.com/workers/configuration/routing/custom-domains/
- https://developers.cloudflare.com/workers/wrangler/configuration/
