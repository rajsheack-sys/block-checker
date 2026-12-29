# Block Checker

Installable PWA (English UI) with smart on-device AI-style analysis to estimate, from signs, whether someone may have blocked you. No external API is used and no data is sent anywhere.

## Honest limitation

No app or website can directly read another person's phone block list. The result is only an estimate from signs, not a certain answer.

## Features

- Weighted sign scoring across phone-call pattern and WhatsApp pattern, including evidence against blocking.
- Cross-check with another number / another WhatsApp account.
- Timeline inputs: when signs started, how many days, sudden or gradual change, and consistency.
- Agreement bonus when independent call and WhatsApp patterns point the same way.
- Result shown clearly as “Blocked: Yes” or “Blocked: No”, with block likelihood percentage and confidence level (Low / Medium / High).
- Pattern explanations for call, WhatsApp, cross-check, and timeline.
- Smart summary report in English, with a copy button.
- Phone number stored only in local storage, never sent anywhere.
- Optional manual buttons: one normal test call (`tel:`) and open WhatsApp chat (`wa.me`).
- No repeated calling, no attack/spam feature, no automated calls or messages.

## Run locally

Serve this folder over HTTP(S), e.g. `python3 -m http.server`, then open it in a mobile browser and use “Install app / Add to Home screen”.
