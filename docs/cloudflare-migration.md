# Cloudflare hosting migration

The production Worker is `boccia-website`, in Cloudflare account
`1424d7fb0777bebe6c4d4a25dacb8bd5`. GitHub main pushes trigger the
existing Cloudflare Workers build (`npm run build`, then `npx wrangler deploy`).
The asset directory and custom domains are declared in `wrangler.jsonc`.
The workers.dev URL remains available for verification and troubleshooting:
https://boccia-website.queenahmk.workers.dev/.

## Cutover checkpoint — 29 November 2026, Hong Kong time

- The latest website fixes were deployed successfully from commit
  `7c8e00970503300b57286a5ca2c95f61c534ed29`.
- All 23 routes, missing-page/resource HTTP 404 responses, and responsive
  logo layouts were checked against the live Worker.
- Cloudflare zone `8c1520e6018d58f8e211f75fbb67dbc8` is pending delegation.
- Both `hkboccia.com.hk` and `www.hkboccia.com.hk` are attached to the Worker.
- The complete HKDNR inventory was reviewed: four apex A records pointing
  to GitHub Pages, a www CNAME pointing to `queenahmk-art.github.io`, and
  the Google site verification TXT record. No MX records were configured.
- The Google verification TXT record is preserved in Cloudflare. The website
  A/CNAME records in the pending Cloudflare zone were replaced by the
  Worker-managed domain records. HKDNR's live DNS records were not edited.
- After explicit approval, the old HKDNR DNSSEC DS was removed at approximately
  01:38 HKT. Google and Cloudflare DNS-over-HTTPS returned no DS record.
- A local resolver still had the old DS cached. Its RRSIG identifies the
  original DS TTL as 28,800 seconds (eight hours).
- Nameservers have **not** been changed. Keep GitHub Pages running until
  the formal domains serve the Worker successfully.

## Complete the cutover

1. Wait for the old DS TTL to expire. For this checkpoint, do not switch
   nameservers before **29 November 2026 at 09:45 HKT**. Check that HKDNR
   has not automatically re-enabled the old DNSSEC; if it has, remove the
   old DS again and restart the TTL wait.
2. Recheck the old DS through independent DNS resolvers. Do not switch
   while a known resolver still returns it.
3. In HKDNR, replace the entire nameserver list with exactly:
   - `houston.ns.cloudflare.com`
   - `lilyana.ns.cloudflare.com`
4. Confirm the saved registrar settings and check Cloudflare zone activation.
   Do not rely on an unsaved form or a submitted request as proof of cutover.
5. Verify the Worker domains and certificate state. Test apex and www HTTPS,
   bilingual deep links and reloads, assets, sitemap, robots, contact links,
   and HTTP 404 for nonexistent routes and assets. Check that responses
   actually come from Cloudflare rather than the former GitHub origin.
6. After the previous nameserver caches expire, enable Cloudflare DNSSEC,
   add its generated DS at HKDNR, and verify the complete validation chain.
   Publishing the new DS while old nameservers are still cached can cause
   DNSSEC failures. Measure the actual NS TTL; do not assume it is one hour.
7. Only after the domains work on Cloudflare, retire the GitHub Pages deploy
   job. Retain build, SEO and security checks in GitHub Actions.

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
