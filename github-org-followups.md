# GitHub Org Followups — `hylla-io`

Followup tasks deferred from the `hylla-io` org setup on 2026-04-27. Track here until done; transfer to Tillsyn once the project is bootstrapped there.

---

## 1. Verify the `hylla.io` domain on the org

**Status:** in progress 2026-04-27 via Spaceship DNS (the registrar `hylla.io` is hosted at). Mark complete once the GitHub Verified Domains page shows the green "Verified" badge.

**Why it matters:**
- Unlocks the green "Verified" badge on `github.com/hylla-io`.
- Enables **email-notification restriction by verified domain** (Org Settings → Authentication security) — routes all org notifications only to `*@hylla.io` addresses, blocking accidental routing to gmail.
- Required precursor for some enterprise features and trust signals (Verified Publisher status, certain marketplace listings).

**How:**
1. Go to <https://github.com/organizations/hylla-io/settings/verified_domains>.
2. Click **Add a domain** → enter `hylla.io`.
3. GitHub returns a TXT record like `_github-challenge-hylla-io=<random-token>`.
4. At the DNS registrar where `hylla.io` is hosted (Cloudflare / Namecheap / Porkbun / Route 53 / etc.), add:
   - Type: `TXT`
   - Name / Host: `_github-challenge-hylla-io`
   - Value: the token GitHub gave you
   - TTL: registrar default (or 300 if asked)
5. Wait 5–30 min for DNS propagation (verify with `dig TXT _github-challenge-hylla-io.hylla.io +short`).
6. Return to the GitHub page → click **Verify**.
7. After verification, optionally enable email-notification restriction at <https://github.com/organizations/hylla-io/settings/security>.

---

## 2. Authorize SSH for `github.com` and switch `stil` remote back to SSH

**Status:** deferred. Initial push of `hylla-io/stil` was rejected with `Permission denied (publickey)`. Remote was switched to HTTPS (`https://github.com/hylla-io/stil.git`) so the gh credential helper handles auth. Functional but suboptimal long-term.

**Why it matters:**
- SSH commit signing reuses the same SSH key, so authorizing SSH for github.com is a prerequisite for the signing setup in §3 below.
- Cleaner CLI ergonomics (`git@github.com:...` URLs, no credential-helper round-trips).

**How:**
1. Check existing keys: `ls ~/.ssh/id_*.pub`. If none, generate one: `ssh-keygen -t ed25519 -C "evanmschultz"`.
2. Add the public key to GitHub: <https://github.com/settings/ssh/new> → paste contents of `~/.ssh/id_ed25519.pub`.
3. Verify: `ssh -T git@github.com` should print "Hi evanmschultz! You've successfully authenticated...".
4. Confirm `ssh-add -l` shows the key in the agent. If not: `ssh-add ~/.ssh/id_ed25519` (or set up the key in `~/.ssh/config` with `AddKeysToAgent yes`).
5. Switch the `stil` remote back to SSH:
   ```bash
   git --git-dir=/Users/evanschultz/Documents/Code/hylla/styles/stil/.bare \
     remote set-url origin git@github.com:hylla-io/stil.git
   ```

---

## 3. Set up SSH commit signing and enable `required_signatures` on `stil/main`

**Status:** deferred. Branch protection on `stil/main` is in place, but `required_signatures` was deliberately left **off** because no signing key is configured globally. Until signing is set up, turning the flag on would brick all CLI pushes.

**Why it matters:**
- Signed commits prove authorship cryptographically — protects against impersonation in commit attribution.
- GitHub displays "Verified" badges next to signed commits; unsigned commits show no badge (and look less professional in public open-source repos).
- Once signed, `required_signatures: true` becomes safe to enforce, closing the loop on commit integrity.

**How (after §2 is done, since SSH signing reuses the SSH key):**
1. Tell git to sign with SSH:
   ```bash
   git config --global gpg.format ssh
   git config --global user.signingkey ~/.ssh/id_ed25519.pub
   git config --global commit.gpgsign true
   git config --global tag.gpgsign true
   ```
2. Tell GitHub the same key is used for signing: <https://github.com/settings/ssh/new> → "Add SSH key" → key type **Signing Key** (separate from the auth key entry, even though it's the same key file).
3. Test: in any repo, `git commit --allow-empty -m "test: signing test"` then `git log --show-signature -1`. Should print `Good "git" signature`.
4. Enable `required_signatures` on `stil/main`:
   ```bash
   gh api -X POST repos/hylla-io/stil/branches/main/protection/required_signatures \
     -H "Accept: application/vnd.github+json"
   ```
5. Verify on the protection rule view at <https://github.com/hylla-io/stil/settings/branches>.

---

## 4. Apply for GitHub Sponsors as `hylla-io`

**Status:** deferred until Hylla, Inc. has an EIN + business bank account (post-Clerky completion).

**Why it matters:**
- `hylla-io` qualifies as an org maintaining open-source projects (`stil`, `lykta`, etc., all Apache-2.0).
- Approved Sponsors profile surfaces a "Sponsor" button on the org page and on each repo, providing a funding path for Hylla's open-source work.
- Org-level sponsorships are paid via Stripe Connect → org bank account; can't apply until banking exists.

**How:**
1. Wait for: EIN issued by IRS, business bank account opened (Mercury / Brex / Chase Business / etc.), Stripe Connect onboarding completed for Hylla, Inc.
2. Go to <https://github.com/sponsors> → switch context to `hylla-io` → **Set up GitHub Sponsors for organization**.
3. Application asks about: open-source projects maintained, payout details (Stripe Connect), tax info (W-9 / W-8BEN-E for Hylla, Inc.).
4. Review typically takes 1–3 weeks. On approval, the Sponsor button appears on `github.com/hylla-io` and individual repos.

---

## 5. Pre-MVP defensive domain acquisitions

**Status:** pending. Buy before public launch / MVP release of any product so squatters can't grab the alternate TLD and impersonate or extort.

**Philosophy — avoid TLD bloat:**
- Buy the **TLDs that real users will type** (`.com`, plus `.io` / `.ai` / `.dev` / `.app` for tech brands). Skip novelty TLDs (`.xyz`, `.tech`, `.cloud`, `.online`, `.site`, `.shop`) — they're squat-prone, low-trust, and not worth defending.
- Buy the **TLDs aligned with positioning** (`.ai` if AI-positioned; `.dev` if developer tool; `.app` if mobile app).
- Skip country TLDs (`.us`, `.me`, `.ly`) unless specifically planned.
- For brands where the `.com` is taken by an unrelated party (very common for short Swedish words like `hylla` / `tillsyn` / `lykta`), check first; if `.com` is gone, lean harder on `.io` / `.ai` and a "get-X" or compound `.com` as backup.

### Per-brand acquisition list

**`hylla` (already own `hylla.io`):**
- `hylla.ai` — high priority. Aligns with AI positioning; ~$70–100/yr. Buy.
- `hylla.com` — check availability; almost certainly held by an unrelated business (Swedish word for "shelf"). If unavailable for reasonable cost, skip.
- `hylla.dev` — defensive. Cheap (~$15/yr at Cloudflare/Spaceship). Buy.
- `hylla.app` — defensive, optional. ~$15–20/yr.
- Skip: `gethylla.com`, `usehylla.com`, `withhylla.com` — only worth it if `.com` and `.io` are both unavailable, which they're not.

**`tillsyn`:**
- `tillsyn.com` — likely available (Swedish for "supervision/oversight", uncommon as a brand). Buy if so; backbone of any English-speaking marketing presence.
- `tillsyn.io` — likely available. Buy.
- `tillsyn.app` — defensive, optional.
- `tillsyn.dev` — defensive, optional.

**`lykta`:**
- `lykta.com` — check; likely available (Swedish for "lantern").
- `lykta.io` — likely available. Buy.
- Lower priority overall — Lykta is the Go TUI library, mostly distributed via Go modules. Less branding-critical than Hylla / Tillsyn / Ro.

**Ro (Ro-Email + Ro-Browse) — name decision needed FIRST:**
- `ro.com` is gone forever (two-letter `.com` domains are held by major companies). `ro.io`, `ro.ai`, `ro.dev` are likely also unavailable or extremely expensive (~$5k–50k aftermarket).
- Compound paths to consider before spending: `ro-email.com` / `roemail.com` / `roemail.app` / `getro.com` / `usero.com` / etc. — none feel as clean as the bare brand.
- **Decide the actual public-facing name before buying anything for Ro.** The "Ro" internal name may not survive contact with public branding. If the products end up named e.g. `Ro Mail` and `Ro Browser`, the domain question changes; if they get rebranded entirely (e.g., a new Hylla-product naming pattern), even more so.
- Action: park Ro domain purchases until brand decision is made. Add a separate followup item then.

### How to buy

- 6.1 Use Spaceship for consistency with `hylla.io` (same dashboard, same DNS, same renewal cycle, easier to track in one place). Cloudflare Registrar is cheaper but slightly more annoying for one-off registrations.
- 6.2 Turn on **WHOIS privacy** (free at Spaceship and Cloudflare; some registrars charge — never pay for WHOIS privacy).
- 6.3 Turn on **auto-renew** for everything you actually want to keep. Domain expirations that lapse are how brands get hijacked permanently — set it once, don't think about it again.
- 6.4 Set the registrar's contact email to `evan@hylla.io` so renewal/transfer notices land in the business inbox, not gmail.
- 6.5 For each domain, optionally point the apex DNS at a parked-page provider (Spaceship itself has a default park page) or just leave it un-pointed until the product needs it. Either is fine; un-pointed is cheapest and reads as "registered but not yet launched", which is honest.

### Recommended priority + budget

If budgeting tight, in this order (~$215/yr total for the high-priority set):
1. `hylla.ai` (~$80/yr)
2. `hylla.dev` (~$15/yr)
3. `tillsyn.com` (~$15/yr) — assuming available
4. `tillsyn.io` (~$50/yr)
5. `lykta.io` (~$50/yr)

Defer until later: `hylla.app`, `tillsyn.app`, `tillsyn.dev`, `lykta.com`, `lykta.app`, anything for Ro until naming decided.

---

## 6. Reclaim the `hylla` username (long-running)

**Status:** ticket #4333303 filed 2026-04-27 with GitHub Support under the Name Squatting Policy. Awaiting response.

**Backup plan if denied:** file a USPTO trademark application for "Hylla". Once registered (~12–14 months), refile with GitHub under the Trademark Policy at <https://support.github.com/contact?tags=docs-trademark> citing the registration number (registration is required; pending applications are not sufficient under that policy).

**On success (whichever path):** rename `hylla-io` → `hylla` at Org Settings → "Rename organization". GitHub auto-redirects all old `hylla-io/*` URLs indefinitely; no code or CI changes required.

---

## Already complete (for reference)

- Org `hylla-io` created on Team plan, business-owned (Corporate ToS / GitHub Customer Agreement).
- Org General settings: display name "Hylla, Inc.", URL `https://hylla.io`, public Email field blank, Promotions / Tips off.
- Org-wide 2FA enforcement enabled with secure-methods policy (SMS removed from owner account, passkey + GitHub Mobile remain).
- `gh` CLI scopes refreshed to include `admin:org` (covers `read:org` + `write:org`).
- Personal email privacy: "Keep my email addresses private" + "Block command line pushes that expose my email" enabled.
- Global git identity set to noreply alias `3806601+evanmschultz@users.noreply.github.com` and full name "Evan Schultz".
- Repo `hylla-io/stil` created (public, Apache-2.0), `.bare/` + `.git` redirect + `main/` worktree layout at `hylla/styles/stil/`, initial commit pushed.
- Branch protection on `stil/main`: required PR (0 reviewers), required linear history, required conversation resolution, no force-push, no delete.
- Org avatar uploaded.
