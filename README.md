# C-Level – web pages

Web pages of the game C-Level (repository `business-game`), built like `animal-keeper-web` (Jekyll for GitHub Pages, no build step of our own).
Pushing to `main` publishes once GitHub Pages is on. The app and the App Store link to these addresses, so do not rename them.
This repository is meant to be public: no secrets, no drafts.

| File | Address | Used for |
| --- | --- | --- |
| `index.md` | `/` | Start page |
| `support.md` | `/support/` | App Store support URL |
| `datenschutz.md` | `/datenschutz/` | Privacy policy: App Store Connect, link in the app |
| `nutzungsbedingungen.md` | `/nutzungsbedingungen/` | Terms of use |

The name of the game is set once, in `_config.yml`. When a legal text changes, update the date in **both** languages.
The legal notice (Impressum) is the one on df-development.de, as for Animal Keeper.

## Publishing

GitHub Pages: Settings → Pages → *Deploy from a branch* → `main`, `/ (root)`. The address `c-level.df-development.de` comes from
the file `CNAME` and needs a DNS entry: `CNAME`, name `c-level`, target `df-development.github.io`.
Every page has German first and English below, under `#english`, for example `/datenschutz/#english`.

## When the game changes, change the texts

The texts assume: saves only on the device, no account, no server, boosters and the one-time unlock for several companies sold
through Apple's in-app purchase without a third-party purchase service, and a stock exchange with fictional shares and game money. Last compared with the game on
26 December 2026 (`business-game`, commit `591b82e`).

| Change in the game | Texts |
| --- | --- |
| A purchase service such as RevenueCat, or checking receipts on a server | Privacy: provider as recipient, purchase data |
| Over-the-air updates (`expo-updates` is installed, but has no update address yet) | Privacy: Expo as recipient, as in `animal-keeper-web` |
| Accounts, cloud saves or a server | Privacy: account data, provider, storage period, deletion. Terms: account |
| Android release | Privacy: Google as recipient. Terms and support: purchases and refunds through Google Play |
| Analytics, crash reporting or ads | Privacy: provider and legal basis, consent |
