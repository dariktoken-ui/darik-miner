# DARIK Miner — Stage 2

## Current stage
Stage 2 adds the Telegram Mini App SDK bootstrap and TON Connect UI integration to
the existing hosted front-end. The app calls Telegram WebApp `ready()` and
`expand()`, reads the Telegram user from `initDataUnsafe` for display only,
and retains the raw `initData` in memory for the server-authentication work
planned in Stage 3.

TON Connect UI is loaded from the pinned CDN version
`@tonconnect/ui@5.0.4`. The manifest is hosted at:

https://dariktoken-ui.github.io/darik-miner/tonconnect-manifest.json

## Important security status
- Telegram `initData` is **not yet validated server-side**. Do not treat the
  displayed Telegram ID or client state as trusted authentication.
- Wallet connection only identifies the connected wallet in the client. It
  does not verify ownership of DRK assets or authorize payments.
- No GRAM/DRK transaction is initiated in this stage.
- Mining, balances, tasks, referrals, captcha and withdrawal history remain
  prototype/local-browser data. They are not real balances or server records.
- Do not use this prototype with real funds.

## Hosting
The existing app URL and manifest URL are preserved so the current bot's
existing Mini App URL does not need to change if it already points to this
GitHub Pages site:

https://dariktoken-ui.github.io/darik-miner/

The GitHub repository has been updated on `main`. GitHub Pages publication
and the Telegram bot's menu-button binding must still be confirmed from the
live deployment and bot configuration.

## Stage plan
1. Project structure + same UI ported
2. Telegram + TON Connect (current)
3. Supabase + server-side mining and claim
4. Tasks, captcha, referrals
5. Payments and manual withdrawal requests
6. Polish, performance and security review
