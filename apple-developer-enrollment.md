# Apple Developer Program — Enrollment + D&B Mitigation Playbook

Hylla, Inc. needs an Apple Developer Program **organization** account to ship
Tillsyn, ro-email, and ro-browse on iOS + macOS under the corp brand. Apple
requires a D-U-N-S Number from Dun & Bradstreet for organization enrollment;
this can't be avoided for a corp-listed Seller name.

What *can* be controlled is how much personal contact info reaches D&B's
marketing pipeline. This doc captures the playbook for getting through DUNS
issuance with minimum ongoing D&B contact.

## All mitigations below are free.

The DUNS Number itself is **free** when requested via Apple's lookup tool.
D&B will sell you premium business-credit reports, monitoring services, and
"D&B Hoovers" sales tools — none of which are required for an Apple
membership. **Decline everything.**

## Pre-submission checklist

Have these ready before you hit Apple's lookup tool. Goal: every contact
field on the form points to something *not personal*.

- [ ] **Legal entity name** — exactly as filed in Delaware (e.g., "Hylla, Inc.").
- [ ] **Business address** — use the **registered agent's address** that
      Clerky / Harvard Business Services / your formation provider gave you,
      NOT your home address, NOT your co-working address. This is the
      Delaware filing address; it's already public on the certificate of
      incorporation. D&B records that address, not yours.
- [ ] **Business phone** — Google Voice number or a secondary line. **Do not
      use your personal cell.** D&B's sales calls go to whatever number you
      enter on this form, and they will keep that number in their CRM
      indefinitely.
- [ ] **Business email** — a burn / catch-all address on hylla.io that
      auto-files to a folder you don't read. Suggested: `duns@hylla.io` or
      `legal@hylla.io`. Do **not** use your personal Gmail or your normal
      `you@hylla.io` work address.
- [ ] **EIN** — get it first via IRS online (same-day for US-incorporated
      entities). D&B may ask for supporting docs; EIN confirmation letter
      (Form CP 575) is the cleanest one to provide.
- [ ] **Date of incorporation** — from the Delaware certificate.
- [ ] **Number of employees** — if you're solo, "1" is fine. If pre-revenue,
      "0" can also work; D&B may push you to "1+".
- [ ] **Annual revenue estimate** — for a pre-revenue startup, "$0" is
      accepted; some founders enter "<$100K" to avoid downstream "you
      reported $0 revenue" follow-ups.

## Step-by-step DUNS request (via Apple)

1. Go to https://developer.apple.com/enroll/duns-lookup/.
2. Enter Hylla, Inc. + business address (per checklist above). The tool
   first checks if D&B already has a record for this entity.
3. **If found** — note the DUNS number, you're done with the lookup. Skip
   to "Post-issuance" below.
4. **If not found** — click through to "Submit information for a free DUNS
   Number." Fill the form using only the burn-email / registered-agent /
   Google-Voice fields above. Apple forwards to D&B internally.
5. **Marketing opt-out** — D&B's form has a checkbox to opt out of
   marketing communications. **Check it.** Honored unevenly in practice;
   still costs nothing.
6. Wait ~5 business days for D&B to issue the number.
7. Wait ~2 more business days for Apple to receive the data from D&B.
8. Total wall-clock: ~7 business days. Engineering time on your side:
   ~30 minutes for the form, then nothing until enrollment.

## Post-issuance — calls / emails you'll get and how to handle them

D&B's marketing pipeline activates within ~2 weeks of DUNS issuance.
Expected contacts:

- **Email pitches for D&B Hoovers / business credit monitoring / iUpdate.**
  All from `@dnb.com` or affiliates. Auto-filter the burn email to a
  folder, never read it.
- **Cold call from a D&B sales rep** to the business phone you provided.
  Decline politely once: "We're an Apple Developer enrollment only, no
  premium services. Please remove this number from your call list." They
  *should* honor a removal request per FTC/TSR rules; sometimes they
  don't. Block the number on the second call.
- **Periodic "verify your D&B record" emails** trying to upsell iUpdate
  (their paid record-management service). The free version of iUpdate
  exists; you don't need the paid one. Ignore the upsell.
- **Mail to the registered-agent address.** Your registered agent
  (Harvard / Northwest / similar) typically discards or scans third-party
  marketing mail; D&B mailers go in the discard pile.

## Active steps to dampen the marketing signal

After the DUNS issues, take these one-time actions:

- [ ] **Call D&B's privacy line** (1-800-234-3867) and request "removal
      from marketing and sales-prospect lists." Reference your DUNS.
      Mixed results, but free, takes ~10 minutes.
- [ ] **Email `optout@dnb.com`** with the same request, in writing. Costs
      nothing, creates a paper trail if you need to escalate later.
- [ ] **Set up an inbox filter** on the burn email — anything from
      `dnb.com` or `dunbradstreet.com` archives automatically.
- [ ] **Block the cold-call number** on the business phone after the first
      removal request goes ignored.
- [ ] **Don't claim or "verify" your D&B record** in iUpdate unless Apple
      specifically requires it. Verifying creates an active touchpoint
      D&B then uses for outreach.

## What you cannot prevent

D&B will *have* a record on Hylla, Inc. — that's what the DUNS *is*.
The record will appear in their public business directory at
`dnb.com/business-directory` and similar. Anyone can look up Hylla and
see basic public-record info (name, registered-agent address, "estimated"
employee count, "estimated" revenue, year established). This can't be
opted out; the DUNS infrastructure is what makes the record exist.

What you've controlled: D&B has *no* record of you personally, no
direct line to your phone, no path to your real inbox. Their marketing
hits the burn email, gets archived, and you never see it.

## Sequencing with Hylla incorporation

```
Day 0  — Delaware certificate of incorporation arrives (already done).
Day 1  — Clerky 83(b) + EIN. EIN issues same-day via IRS online.
Day 2  — DUNS lookup-or-request via Apple's tool, with EIN, registered-
         agent address, burn email, Google Voice, marketing opt-out.
Day 7  — D&B issues DUNS.
Day 9  — Apple receives DUNS data from D&B.
Day 9+ — Enroll Hylla, Inc. in Apple Developer Program ($99/yr,
         organization tier). One membership covers Tillsyn iOS,
         ro-email iOS + macOS, ro-browse iOS + macOS, and any
         future Hylla-branded apps.
Day 11 — Apple processes enrollment. Code-signing certs available.
Day 21 — Optional: call D&B privacy line, email optout@dnb.com,
         set up inbox filters.
```

## Open questions to revisit

- Whether to formally register a DBA (e.g., "Hylla" without "Inc.")
  for cleaner App Store Seller display. DBA registration costs $50–$200
  in most US states; only worth it if "Hylla, Inc." vs "Hylla" matters
  for branding. Not urgent.
- Whether to add a `legal@hylla.io` alias separate from `duns@hylla.io`.
  Useful if D&B contact volume justifies a separate filter rule. Free
  to set up.

## Reference

- [Apple Developer — Enrollment help](https://developer.apple.com/help/account/membership/program-enrollment/)
- [Apple Developer — DUNS Number help](https://developer.apple.com/help/account/membership/D-U-N-S/)
- [Apple Developer — DUNS lookup tool](https://developer.apple.com/enroll/duns-lookup/)
- [Clerky — How to get a DUNS Number](https://help.clerky.com/article/2789-how-can-my-company-get-a-duns-number)
- [Dun & Bradstreet — Free DUNS request](https://www.dnb.com/en-us/smb/duns/get-a-duns.html)
