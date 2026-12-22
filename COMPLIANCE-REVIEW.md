# slash10 development compliance review — 22 December 2026

Development only; not a legal clearance or launch approval. Stable and the shared Supabase/Cloudflare production infrastructure must not be changed by this review.

## Implemented for review
- Catalogue previews use the HTML media player rather than a downloaded/decoded in-memory preview cache. Only linked, eligible Apple preview URLs are accepted; older saved editions without a direct link need to be searched again. Deezer catalogue calls are restored at the operator's request for existing search behaviour; provider access and terms remain unresolved. Ratings and original references are retained.
- Direct Apple store destinations and attribution are displayed near the ranker/Record Room preview controls. Plain text links are **not approved Apple badge artwork**; replace with genuine, verified Apple badge assets and assess promotional use before public release. Existing on-site artwork, including search, profiles, map and Room, is still pending licensing review.
- Ranking export sounds default to silence and cannot use API previews. Local audio export requires an explicit rights confirmation. That confirmation is not independent clearance.
- Generated ranking photos/videos, share posters, comparison and discography images, and Taste Map images/videos omit catalogue artwork (including blurred backgrounds and vinyl labels). Preserve formats, resolutions, ratings and existing animation/ranking engines. Development intentionally uses placeholders even for local cover files until there is a rights verification workflow.
- Account provides a JSON download of the current user's cloud rankings and a private contact route for account deletion/full access requests. Existing reporting, blocking and private-by-default profile functionality retained. No database migration or live data deletion.
- Terms/privacy drafts and footer expanded. Operator must confirm identity/contact and adoption before production.

## Release blockers / operator actions
1. Confirm legally permitted catalogue data, on-site artwork and preview uses (including Record Room, profile and Taste Map). Apple's API is promotional, not a general soundtrack or content redistribution license. Verify badge artwork via Apple identity guidelines; verify links appear near all relevant promotional material. Obtain suitable alternative sources or keep affected uses disabled if not covered. No Apple/Deezer communications were sent.
2. Verify all export pathways and shared-media handling with synthetic fixtures. Review existing share worker's historical files, deletion and expiry mechanisms separately; do not touch live shared links without approval. Local user audio requires rights to recording and composition and public-sharing permissions; no blanket licence.
3. Confirm GDPR controller identity, purpose-specific lawful bases and retention, processing contracts/international transfers, data subject rights procedures, local-storage/PECR treatment, backup deletion, breach response, and ICO fee exemption eligibility. Assess Children's Code applicability and age-appropriate privacy. Audit private profile/ranking authorization with disposable accounts; check leaked-password protection. Never expose service-role credentials or run destructive tests on shared production.
4. Assess Online Safety Act scope for profile/follow/share functions; where applicable complete risk and children's access assessments, implement appropriate moderation, complaints and safety procedures, record decisions. Existing report/block controls do not establish full compliance.
5. Confirm Google OAuth verification and domain configuration; check GitHub Pages and Cloudflare terms, inventory third-party code licences and assets, conduct trademark clearance for slash10 and /10 (including similar marks/classes). Do not select an open-source licence on the owner's behalf.
6. Deezer community response 19 December 2026 states unauthenticated public API access is planned to end in January 2027. Verify independently before using it again.
7. Have a UK IP/data protection professional review unresolved questions; no guarantee against legal claims.

## References
- https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/
- https://marketing.services.apple/itunes-identity-guidelines
- https://www.gov.uk/guidance/exceptions-to-copyright
- https://www.gov.uk/search-for-trademark
- https://ico.org.uk/for-organisations/advice-for-small-organisations/
- https://ico.org.uk/fee-checker
- https://www.ofcom.org.uk/os-toolkit/assessment-tool
- https://developers.google.com/identity/protocols/oauth2/production-readiness/policy-compliance
- https://en.deezercommunity.com/features-feedback-44/permission-to-use-deezer-30-second-previews-in-a-music-quiz-game-app-not-video-83699

## Read-only Supabase check (22 December 2026)
- public.rankings has authenticated owner-only SELECT/INSERT/UPDATE/DELETE policies; UPDATE checks both old and new owner. This is a policy inspection, not a two-account isolation test.
- Security advisor: leaked password protection disabled ([remediation](https://supabase.com/docs/guides/auth/password-security#password-strength-and-leaked-password-protection)); enable only after owner approves production settings. Eleven RLS-enabled tables in private schema have no direct policies; informational, not proof of exposed data. Review privileged RPCs and grants before launch.
- Local syntax and static checks passed. Browser tests blocked by missing Chromium executable; do not treat as end-to-end validation.
