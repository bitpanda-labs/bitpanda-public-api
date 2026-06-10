# MCP Tools

The Bitpanda MCP server exposes the following tools to AI assistants. All tools require the `BITPANDA_API_KEY` environment variable to be set.

---

## Market Data

### `list_assets`

List available tradeable assets. Supports pagination and filtering.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | No | Filter by ticker symbol (e.g. `BTC`) |
| `isin` | string | No | Filter by ISIN |
| `type` | string | No | Filter by asset type |
| `group` | string | No | Filter by asset group |
| `id` | string (UUID) | No | Filter by asset UUID |
| `pageSize` | integer | No | Results per page (1–100, default 25) |
| `cursor` | string | No | Pagination cursor from previous response |

---

### `get_ticker`

Get the current price for a single asset.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `assetId` | string (UUID) | **Yes** | Asset UUID |

---

### `list_available_currencies`

List available fiat currencies.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (UUID) | No | Filter to a single currency UUID |

---

## Portfolio

### `get_portfolio_holdings`

Get the authenticated user's current holdings.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `equivalentCurrencyId` | string (UUID) | No | Valuation currency (defaults to EUR) |
| `currencyId` | string (UUID) | No | Filter to a single currency |
| `assetId` | string (UUID) | No | Filter to a single asset |

---

### `get_portfolio_history`

Get portfolio performance over time.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `timeframe` | string | No | `DAY` · `WEEK` · `MONTH` · `SIX_MONTH` · `YEAR` (default `DAY`) |
| `equivalentCurrencyId` | string (UUID) | No | Valuation currency (defaults to EUR) |

---

### `list_operation_history`

List past operations (trades, deposits, withdrawals, earn events, etc.).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `assetIds` | string[] | No | Filter by asset UUIDs |
| `currencyIds` | string[] | No | Filter by currency UUIDs |
| `from` | string (ISO-8601) | No | Start of time range |
| `to` | string (ISO-8601) | No | End of time range |
| `pageSize` | integer | No | Results per page (1–100, default 25) |
| `cursor` | string | No | Pagination cursor |

---

## Earn

### `list_earn_configs`

List available earn products with APR and availability.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `assetId` | string (UUID) | No | Filter by asset UUID |
| `type` | string | No | `FLEXIBLE` or `LOCKED` |
| `mode` | string | No | `STAKING_EARN` · `STABLE_COIN_EARN` · `PASSIVE_EARN` |
| `pageSize` | integer | No | Results per page (1–250, default 20) |
| `cursor` | string | No | Pagination cursor |

---

### `earn_stake`

Stake an asset into an earn product.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `configId` | string (UUID) | **Yes** | Earn config UUID (from `list_earn_configs`) |
| `assetAmount` | string | **Yes** | Amount to stake (e.g. `"0.5"`) |
| `walletId` | string (UUID) | No | Source wallet UUID |

> **Note:** This tool moves funds. Confirm the `configId` and amount with the user before calling.

---

### `earn_unstake`

Unstake an asset from an earn product.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `configId` | string (UUID) | **Yes** | Earn config UUID (from `list_earn_configs`) |
| `assetAmount` | string | **Yes** | Amount to unstake (e.g. `"0.5"`) |
| `walletId` | string (UUID) | No | Target wallet UUID |

> **Note:** This tool moves funds. Confirm the `configId` and amount with the user before calling.

---

## Trading

### `request_for_quote`

Request a price quote for buying or selling an asset. Specify either `quantity` (asset amount) **or** `notional` (currency amount), not both.

Only one quote can be active at a time. Accept or let the previous quote expire before requesting a new one.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `assetId` | string (UUID) | **Yes** | Asset to trade |
| `currencyId` | string (UUID) | **Yes** | Currency to trade against |
| `side` | string | **Yes** | `BUY` or `SELL` |
| `quantity` | string | No | Asset amount (e.g. `"0.1"`) |
| `notional` | string | No | Currency amount (e.g. `"100"`) |

---

### `accept_quote`

Accept a previously requested quote and execute the trade.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `quoteId` | string (UUID) | **Yes** | Quote UUID from `request_for_quote` |

> **Note:** This tool executes a real trade. Always show the user the quote details (price, quantity, notional) and get explicit confirmation before calling.
