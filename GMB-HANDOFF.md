# Cypress Mobile Car Detailing Co — handoff

- GMB name: Cypress Mobile Car Detailing Co (pin from gmbreview.shop/map)
- Address: 9935 Barker Cypress Rd, Cypress, TX 77433 | Phone +1 346-534-6466 (new GHL number, named + whisper set, CSV row 59)
- Domain: cypresscardetailing.us (Spaceship, 1 yr, autoRenew off). NS = hasslo/vivienne.ns.cloudflare.com saved 2026-11-30; propagation PENDING (zone `pending`).
- Repo DaInfernalCoder/cypresscardetailing (Actions deploy, Worker `cypresscardetailing`); fallback https://cypresscardetailing.sumit-gmb-sites.workers.dev. Apex + www attached to the Worker; Purelymail DNS records imported.
- Site builder: ~/gmb-build/rebuild/site_cypress.py (original design: Young Serif/Hanken, bayou green + copper, arch photo, highway-sign badge).
- Done: site, logo, GMB pack (GMB-INFO/SOURCES/logo/4 covers/4 photos), scheduler entry+routes deployed + server sync copied, Review Kit address/quote roster deployed, sheet Backlinks rows A–C, /make queued (no Google account capacity: unassigned).

## Open
- [x] (Sumit ran it; NOTE car detailing needs no mailbox per 2026-11-30 rule, mailbox info@cypresscardetailing.us now exists, SMTP test failed ESOCKET) `bash "/Users/sumit/Documents/gmb/_GMB Operations/mailbox-setup/finish-mailboxes.sh" "/Users/sumit/Documents/gmb/_GMB Operations/mailbox-setup/mailboxes-batch-2026-11-30.txt"`
- [ ] Verify custom domain HTTPS + /scheduling once DNS propagates; run seo_check/cwv_check on https://cypresscardetailing.us
- [x] SEO architecture built (37 pages, seo_check 0 BLOCK, report in seo/REPORT.md) — was: SEO architecture gap: site has home/services(4)/about/contact only; checklist also wants locations (+nested service-in-city), reviews, gallery, blog (3-5), faq (seo_check: 91 BLOCK on workers.dev).
- [ ] Google Search Console TXT token from Sumit.
- [ ] After Google profile exists: paste Maps link in /make (adds review link, names).
