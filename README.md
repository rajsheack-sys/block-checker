# Block Checker

Installable PWA (Tamil UI) that helps estimate, from signs, whether someone may have blocked you.

## Honest limitation

No app or website can directly read another person's phone block list. The result is only an estimate from signs (call behaviour, SMS delivery, WhatsApp ticks/profile visibility/group-add), not a certain answer.

## Features

- Enter a phone number — stored only in the browser's local storage, never sent anywhere.
- Checklist of phone-call signs and WhatsApp signs.
- Likelihood percentage with a Tamil explanation and respectful next steps.
- Optional manual buttons: one normal test call (`tel:`) and open WhatsApp chat (`wa.me`).
- No repeated calling, no attack/spam feature, no automated calls or messages.

## Run locally

Serve this folder over HTTP(S), e.g. `python3 -m http.server`, then open it in a mobile browser and use “Install app / Add to Home screen”.
