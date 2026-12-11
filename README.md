# MuseAi Authenticator

![MuseAi-Authenticator](assets/hero.svg)

Your own authenticator app, built by Git-FED. A black, dark-mode page that works like Google Authenticator: add an account from any site that turns on two-factor authentication, and it shows the 6-digit code that site asks for at sign-in. The code changes every 30 seconds.

## How to use it

1. On the site turning on 2FA, choose "enter a setup key" if it offers one, and copy that key. Or keep the QR code on screen.
2. Open the app, tap **Add account**, name it (like CircleCI), and paste the setup key. You can also paste a full `otpauth://` link and the name, issuer, and key fill in on their own.
3. Tap **Scan QR code** to scan the site's QR code with your camera, where your browser supports it. Manual key entry always works.
4. Tap any code to copy it, then paste it into the site.

## Security: your keys never leave your device

This is the whole point of the app, and the rule it is built on:

- Your setup keys are stored **only in your browser's local storage, on your device**.
- **Nothing is ever sent to any backend.** The Space backend stores nothing. There is no sync, no account, no server copy.
- Codes are generated **fully client-side in JavaScript**, offline, using TOTP (RFC 6238): SHA-1, 6 digits, 30-second period.
- If a secret lived in any backend, anyone who could read that backend could generate your login codes and your 2FA would be worthless. That is why there is no backend here at all.

Keep your device locked. Anyone with your unlocked device and this page open can see your codes. Deleting an account in the app removes its key from the device for good.

## Files

- `index.html` — the whole app in one file: page, styles, and the TOTP generator. Open it in any modern browser and it works, no server needed.

## Verified

The TOTP generator passes the RFC 6238 test vectors for the test secret `GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ` (6-digit):

| Unix time | Code |
|---|---|
| 59 | 287082 |
| 1111111109 | 081804 |
| 1234567890 | 005924 |
| 2000000000 | 279037 |

## License

MIT
