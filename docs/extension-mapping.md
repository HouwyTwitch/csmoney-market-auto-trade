# Extension → Python mapping

This document maps the bundled **CS.Money Chrome extension v5.0.0**
(`CS-Money-Chrome.zip`) to this Python tool. It is the reference used when
reverse-engineering the extension's behaviour, and it explains where the Python
implementation deliberately does more than the extension.

The extension bundle is minified. The relevant sources are:

| File | Role |
|---|---|
| `static/js/serviceWorker.js` | Background worker — alarms, session sync |
| `static/js/getSteamCookies-Bh_0hS3Z.js` | Shared chunk — API client, endpoints, crypto, cookie/token helpers |
| `static/js/index-DP5MFq3h.js` | Popup React app — manual trade-creation UI |
| `static/js/createExtensionIdentifier.js` | Content script — injects a marker `<div>` on cs.money pages |
| `manifest.json` | MV3 manifest, `version: 5.0.0` |

## Two execution contexts

The extension splits work across two contexts. This tool merges both into one
headless process.

### 1. Background service worker (always running)

Three MV3 alarms (`serviceWorker.js`):

| Alarm | Interval | Handler | What it does |
|---|---|---|---|
| `NOTIFICATION` | 1 min | `Se` | `getNotifications` → desktop notifications; refresh the badge offer count |
| `CHECK_ACTIVE_OFFERS` | 6 min | `Le` | `getActiveOffers` → **session re-sync only** (see below) |
| `CHECK_STEAM_SESSION` | 1 min | `Te` | Validate the browser's `steamLoginSecure`; open a hidden Steam login tab to refresh it when stale |

Crucially, the background worker **does not create Steam trade offers and does
not confirm them.** Its only trade-related job is keeping CS.Money supplied with
a fresh, encrypted Steam web session (`steamLoginSecure` + `sessionid`) so that
CS.Money's backend can act on the seller's behalf.

`checkActiveOffers` (`Le`) logic:

1. Read the Steam cookies; extract and validate the access token.
2. `getActiveOffers`.
3. If `historyOutdate` → `sendSteamSession`.
4. Otherwise, for `SELL` offers that already have a `steamOfferId`, build
   `{steamOfferId: tradeOfferStatus}`, fetch the account's sent trade offers via
   `IEconService/GetTradeOffers/v1/`, and if any CS.Money status diverges from
   Steam's `trade_offer_state` → `sendSteamSession`.

### 2. Popup UI (only while open)

When the seller opens the popup, a redux-saga `sendOfferToSteam` (`index-…js`)
performs the client-side trade creation:

1. `createTradeOfferDraft({activeOfferId})` — `POST /3.0/market/offers/tradeoffer`
2. `convertToSteamAssets(offer.assets)`
3. `steam.sendTradeOffer({steamId32, steamId64, token, sessionId, assets, message})`
   — `POST steamcommunity.com/tradeoffer/new/send`
4. `sendTradeOfferId({activeOfferId, tradeOfferId})` — internally fetches a
   security key, encrypts the session, then `PATCH /4.0/market/offers/tradeoffer`
   with `{offerId, tradeOfferId, sessionId, sessionData, correlationId}`
5. On error → `deleteTradeOfferDraft({offerId})` — `DELETE /3.0/market/offers/tradeoffer`

The popup never confirms the trade via the mobile authenticator — CS.Money's
backend holds the confirmation secrets and confirms server-side.

## How this tool differs

This tool is **headless and standalone**: there is no browser holding a Steam
session and no popup a human opens. It therefore combines both contexts and adds
what the extension delegated to the browser / CS.Money backend:

| Concern | Extension | This tool |
|---|---|---|
| Steam login | Relies on the browser's existing session | Logs in directly via `aiosteampy` (needs `steam_shared_secret`) |
| Send trade offer | Popup, on click | Automatic, for every `CREATING` `SELL` offer |
| Confirm trade offer | CS.Money backend (has the maFile) | Confirms itself via mobile authenticator (needs `steam_identity_secret`) |
| Session re-sync | Background worker | Same logic (`reconcile_trade_status`) |
| Keep Steam session fresh | Hidden login tab | Refresh token restore + `refresh_access_token()` |

## Endpoint reference

CS.Money market API (`de` map in `getSteamCookies-…js`), relative to
`https://cs.money`. Full URL = `serverVersion + path`.

| Extension method | Method | Path | Python |
|---|---|---|---|
| `getNotifications` | GET | `/1.0/market/notifications` | `CsMoneyClient.get_notifications` |
| `getActiveOffers` | GET | `/3.0/market/active-offers` | `CsMoneyClient.get_active_offers` |
| `readOffer` | POST | `/1.0/market/active-offers/mark-read` | `mark_notifications_viewed` (mark-viewed variant) |
| `cancelOffer` | DELETE | `/1.0/market/active-offers/{offer_id}` | — |
| `createDraft` | POST | `/3.0/market/offers/tradeoffer` — `{activeOfferId}` | `initiate_trade_offer` |
| `deleteDraft` | DELETE | `/3.0/market/offers/tradeoffer` — `{offerId}` | `delete_trade_offer_draft` |
| `sendTradeOfferId` | PATCH | `/4.0/market/offers/tradeoffer` — `{offerId, tradeOfferId, sessionId, sessionData, correlationId}` | `report_trade_offer` |
| `sendSession` | POST | `/4.0/market/offers/session` — `{sessionId, sessionData, correlationId}` | `send_session` |
| `getSecurityKey` | POST | `/1.0/market/secure/key` | `get_security_key` |

Steam Web API (`nt` map), relative to `https://api.steampowered.com`:

| Extension method | Method | Path | Python |
|---|---|---|---|
| `sendTradeOffer` | POST | `steamcommunity.com/tradeoffer/new/send` | `send_steam_trade_offer` |
| `getTradeOffers` | GET | `/IEconService/GetTradeOffers/v1/` | `get_sent_trade_offers` |

Market requests carry the headers `X-Client-App: CS.Money extension` and
`X-Clent-Version: <APP_VERSION>` (note the upstream typo in `Clent`).
`APP_VERSION` is `5.0.0` in this bundle — see `EXTENSION_VERSION` in
`src/config.py`.

## Data shapes worth knowing

- **`getActiveOffers`** returns offers with `sellOrders[]`, each
  `{id, appId, asset: {id, names: {full, short}, ...}, pricing, ...}`. The popup
  transforms these into an internal `assets[]` model of `{id, assetId, appId,
  ...}`; this tool reads the raw `sellOrders[].asset.id` directly.
- **`buyer.token`** is a full trade URL
  (`https://steamcommunity.com/tradeoffer/new/?partner=…&token=…`). The extension
  extracts the `token` query param (`getQueryParam(buyer.token, "token")`); this
  tool does the same via `urlparse` + `parse_qs`.
- **Steam trade `partner`** field uses the 64-bit `steamId64`; the `Referer`
  header uses the 32-bit account id (`steamId64 & 0xFFFFFFFF`).
- **`json_tradeoffer.version`** is hardcoded to `2` by the extension, regardless
  of item count.
- **`convertToSteamAssets`** emits
  `{appid, contextid: "2", amount: 1, assetid, classid: "", instanceid: ""}`.

## Session encryption

`sendSteamSession` / `sendTradeOfferId` push the Steam web session to CS.Money
encrypted with an ephemeral RSA key:

1. `getSecurityKey` → `{publicKey, correlationId}`; `publicKey` is a base64 blob
   wrapping a PEM (`-----BEGIN RSA PUBLIC KEY-----`), RSA-6144.
2. `encryptData({cert, message})` = base64( RSA-OAEP(SHA-256).encrypt(message) )
   applied to `steamLoginSecure` (→ `sessionData`) and `sessionid`
   (→ `sessionId`).
3. Send `{sessionId, sessionData, correlationId}`.

Implemented in `src/session_crypto.py` and `_encrypt_session` in
`src/processor.py`.
