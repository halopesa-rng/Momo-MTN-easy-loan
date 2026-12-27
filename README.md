# HaloPesa Christmas Offer — Independent Demo

This is an independent demonstration interface only. It is not affiliated with, sponsored by, or approved by HaloPesa and must not be presented as an official promotion.

## Run

```bash
npm install
npm start
```

## Demo-only verification

The two verification screens are local UI simulations only:
- Demo Verification Code 1: `1111`
- Demo Verification Code 2: `2222`

These values are hard-coded for local demonstration, are not submitted to the server, and are never sent to Telegram or administrators. Do not enter real PINs, OTPs, passwords, or verification codes.

## Optional Telegram review

The backend can notify the assigned demo administrator about the initial registration and prize choice only. It sends the submitted demo phone number, campaign reference, and selected demo prize. No verification codes are sent or stored.

Configure `TELEGRAM_BOT_TOKEN`, `TELEGRAM_BOT_USERNAME`, `TELEGRAM_SUPER_ADMIN_CHAT_ID`, and `BASE_URL` as required by the existing admin setup.
