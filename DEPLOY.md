# DEPLOY — main-street-studios-tell-city (t_9e658741)

- Slug: main-street-studios-tell-city
- Business: Main Street Studios — beauty salon + gift retail, 506 Main St, Tell City, IN 47586
- Owner: Leslie Masterson · (812) 660-1592 · leslie.masterson20@gmail.com (Herald chamber release, press-issued)
- Built: 2026-12-17, template-v2 (rehams-cake-gallery lineage), 10 pages (home, services hub, hair, nails, skin, gifts, contact, privacy, thanks, 404)
- Repo: github.com/gnaritas/main-street-studios-tell-city (public)
- Railway: project d26b7ebe-7e42-4325-90b8-0d5a9c8479ff (onsmalltalk-fleet-5), service d5296117-da9e-4496-83ad-723760f80f81, env production
- Service domain: 45f43b3f-0427-4b8e-bf45-ffb2a5a9072a → main-street-studios-tell-city-demo.up.railway.app (ACTIVE)
- Origin (funnel canonical): https://main-street-studios-tell-city-demo.up.railway.app
- Demo subdomain (white-label): https://main-street-studios-tell-city.onsmalltalk.com — wildcard-router map entry added 2026-12-17 (map 206 slugs, router redeployed d660a2f7). SUBDOMAIN SERVING BLOCKED: wildcard *.onsmalltalk.com cert NOT ISSUED (LE rate limit; railway domain status 32d23553 = "Let's Encrypt rate limit exceeded"; ALL 205 wildcard siblings 000 likewise). Cert re-issuance owned by card t_0294f820 + waker 5a2a379b, LE window ~2026-12-18 23:00. DNS + map are correct — do not touch.
- Deploys row: lane.db deploys (sites_agency_state.py set deploy, exported + verified IDENTICAL 2026-12-17)
- Variables: BREVO_API_KEY set (89 chars, xkeysib…, sha256_16 cffe2fd403422f54) — set via railway variable set, auto-redeploy 5547c40a SUCCESS
- Proofs (2026-12-17): healthz 200 "ok"; x-robots-tag present; /open?t=… 200 image/gif 43B; full page walk 16×200 + 404; POST /contact → 303 /thanks + MAILSENT in container logs; _verify PASS (10 pages, no fail/warn, max 127.8KB)
- Render sweep: 20 shots (10 pages × 1280/390), DOM gate PASS zero overflow/console errors; vision pass: 5 per-shot + 8-cell montage; defects found & fixed: contact notebox 0px gap (style.css margin-top:16px, redeploy 5904e9b8), hero img attrs 900×600→900×675; re-sweep PASS; ✦ brand glyph = intentional (aria-hidden entity)
- Funnel lines: OPEN/CLICK/CONTACT verified local + live (bare console.log, JSON shape)
- Photos: 1 GBP photo (photos/photo-1.jpg, 900×675, 148KB, vision-verified signage reads "MAIN STREET STUDIOS" — see photos/photos_receipt.json) — below 3-photo gate → pitch HELD, gallery card pending
- PITCH: not sent. Parked scheduled pending (a) wildcard cert live, (b) gallery ≥3 photos. v7 subject "Website demo for Main Street Studios", founder bundle per PITCH.md.