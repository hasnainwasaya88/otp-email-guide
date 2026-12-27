# OTP Email Guide: getting the "Copy code" button

How to build one-time-code emails that give Gmail the best chance of showing its **Copy code** button, and that are still easy to copy from when it doesn't.

Last checked: 27 December 2026

## 1. What is and isn't possible

- **Gmail draws the button, not you.** It reads the email, decides there is a code in it, and adds the button.
- **There is no markup to switch it on.** Gmail's documented email markup (Schema.org / JSON-LD) has no type for OTPs. [S1, S3]
- **You can't build your own.** Email clients don't run JavaScript, so a `<button>` in your HTML can't write to the clipboard.
- **It is not guaranteed.** One developer in the Google thread follows most of the advice, with SPF, DKIM and DMARC passing, and still gets no button. [S1]
- **Expect it in the mobile apps first.** It was reported in Gmail for Android `2026.09.07.x` and iOS `6.0.260907`, not on the web. [S6] A separate web-only test on 26 December 2026 also saw no button. [S7]

So: follow the format below, test it on a phone, and make sure the code is easy to select by hand.

## 2. Format rules

Evidence levels:

- **Expert**: a Google Product Expert's advice in the Gmail Community. These are knowledgeable volunteers; this is not official Google documentation.
- **Reported**: advice from other senders or publications.
- **Precaution**: our choice, to remove a possible cause of failure.

| # | Rule | Evidence |
|---|---|---|
| 1 | Say "verification code", "security code", "one-time password" or "OTP" in the subject **and** the opening line | Expert [S1] |
| 2 | Put the code alone on its own line, in its own `<p>`, `<div>` or `<td>` | Expert [S1] |
| 3 | Use 4 to 8 unbroken digits: `482913`, never `482 913` or `482-913`. This guide uses 6 | Expert [S1] |
| 4 | Send `multipart/alternative`, with the same label and code in the plain-text part | Expert [S1] |
| 5 | Pass SPF, DKIM and DMARC, and always send from the same address | Expert [S1] |
| 6 | Use live text, not an image, and don't put each digit in its own cell or `<span>` | Reported [S6] |
| 7 | Keep other numbers away: phone, order, licence, postal address | Reported [S6] |
| 8 | Show the code once per part, with no hidden preview-text copy | Reported [S7] |
| 9 | Write the expiry in words ("ten minutes") so the code is the only number | Precaution |
| 10 | Turn off click and open tracking for this email | Precaution |
| 11 | Avoid `letter-spacing` until the button works, then add it back if you want it | Precaution |

### Where the sources disagree

- **Grouping digits.** Mailfloss suggests `123 456` for readability. [S2] Don't: it conflicts with rule 3, and the space gets copied too. [S7]
- **Code in the subject.** Some senders include it; Martech Zone advises against it. [S6] This guide leaves it out, because subjects show on lock screens.
- **Code in hidden preview text.** Some senders add it, others warn against it. This guide leaves it out.
- **Countdown timers.** Mailfloss suggests them. [S2] They add extra digits or images, so this guide doesn't use one.

## 3. The template

Replace `Acme`, `482913` and the addresses.

### Headers

```text
From: Acme <login@auth.example.com>
To: user@example.org
Subject: Your Acme verification code
MIME-Version: 1.0
Content-Type: multipart/alternative; boundary="..."
```

Use a plain brand name in `From`, not "Partner via Acme". Your mail library adds `Date` and `Message-ID`.

### Plain-text part

```text
Your Acme verification code is:

482913

Enter this code on the Acme sign-in page. It expires in ten minutes.

Never share this code. Acme staff will never ask for it.

If you didn't request it, you can ignore this email.
```

### HTML part

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width">
<title>Your Acme verification code</title>
</head>
<body style="margin:0;padding:24px;font-family:Arial,sans-serif;">
<table role="presentation" align="center" width="100%" style="max-width:480px;">
<tr><td style="font-size:16px;line-height:24px;">
<p style="margin:0 0 16px;">Your Acme verification code is:</p>
<p style="margin:0 0 16px;font-size:32px;line-height:40px;font-weight:bold;">482913</p>
<p style="margin:0 0 16px;">Enter this code on the Acme sign-in page. It expires in ten minutes.</p>
<p style="margin:0 0 16px;">Never share this code. Acme staff will never ask for it.</p>
<p style="margin:0;">If you didn't request it, you can ignore this email.</p>
</td></tr>
</table>
</body>
</html>
```

The label is deliberately the first thing in the body. If you add a logo, put it below the message or use an image whose `alt` text has no digits.

## 4. Working code (Node.js)

Save as `otp-email.js` and run `npm install nodemailer`. The HTML and text are built together so they can't drift apart, and `checkOtpEmail` stops a later edit from breaking the format.

```js
const { randomInt, createHmac, timingSafeEqual } = require("node:crypto");
const nodemailer = require("nodemailer");

const escapeHtml = (s) =>
  s.replace(/[&<>"']/g, (c) => `&#${c.charCodeAt(0)};`);

// Cryptographically secure; keeps leading zeros.
const generateOtp = () => String(randomInt(0, 1_000_000)).padStart(6, "0");

// Store this value, never the code itself.
const hashOtp = (code, challengeId, secret) =>
  createHmac("sha256", secret).update(`${challengeId}:${code}`).digest("hex");

function otpMatches(input, storedHash, challengeId, secret) {
  const a = Buffer.from(hashOtp(input, challengeId, secret), "hex");
  const b = Buffer.from(storedHash, "hex");
  return a.length === b.length && timingSafeEqual(a, b);
}

function buildOtpEmail({ brand, code }) {
  const subject = `Your ${brand} verification code`;
  const label = `Your ${brand} verification code is:`;
  const notes = [
    `Enter this code on the ${brand} sign-in page. It expires in ten minutes.`,
    `Never share this code. ${brand} staff will never ask for it.`,
    "If you didn't request it, you can ignore this email.",
  ];
  const p = (text, style = "") =>
    `<p style="margin:0 0 16px;${style}">${escapeHtml(text)}</p>`;

  const text = [label, code, ...notes].join("\n\n") + "\n";
  const html = [
    "<!doctype html>",
    '<html lang="en"><head><meta charset="utf-8">',
    '<meta name="viewport" content="width=device-width">',
    `<title>${escapeHtml(subject)}</title></head>`,
    '<body style="margin:0;padding:24px;font-family:Arial,sans-serif;">',
    '<table role="presentation" align="center" width="100%" style="max-width:480px;">',
    '<tr><td style="font-size:16px;line-height:24px;">',
    p(label),
    p(code, "font-size:32px;line-height:40px;font-weight:bold;"),
    ...notes.map((n) => p(n)),
    "</td></tr></table></body></html>",
  ].join("\n");

  return { subject, text, html };
}

// Throws if an edit breaks the format rules.
function checkOtpEmail({ subject, text, html }, code) {
  const visible = html
    .replace(/<head>[\s\S]*?<\/head>/i, "")
    .replace(/<[^>]+>/g, "\n")
    .replace(/&#\d+;/g, "");
  if (!/^\d{4,8}$/.test(code)) throw new Error("Code must be 4-8 digits");
  if (!/verification code/i.test(subject)) throw new Error("Subject needs keyword");
  for (const [name, body] of [["text", text], ["html", visible]]) {
    const numbers = body.match(/\d+/g) || [];
    if (numbers.length !== 1 || numbers[0] !== code)
      throw new Error(`${name}: the code must be the only number`);
    if (!body.split("\n").some((line) => line.trim() === code))
      throw new Error(`${name}: the code must be alone on its line`);
  }
}

async function sendOtpEmail(transport, { from, to, brand, code }) {
  const email = buildOtpEmail({ brand, code });
  checkOtpEmail(email, code);
  return transport.sendMail({ from, to, ...email });
}

module.exports = {
  generateOtp, hashOtp, otpMatches, buildOtpEmail, checkOtpEmail, sendOtpEmail,
};

// Example: SMTP_URL=smtps://user:pass@host node otp-email.js you@gmail.com
if (require.main === module) {
  sendOtpEmail(nodemailer.createTransport(process.env.SMTP_URL), {
    from: "Acme <login@auth.example.com>",
    to: process.argv[2],
    brand: "Acme",
    code: generateOtp(),
  }).then((r) => console.log("Sent", r.messageId));
}
```

If your brand name contains a number, `checkOtpEmail` will reject it. Loosen that check, and expect the extra number to be a possible cause if the button doesn't appear.

### The input on your website

```html
<input type="text" name="otp" inputmode="numeric"
       autocomplete="one-time-code" maxlength="6" required>
```

`autocomplete="one-time-code"` lets Safari fill in codes that arrive in Apple Mail. [S6] On the server, strip spaces from what the user pastes before checking it.

## 5. Security rules

NIST SP 800-63B-4 is a US government standard. It may not bind you, but it is a sound baseline.

**Check your use case first.** NIST says email **shall not** be used for out-of-band authentication, meaning as a login factor. [S4]

| Use | NIST position |
|---|---|
| Confirming someone owns an email address | Not covered by the ban |
| Account recovery code | Not covered by the ban; valid for up to 24 hours by email |
| Login or 2FA code | Not allowed. Prefer passkeys or an authenticator app |

Many products still email login codes. If you do, treat it as a known weakness and don't claim NIST compliance.

| Setting | Use | Basis |
|---|---|---|
| Length | 6 digits | NIST minimum for out-of-band and recovery codes |
| Generation | Secure random generator, never `Math.random()` | NIST asks for an approved random bit generator |
| Expiry | 10 minutes | NIST limit for out-of-band codes |
| Uses | Once, then invalidate | NIST rule for out-of-band codes |
| Wrong guesses | 5 per code | Our choice; NIST's general ceiling is 100 in a row per authenticator |
| Requesting a new code | Must **not** reset the failed-guess count | NIST |
| Resends | One per minute, with an hourly cap per account and IP | Our choice |
| Storage | HMAC of the code, never the code | Our choice |

Also:

- Mark the code as used in the same database operation that checks it, so two requests can't both succeed.
- Give the same response whether or not the account exists.
- Keep codes out of logs and URLs.

## 6. Message format and delivery

RFC 5322 basics [S5], which a good mail library handles for you:

- Exactly one `Date` and one `From` header are required.
- Each message should have a globally unique `Message-ID`.
- Lines end in CRLF. They must not exceed 998 characters and should stay within 78.
- The base format is ASCII only. MIME handles HTML, UTF-8 and multipart.

Delivery checklist:

- [ ] SPF and DKIM pass, and at least one aligns with the `From` domain
- [ ] DMARC record published
- [ ] Codes sent from a dedicated subdomain, separate from marketing
- [ ] The same `From` name and address every time
- [ ] Click and open tracking off
- [ ] Sent immediately, not through a slow bulk queue

## 7. Testing

1. Send to a real Gmail account and open it in the **Gmail mobile app**, fully updated.
2. In Gmail on the web, choose **⋮ > Show original**. Confirm SPF, DKIM and DMARC say PASS and both `text/plain` and `text/html` are there.
3. Check that Gmail's smart features are on. They are reported as required for Gmail's related summary card, and off by default in the UK, EEA, Switzerland and Japan. [S6] Whether Copy code needs them too is unconfirmed.
4. Double-tap the code and paste it. You should get only the digits.
5. Try a second Gmail account, since behaviour may differ between accounts.

### If the button doesn't appear

First check that the same phone shows the button for another company's code email. If it doesn't, the cause is the app or account, not your template.

If it does, change **one thing at a time**, sending a fresh code each time:

1. Send the bare template from section 3, with no logo, footer or tracking.
2. Change the wording to "one-time password (OTP)".
3. Simplify the `From` name to your brand alone.
4. Put your real design back piece by piece until the button disappears.

The developer in the Google thread who gets no button had several things this guide avoids: "login code" wording, a "Partner via Brand" sender name, hidden preview text with zero-width characters, numbers in the footer, and tracking. [S1] None has been confirmed as the cause, so treat them as the first things to rule out.

## Sources

- **[S1]** [Gmail Community: formatting OTP emails for "Copy code"](https://support.google.com/mail/thread/478199784/guidelines-for-formatting-otp-emails-to-trigger-gmail-s-copy-code-button?hl=en): Product Expert reply, 30 Nov 2026; follow-up, 4 Dec 2026
- **[S2]** [Mailfloss: email verification examples](https://mailfloss.com/email-verification-examples-11-templates-for-2025/)
- **[S3]** [Google: Gmail email markup overview](https://developers.google.com/workspace/gmail/markup/overview)
- **[S4]** [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/), mainly [SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html) sections 3.1.3, 3.2.2 and 4.2.1.2
- **[S5]** [RFC 5322: Internet Message Format](https://datatracker.ietf.org/doc/html/rfc5322) sections 2.1 and 3.6
- **[S6]** [Martech Zone: inbox cards and one-time codes](https://martech.zone/email-inbox-cards/)
- **[S7]** [AgentiSend: formatting a verification code email](https://agentisend.com/how-do-i-format-a-verification-code-email) (vendor's own test, one mailbox, web only)
