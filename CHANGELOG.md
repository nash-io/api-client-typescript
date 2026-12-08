# Change Log

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

<a name="7.0.0"></a>
# [7.0.0](https://github.com/nash-io/api-client-typescript/compare/v6.4.30...v7.0.0) (2026-12-08)

### Bug Fixes

* **deps:** bump bitcoinjs-lib to 5.2.1 incl. transitive nash-protocol copy ([#133](https://github.com/nash-io/api-client-typescript/issues/133)) ([22cf0f2](https://github.com/nash-io/api-client-typescript/commit/22cf0f2))

### Breaking changes

- MPC API-key secrets must now include a registered `request_signing_key`. Legacy exports without it are rejected and cannot authenticate API-key HTTP requests. `Client.createApiKey(...)` creates `SIGNING`/`TRADING` keys with a registered request key; Rails-scoped partner credentials are created in the Nash Rails dashboard, which registers the key. Migrate before separately revoking the old key. Never fabricate or manually insert a request key. The request-signing key is independent of the MPC payload-signing keys and Rails webhook signing secrets.
- API-key-authenticated GraphQL HTTP and Rails REST requests now sign the exact transmitted request as six newline-joined fields: Unix timestamp, uppercase method, encoded path and query, customer ID, `nash-act-as` value (`partner` or empty), and raw body or multipart SHA-256 digest. The server accepts timestamps within 30 seconds; identical requests in the same second produce the same signature and may be rejected as replays. The SDK does not retry or alter clock state. WebSocket signing behavior is unchanged.
- Rails client follows the current Rails OpenAPI: all response/request enums are UPPERCASE (`SANDBOX`, `BUY`, `COMPLETED`, `ETH`, `TIER_1`, ...); `fiatAmount`, `cryptoAmount`, `rate` and source-of-funds amounts are quantity objects (`{amount, currency}` / `{amount, blockchain, assetHash}`), and strings or `{unit, amount, scale}` are rejected before sending. Removed `listSubscriptionDeliveries` (use `listWebhookDeliveries({ subscription_id })`), `RailsCurrency`, `RailsMonetaryAmount` and `RailsQuoteBlockchain`. Renamed response keys: `dhFillPool`→`serverPublics`, `getBlockchainFees`→`blockchainFees`, `prepareTransaction`→`preparedTransaction`, `iterateTransaction`→`iteratedTransaction`, `cancelTransaction`→`cancelled`, credential `expireAt`→`expiresAt`, quote-history `cursor`→`nextCursor`. `fillDhPool` now posts to `/transactions/dh-pool`. Dry-quote responses now return `type`, `fixedValue`, `fiatAmount`, `cryptoAmount`, `cryptoAmountAfterSettlement`, `settlementNetworkFee`, `rate`. Added `getAssetRates()` and `listPaymentMethods` pagination.

### Documentation and build tooling

- Use Node 24 for development and CI, retaining Yarn 1.22.22 and the published SDK's declared Node >=14.3 runtime range.
- Replace the legacy TypeDoc 0.17 site with current TypeDoc HTML (README as home page, generated API reference including Rails types). Preserve the old entry URLs and GitHub Pages hosting; fail the docs build on TypeDoc validation warnings.
- Upgrade TypeScript to 5.0.4 for TypeDoc compatibility; update Jest/ts-jest only to resolve the old transformer's incompatible compiler API.
- Add an offline request/protocol signing and key-derivation smoke command.



<a name="6.4.30"></a>
## [6.4.30](https://github.com/nash-io/api-client-typescript/compare/v6.4.29...v6.4.30) (2025-11-21)



<a name="6.4.29"></a>
## [6.4.29](https://github.com/nash-io/api-client-typescript/compare/v6.4.28...v6.4.29) (2025-11-21)



<a name="6.4.28"></a>
## [6.4.28](https://github.com/nash-io/api-client-typescript/compare/v6.4.26...v6.4.28) (2024-07-08)



<a name="6.4.26"></a>
## [6.4.26](https://github.com/nash-io/api-client-typescript/compare/v6.4.24...v6.4.26) (2024-06-10)



<a name="6.4.24"></a>
## [6.4.24](https://github.com/nash-io/api-client-typescript/compare/v6.4.22...v6.4.24) (2024-06-10)



<a name="6.4.22"></a>
## [6.4.22](https://github.com/nash-io/api-client-typescript/compare/v6.4.20...v6.4.22) (2024-05-22)



<a name="6.4.20"></a>
## [6.4.20](https://github.com/nash-io/api-client-typescript/compare/v6.4.18...v6.4.20) (2024-05-22)



<a name="6.4.18"></a>
## [6.4.18](https://github.com/nash-io/api-client-typescript/compare/v6.4.14...v6.4.18) (2024-01-24)



<a name="6.4.16"></a>
## [6.4.16](https://github.com/nash-io/api-client-typescript/compare/v6.4.14...v6.4.16) (2023-11-30)



<a name="6.4.14"></a>
## [6.4.14](https://github.com/nash-io/api-client-typescript/compare/v6.4.12...v6.4.14) (2023-11-20)



<a name="6.4.12"></a>
## [6.4.12](https://github.com/nash-io/api-client-typescript/compare/v6.4.10...v6.4.12) (2023-09-19)



<a name="6.4.10"></a>
## [6.4.10](https://github.com/nash-io/api-client-typescript/compare/v6.4.8...v6.4.10) (2023-09-19)



<a name="6.4.8"></a>
## [6.4.8](https://github.com/nash-io/api-client-typescript/compare/v6.4.6...v6.4.8) (2023-09-18)



<a name="6.4.6"></a>
## [6.4.6](https://github.com/nash-io/api-client-typescript/compare/v6.4.3...v6.4.6) (2023-05-22)



<a name="6.4.3"></a>
## [6.4.3](https://github.com/nash-io/api-client-typescript/compare/v6.4.1...v6.4.3) (2023-02-21)



<a name="6.4.1"></a>
## [6.4.1](https://github.com/nash-io/api-client-typescript/compare/v6.3.30...v6.4.1) (2022-12-19)



<a name="6.3.30"></a>
## [6.3.30](https://github.com/nash-io/api-client-typescript/compare/v6.3.28...v6.3.30) (2022-12-14)



<a name="6.3.28"></a>
## [6.3.28](https://github.com/nash-io/api-client-typescript/compare/v6.3.26...v6.3.28) (2022-12-08)



<a name="6.3.26"></a>
## [6.3.26](https://github.com/nash-io/api-client-typescript/compare/v6.3.24...v6.3.26) (2022-12-05)



<a name="6.3.24"></a>
## [6.3.24](https://github.com/nash-io/api-client-typescript/compare/v6.3.22...v6.3.24) (2022-12-05)



<a name="6.3.22"></a>
## [6.3.22](https://github.com/nash-io/api-client-typescript/compare/v6.3.20...v6.3.22) (2022-03-11)



<a name="6.3.20"></a>
## [6.3.20](https://github.com/nash-io/api-client-typescript/compare/v6.3.17...v6.3.20) (2021-12-02)



<a name="6.3.17"></a>
## [6.3.17](https://github.com/nash-io/api-client-typescript/compare/v6.3.15...v6.3.17) (2021-12-02)



<a name="6.3.15"></a>
## [6.3.15](https://github.com/nash-io/api-client-typescript/compare/v6.3.13...v6.3.15) (2021-10-19)



<a name="6.3.13"></a>
## [6.3.13](https://github.com/nash-io/api-client-typescript/compare/v6.3.11...v6.3.13) (2021-10-12)



<a name="6.3.11"></a>
## [6.3.11](https://github.com/nash-io/api-client-typescript/compare/v6.3.9...v6.3.11) (2021-10-12)



<a name="6.3.9"></a>
## [6.3.9](https://github.com/nash-io/api-client-typescript/compare/v6.3.7...v6.3.9) (2021-10-11)



<a name="6.3.7"></a>
## [6.3.7](https://github.com/nash-io/api-client-typescript/compare/v6.3.5...v6.3.7) (2021-10-11)



<a name="6.3.5"></a>
## [6.3.5](https://github.com/nash-io/api-client-typescript/compare/v6.3.3...v6.3.5) (2021-10-07)



<a name="6.3.3"></a>
## [6.3.3](https://github.com/nash-io/api-client-typescript/compare/v6.3.1...v6.3.3) (2021-09-27)



<a name="6.3.1"></a>
## [6.3.1](https://github.com/nash-io/api-client-typescript/compare/v6.2.7...v6.3.1) (2021-09-24)



<a name="6.2.7"></a>
## [6.2.7](https://github.com/nash-io/api-client-typescript/compare/v6.2.5...v6.2.7) (2021-09-07)



<a name="6.2.5"></a>
## [6.2.5](https://github.com/nash-io/api-client-typescript/compare/v6.2.3...v6.2.5) (2021-08-31)



<a name="6.2.3"></a>
## [6.2.3](https://github.com/nash-io/api-client-typescript/compare/v6.2.1...v6.2.3) (2021-08-26)



<a name="6.2.1"></a>
## [6.2.1](https://github.com/nash-io/api-client-typescript/compare/v6.1.5...v6.2.1) (2021-08-18)



<a name="6.1.5"></a>
## [6.1.5](https://github.com/nash-io/api-client-typescript/compare/v6.1.1...v6.1.5) (2021-08-16)



<a name="6.1.3"></a>
## [6.1.3](https://github.com/nash-io/api-client-typescript/compare/v6.1.1...v6.1.3) (2021-08-16)



<a name="6.1.1"></a>
## [6.1.1](https://github.com/nash-io/api-client-typescript/compare/v6.0.7...v6.1.1) (2021-08-16)



<a name=""></a>
# [](https://github.com/nash-io/api-client-typescript/compare/v6.0.7...v) (2021-08-16)



<a name="6.0.11"></a>
## [6.0.11](https://github.com/nash-io/api-client-typescript/compare/v6.0.7...v6.0.11) (2021-05-11)



<a name="6.0.9"></a>
## [6.0.9](https://github.com/nash-io/api-client-typescript/compare/v6.0.7...v6.0.9) (2021-05-11)



<a name="6.0.7"></a>
## [6.0.7](https://github.com/nash-io/api-client-typescript/compare/v5.2.25...v6.0.7) (2021-01-26)



<a name="6.0.5"></a>
## [6.0.5](https://github.com/nash-io/api-client-typescript/compare/v6.0.3...v6.0.5) (2021-01-21)



<a name="6.0.3"></a>
## [6.0.3](https://github.com/nash-io/api-client-typescript/compare/v5.2.29...v6.0.3) (2021-01-21)



<a name="6.0.1"></a>
## [6.0.1](https://github.com/nash-io/api-client-typescript/compare/v5.2.25...v6.0.1) (2020-12-15)

<a name="5.2.29"></a>
## [5.2.29](https://github.com/nash-io/api-client-typescript/compare/v5.2.27...v5.2.29) (2021-01-19)



<a name="5.2.27"></a>
## [5.2.27](https://github.com/nash-io/api-client-typescript/compare/v5.2.25...v5.2.27) (2020-12-16)


<a name="5.2.25"></a>
## [5.2.25](https://github.com/nash-io/api-client-typescript/compare/v5.2.23...v5.2.25) (2020-12-15)



<a name="5.2.23"></a>
## [5.2.23](https://github.com/nash-io/api-client-typescript/compare/v5.2.19...v5.2.23) (2020-11-17)



<a name="5.2.21"></a>
## [5.2.21](https://github.com/nash-io/api-client-typescript/compare/v5.2.19...v5.2.21) (2020-11-17)



<a name="5.2.19"></a>
## [5.2.19](https://github.com/nash-io/api-client-typescript/compare/v5.2.17...v5.2.19) (2020-11-05)



<a name="5.2.17"></a>
## [5.2.17](https://github.com/nash-io/api-client-typescript/compare/v5.2.15...v5.2.17) (2020-10-27)



<a name="5.2.15"></a>
## [5.2.15](https://github.com/nash-io/api-client-typescript/compare/v5.2.13...v5.2.15) (2020-10-23)



<a name="5.2.13"></a>
## [5.2.13](https://github.com/nash-io/api-client-typescript/compare/v5.2.11...v5.2.13) (2020-10-05)



<a name="5.2.11"></a>
## [5.2.11](https://github.com/nash-io/api-client-typescript/compare/v5.2.9...v5.2.11) (2020-09-16)



<a name="5.2.9"></a>
## [5.2.9](https://github.com/nash-io/api-client-typescript/compare/v5.2.7...v5.2.9) (2020-09-07)



<a name="5.2.7"></a>
## [5.2.7](https://github.com/nash-io/api-client-typescript/compare/v5.2.5...v5.2.7) (2020-09-03)



<a name="5.2.5"></a>
## [5.2.5](https://github.com/nash-io/api-client-typescript/compare/v5.2.3...v5.2.5) (2020-08-22)



<a name="5.2.3"></a>
## [5.2.3](https://github.com/nash-io/api-client-typescript/compare/v5.2.1...v5.2.3) (2020-08-12)



<a name="5.2.1"></a>
## [5.2.1](https://github.com/nash-io/api-client-typescript/compare/v5.1.13...v5.2.1) (2020-08-12)



<a name="5.1.13"></a>
## [5.1.13](https://github.com/nash-io/api-client-typescript/compare/v5.1.11...v5.1.13) (2020-08-11)



<a name="5.1.11"></a>
## [5.1.11](https://github.com/nash-io/api-client-typescript/compare/v5.1.9...v5.1.11) (2020-08-03)



<a name="5.1.9"></a>
## [5.1.9](https://github.com/nash-io/api-client-typescript/compare/v5.1.5...v5.1.9) (2020-07-30)



<a name="5.1.5"></a>
## [5.1.5](https://github.com/nash-io/api-client-typescript/compare/v5.1.3...v5.1.5) (2020-07-16)



<a name="5.1.3"></a>
## [5.1.3](https://github.com/nash-io/api-client-typescript/compare/v5.1.1...v5.1.3) (2020-07-10)



<a name="5.1.1"></a>
## [5.1.1](https://github.com/nash-io/api-client-typescript/compare/v5.0.35...v5.1.1) (2020-07-09)



<a name="5.0.35"></a>
## [5.0.35](https://github.com/nash-io/api-client-typescript/compare/v5.0.33...v5.0.35) (2020-06-24)



<a name="5.0.33"></a>
## [5.0.33](https://github.com/nash-io/api-client-typescript/compare/v5.0.31...v5.0.33) (2020-06-24)



<a name="5.0.31"></a>
## [5.0.31](https://github.com/nash-io/api-client-typescript/compare/v5.0.29-pages...v5.0.31) (2020-06-23)



<a name="5.0.29"></a>
## [5.0.29](https://gitlab.com/nash-io-public/api-client-typescript/compare/v5.0.27...v5.0.29) (2020-06-19)



<a name="5.0.27"></a>
## [5.0.27](https://gitlab.com/nash-io-public/api-client-typescript/compare/v5.0.25...v5.0.27) (2020-06-11)



<a name="5.0.25"></a>
## [5.0.25](https://gitlab.com/nash-io-public/api-client-typescript/compare/v5.0.23...v5.0.25) (2020-06-08)



<a name="5.0.23"></a>
## [5.0.23](https://gitlab.com/nash-io-public/api-client-typescript/compare/v5.0.21...v5.0.23) (2020-06-03)



<a name="5.0.21"></a>
## [5.0.21](https://gitlab.com/nash-io-public/api-client-typescript/compare/v5.0.19...v5.0.21) (2020-06-03)



<a name="5.0.19"></a>
## [5.0.19](https://gitlab.com/nash-io-public/api-client-typescript/compare/v5.0.11...v5.0.19) (2020-05-28)



<a name="5.0.11"></a>
## [5.0.11](https://gitlab.com/nash-io-public/api-client-typescript/compare/v5.0.9...v5.0.11) (2020-05-07)



<a name="5.0.9"></a>

## [5.0.9](https://gitlab.com/nash-io-public/api-client-typescript/compare/v5.0.3...v5.0.9) (2020-04-20)

<a name="5.0.7"></a>

## [5.0.7](https://gitlab.com/nash-io-public/api-client-typescript/compare/v5.0.3...v5.0.7) (2020-04-16)

<a name="5.0.5"></a>

## [5.0.5](https://gitlab.com/nash-io-public/api-client-typescript/compare/v5.0.3...v5.0.5) (2020-04-02)

<a name="5.0.3"></a>

## [5.0.3](https://gitlab.com/nash-io-public/api-client-typescript/compare/v4.0.6...v5.0.3) (2020-04-01)

<a name="5.0.1"></a>

## [5.0.1](https://gitlab.com/nash-io-public/api-client-typescript/compare/v4.0.6...v5.0.1) (2020-03-31)

<a name="0.4.4"></a>

## [0.4.4](https://gitlab.com/nash-io-public/api-client-typescript/compare/v0.4.2...v0.4.4) (2020-03-25)

<a name="0.4.2"></a>

## [0.4.2](https://gitlab.com/nash-io-public/api-client-typescript/compare/v0.3.3...v0.4.2) (2020-03-24)

<a name="0.3.3"></a>

## [0.3.3](https://gitlab.com/nash-io-public/api-client-typescript/compare/v4.0.6...v0.3.3) (2020-03-23)

<a name="4.0.6"></a>

## [4.0.6](https://gitlab.com/nash-io-public/api-client-typescript/compare/v4.0.2...v4.0.6) (2020-03-18)

<a name="4.0.4"></a>

## [4.0.4](https://gitlab.com/nash-io-public/api-client-typescript/compare/v4.0.2...v4.0.4) (2020-03-17)

<a name="0.3.1"></a>

## [0.3.1](https://gitlab.com/nash-io-public/api-client-typescript/compare/v0.2.1...v0.3.1) (2020-03-17)

<a name="0.2.1"></a>

## [0.2.1](https://gitlab.com/nash-io-public/api-client-typescript/compare/v4.0.2...v0.2.1) (2020-03-17)

<a name="0.2.1"></a>

## [0.2.1](https://gitlab.com/nash-io-public/api-client-typescript/compare/v4.0.2...v0.2.1) (2020-03-17)

<a name="0.1.4"></a>

## [0.1.4](https://gitlab.com/nash-io-public/api-client-typescript/compare/v4.0.2...v0.1.4) (2020-03-16)

<a name="0.1.4"></a>

## [0.1.4](https://gitlab.com/nash-io-public/api-client-typescript/compare/v4.0.2...v0.1.4) (2020-03-16)

<a name="0.1.2"></a>

## [0.1.2](https://gitlab.com/nash-io-public/api-client-typescript/compare/v4.0.2...v0.1.2) (2020-03-16)

<a name="4.0.3"></a>

## [4.0.3](https://gitlab.com/nash-io-public/api-client-typescript/compare/v3.0.21...v4.0.3) (2020-03-12)

<a name="4.0.1"></a>

## [4.0.1](https://gitlab.com/nash-io-public/api-client-typescript/compare/v3.0.21...v4.0.1) (2020-03-11)

<a name="3.0.21"></a>

## [3.0.21](https://gitlab.com/nash-io-public/api-client-typescript/compare/v3.0.9...v3.0.21) (2020-03-04)

<a name="3.0.11"></a>

## [3.0.11](https://gitlab.com/nash-io-public/api-client-typescript/compare/v3.0.9...v3.0.11) (2020-02-25)

<a name="3.0.9"></a>

## [3.0.9](https://gitlab.com/nash-io-public/api-client-typescript/compare/v3.0.7...v3.0.9) (2020-02-18)

<a name="3.0.7"></a>

## [3.0.7](https://gitlab.com/nash-io-public/api-client-typescript/compare/v3.0.3...v3.0.7) (2020-02-12)

<a name="3.0.5"></a>

## [3.0.5](https://github.com/nash-io/api-client-typescript/compare/v3.0.3...v3.0.5) (2020-02-03)

<a name="3.0.3"></a>

## [3.0.3](https://github.com/nash-io/api-client-typescript/compare/v3.0.1...v3.0.3) (2020-02-03)

<a name="3.0.1"></a>

## [3.0.1](https://github.com/nash-io/api-client-typescript/compare/v2.3.7...v3.0.1) (2020-01-27)

<a name="2.3.7"></a>

## [2.3.7](https://github.com/nash-io/api-client-typescript/compare/v2.3.5...v2.3.7) (2019-12-11)

<a name="2.3.5"></a>

## [2.3.5](https://github.com/nash-io/api-client-typescript/compare/v2.3.3...v2.3.5) (2019-12-09)

<a name="2.3.3"></a>

## [2.3.3](https://github.com/nash-io/api-client-typescript/compare/v2.2.9...v2.3.3) (2019-11-15)

<a name="2.3.1"></a>

## [2.3.1](https://github.com/nash-io/api-client-typescript/compare/v2.2.9...v2.3.1) (2019-09-23)

<a name="2.2.9"></a>

## [2.2.9](https://github.com/nash-io/api-client-typescript/compare/v2.1.40...v2.2.9) (2019-09-13)

<a name="2.2.7"></a>

## [2.2.7](https://github.com/nash-io/api-client-typescript/compare/v2.2.5...v2.2.7) (2019-09-10)

<a name="2.2.5"></a>

## [2.2.5](https://github.com/nash-io/api-client-typescript/compare/v2.2.3...v2.2.5) (2019-09-10)

<a name="2.2.3"></a>

## [2.2.3](https://github.com/nash-io/api-client-typescript/compare/v2.2.1...v2.2.3) (2019-09-10)

<a name="2.2.1"></a>

## [2.2.1](https://github.com/nash-io/api-client-typescript/compare/v2.1.40...v2.2.1) (2019-09-09)

<a name="2.1.40"></a>

## [2.1.40](https://github.com/nash-io/api-client-typescript/compare/v2.1.38...v2.1.40) (2019-08-29)

<a name="2.1.38"></a>

## [2.1.38](https://github.com/nash-io/api-client-typescript/compare/v2.1.35...v2.1.38) (2019-08-28)

<a name="2.1.35"></a>

## [2.1.35](https://github.com/nash-io/api-client-typescript/compare/v2.1.33...v2.1.35) (2019-08-28)

<a name="2.1.33"></a>

## [2.1.33](https://github.com/nash-io/api-client-typescript/compare/v2.1.31...v2.1.33) (2019-08-24)

<a name="2.1.27"></a>

## [2.1.27](https://github.com/nash-io/api-client-typescript/compare/v2.1.25...v2.1.27) (2019-08-22)

<a name="2.1.31"></a>

## [2.1.31](https://github.com/nash-io/api-client-typescript/compare/v2.1.29...v2.1.31) (2019-08-23)

<a name="2.1.29"></a>

## [2.1.29](https://github.com/nash-io/api-client-typescript/compare/v2.1.25...v2.1.29) (2019-08-22)

<a name="2.1.27"></a>

## [2.1.27](https://github.com/nash-io/api-client-typescript/compare/v2.1.25...v2.1.27) (2019-08-22)

<a name="2.1.25"></a>

## [2.1.25](https://github.com/nash-io/api-client-typescript/compare/v2.1.24...v2.1.25) (2019-08-21)

<a name="2.1.24"></a>

## [2.1.24](https://github.com/nash-io/api-client-typescript/compare/v2.1.22...v2.1.24) (2019-08-21)

<a name="2.1.22"></a>

## [2.1.22](https://github.com/nash-io/api-client-typescript/compare/v2.1.11...v2.1.22) (2019-08-20)

<a name="2.1.11"></a>

## [2.1.11](https://github.com/nash-io/api-client-typescript/compare/v2.1.9...v2.1.11) (2019-08-20)

<a name="2.1.9"></a>

## [2.1.9](https://github.com/nash-io/api-client-typescript/compare/v2.1.7...v2.1.9) (2019-08-20)

<a name="2.1.7"></a>

## [2.1.7](https://github.com/nash-io/api-client-typescript/compare/v2.1.5...v2.1.7) (2019-08-20)

<a name="2.1.5"></a>

## [2.1.5](https://github.com/nash-io/api-client-typescript/compare/v2.1.3...v2.1.5) (2019-08-20)

<a name="2.1.3"></a>

## [2.1.3](https://github.com/nash-io/api-client-typescript/compare/v2.1.1...v2.1.3) (2019-08-20)

<a name="2.1.1"></a>

## [2.1.1](https://github.com/nash-io/api-client-typescript/compare/v2.0.3...v2.1.1) (2019-08-17)

<a name="2.0.3"></a>

## [2.0.3](https://github.com/nash-io/api-client-typescript/compare/v2.0.1...v2.0.3) (2019-08-16)

<a name="2.0.1"></a>

## 2.0.1 (2019-08-15)

<a name="1.1.6"></a>

## 1.1.6 (2019-05-04)
