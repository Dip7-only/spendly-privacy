# SPENDLY Privacy Policy — review checklist before publishing

Files in this package:

| File | What it is |
|---|---|
| `index.html` | The Privacy Policy page. This is the URL you give to app stores. |
| `terms.html` | A short Terms & Conditions page, so the footer link works. Needs legal review. |
| `REVIEW-CHECKLIST.md` | This file. **Do not upload it** — it is for you only. |

Open `index.html` in a browser to read the whole thing.

**Policy version 4.0** · App version 5.0.0 · Last updated 30 November 2026.

---

## 1. Already filled in from your answers

- Publisher: **DINX**, individual developer under a brand name; no registered company claimed (Section 1).
- Support email: **spendlybydinx@gmail.com** (Sections 1, 10, 14).
- Grievance Officer, DINX — same email (Sections 10 and 14, as DPDP Rules 2025 Rule 9 requires).
- Postal address: **not published**, per your instruction. If a store insists on one, add it back in Section 14.
- App lock: PIN lock and fingerprint unlock described; face unlock stated as not supported (Section 4.2).
- Support email retention: **12 months after the issue is resolved** (Section 8).
- Response times: acknowledge in **7 calendar days**, resolve in **30 calendar days** (Sections 9 and 14).
- Hosting: **GitHub Pages** named in Section 11.

## 2. Still open — 8 items (each is an amber TO DO note in the page)

These are written as claims in the policy. Verify each against the actual v5.0.0 build; if a claim is
not true, correct the text rather than leaving it.

- [ ] **Section 2.2 / 6 — crash reporting and analytics.** Check `build.gradle` / `libs.versions.toml`
      for Firebase Crashlytics, Google Analytics, ad SDKs, push, payments, receipt scanning. Add a
      row to the Section 6 table for each one you find, with a link to its privacy policy.
- [ ] **Section 2.3 — permissions.** Open the installed app's *Settings → Apps → SPENDLY →
      Permissions* and reconcile with the table. Add anything declared, delete rows that are not.
      Then confirm the sentence "SPENDLY does not request access to your contacts, SMS or call logs,
      your precise location, your microphone, or your advertising ID."
- [ ] **Section 4.1 — storage.** The policy states records never leave the device. If v5.0.0 has
      account sign-in, cloud backup or sync, Sections 4, 6 and 7 must be rewritten to name the
      provider, the data sent and the storage region.
- [ ] **Section 4.2 — protection.** Confirm PIN lock and fingerprint unlock are actually implemented
      (not just planned), and state whether the local database is encrypted at rest (SQLCipher).
- [ ] **Section 4.3 — Android Auto Backup.** Check `android:allowBackup` in `AndroidManifest.xml`.
      If backups are allowed, say so plainly: the app's data may be included in the user's Google
      account backup, under Google's terms.
- [ ] **Section 5.4 — export.** List the formats actually offered (CSV, PDF, JSON, Excel) and the
      menu path to reach the export screen.
- [ ] **Section 9.1 — delete all data.** Give the exact in-app route, e.g. *Settings → Data &
      Backup → Delete all data*, and say what it clears.
- [ ] **Section 2.2 / 6 (repeat of the first item)** — delete the note once the table is complete.

## 3. Remove the draft markers

- [ ] Delete the notice strip at the top of `index.html` (search for `id="draftbar"`, remove that
      whole `<div>`).
- [ ] Delete the same strip in `terms.html`.
- [ ] Delete every remaining TO DO note (search for `class="todo"` — each is a `<div class="todo">…
      </div>`; delete the whole div).
- [ ] Have `terms.html` reviewed by a lawyer, or replace it with your own terms.

## 4. Publish on GitHub Pages

1. Create a public repository, e.g. `spendly-privacy`.
2. Add `index.html` and `terms.html` to the root of the repository.
3. In the repository, open **Settings → Pages**, set *Source* to **Deploy from a branch**, branch
   `main`, folder `/ (root)`, and save.
4. After a minute the site is live at `https://<username>.github.io/<repo>/` — that is the URL you
   paste into the store. The policy URL is the same address with `/index.html` (either form works).
5. Open it in a private/incognito window on your phone to confirm it loads without a login, then
   check the section chips, the menu button and the back-to-top button.
6. If you publish somewhere other than GitHub Pages, change the one sentence in Section 11 that
   names the host.

## 5. Indus Appstore dashboard

1. Sign in at the Indus Appstore Developer Platform (`developer.indusappstore.com`).
2. Open your app from the dashboard, or use **List New App** if it is not listed yet.
3. Go to the app details / store listing section and find the **Privacy Policy** field (it sits with
   the app metadata — description, screenshots, category, age rating).
4. Paste the full URL, including `https://`, with no trailing text or spaces.
5. Save as draft, or **Submit App** if the rest of the listing is complete. If the app is already
   live, save and the change goes through review.

Indus review requires that the app "has a clear privacy policy", and the URL must open without a
login and describe what the app actually does — which is why Section 2 above matters.
