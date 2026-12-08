# Email signature: iFlowScope + CoreScope

Recommended: **two-products/** (two clickable cards side by side, each linking to its own store page).
Alternative: **single-banner/** (one 600×100 iFlowScope banner only).

| File | What it is |
|---|---|
| `two-products/iflowscope-signature-card-580x180@2x.png` | iFlowScope card, retina (shown at 290×90), 10 KB |
| `two-products/corescope-signature-card-580x180@2x.png` | CoreScope card, retina (shown at 290×90), 10 KB |
| `two-products/*-290x90.png` | 1x versions, if you prefer to host those |
| `two-products/signature.html` | Ready-to-paste signature (Gmail, Outlook) |
| `two-products/signature-plain-text.txt` | Plain-text version for clients that block HTML |
| `two-products/signature-preview.png` | How it looks |

Store links (all carry `utm_source=email_signature&utm_medium=email`, with `utm_campaign=iflowscope` or `corescope` and `utm_content=text` or `card`):
- iFlowScope: https://chromewebstore.google.com/detail/gikhoghjkjijpnoiadappkfoahliaaei
- CoreScope: https://chromewebstore.google.com/detail/dppgfplhfagjljkggcfjgoaccefncgpj

## 1. Host the images (once)

Images must be online, or they arrive as attachments. The HTML already points at:

`https://raw.githubusercontent.com/smavachee/emailsign/main/<file>.png`

1. On GitHub, create a new repository `smavachee/emailsign`. It must be **Public**, or the images won't show for recipients. Tick "Add a README" so the `main` branch exists.
2. Click **Add file → Upload files** and drop in the two `@2x` PNGs from `two-products/` (plus `iflowscope-signature-banner-1200x200@2x.png` if you use the single banner). Keep the file names exactly as they are and put them at the top level of the repo, not in a folder. Commit to `main`.
3. Check one loads in a browser: https://raw.githubusercontent.com/smavachee/emailsign/main/iflowscope-signature-card-580x180@2x.png

If you host elsewhere, find-and-replace that URL prefix in `signature.html`.

## 2. Edit your details

Open `signature.html` and change the role, company, phone and LinkedIn URL lines.

## 3. Install in Gmail (web)

1. Open `signature.html` in Chrome (double-click the file), select everything on the page (Ctrl/Cmd+A), copy.
2. Gmail → ⚙ Settings → See all settings → General → Signature → Create new.
3. Paste into the signature box. Under "Signature defaults", pick it for new emails and replies.
4. Scroll down, click **Save Changes**. Send yourself a test email.

## 4. Install in Outlook

**New Outlook / Outlook on the web:** Settings → Account → Signatures → New signature → paste (copied as in Gmail step 1) → pick it as default → Save.

**Classic Outlook for Windows:** File → Options → Mail → Signatures → New → paste into the editor → set defaults → OK.
Images look blurry or wrong size? Right-click each image → Size and Position → set width 290 (two-products) or 600 (single-banner), lock aspect ratio.

**Outlook for Mac:** Outlook → Settings → Signatures → + → paste → set defaults.

## 5. Mobile (Gmail and Outlook apps)

Mobile apps only support plain text signatures. Paste the lines from `signature-plain-text.txt`.

## Tips

- Check clicks in each listing's Chrome Web Store developer dashboard (Analytics → traffic sources) and in Google Analytics if linked.
- Every few weeks you can add one extra text link (latest SCN blog or YouTube promo) under the "Creator of" line. Keep to two images.
