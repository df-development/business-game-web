# Business Game – web pages

Web pages of the game Business Game, built like `animal-keeper-web` (Jekyll for GitHub Pages, no build step of our own).
**Not published yet.** The repository is private and GitHub Pages is off. The legal texts are drafts, not legal advice.

| File | Address | Used for |
| --- | --- | --- |
| `index.md` | `/` | Start page |
| `support.md` | `/support/` | App Store support URL |
| `datenschutz.md` | `/datenschutz/` | Privacy policy: App Store Connect, link in the app |
| `nutzungsbedingungen.md` | `/nutzungsbedingungen/` | Terms of use |

The name of the game is set once, in `_config.yml`. When a legal text changes, update the date in **both** languages.
The legal notice (Impressum) is the one on df-development.de, as for Animal Keeper.

## Before publishing

- [ ] Fill in everything marked `<mark>`: minimum age, email provider. Then remove the draft marks. `grep -rn "<mark>" *.md`
- [ ] Have the purchase and withdrawal rules in the terms checked by a lawyer
- [ ] Confirm the final name of the game
- [ ] Check that the texts still match the game (see below)
- [ ] Make the repository public (or use a paid GitHub plan), then Settings → Pages → branch `main`
- [ ] Domain, for example `businessgame.df-development.de`: DNS entry and `CNAME` file

## When the game changes, change the texts

The texts assume: saves only on the device, no account, no server, boosters sold through Apple's in-app purchase without
a third-party purchase service, and a stock exchange with fictional shares and game money. Purchases and stock exchange were
still being built when this was written (25 December 2026), so compare the texts with the finished game.

| Change in the game | Texts |
| --- | --- |
| A purchase service such as RevenueCat, or checking receipts on a server | Privacy: provider as recipient, purchase data |
| Over-the-air updates (`expo-updates` is installed, but has no update address yet) | Privacy: Expo as recipient, as in `animal-keeper-web` |
| Accounts, cloud saves or a server | Privacy: account data, provider, storage period, deletion. Terms: account |
| Android release | Privacy: Google as recipient. Terms and support: purchases and refunds through Google Play |
| Analytics, crash reporting or ads | Privacy: provider and legal basis, consent |
