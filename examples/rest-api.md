# REST API Examples

All examples use `curl`. Replace `<BASE_URL>` and `<API_KEY>` with your values.

```bash
export BASE_URL="https://api.public.bitpanda.com"
export API_KEY="<your-api-key>"
```

---

## Assets

**List assets (first page)**
```bash
curl "$BASE_URL/assets" \
  -H "x-api-key: $API_KEY"
```

**Filter by symbol**
```bash
curl "$BASE_URL/assets?symbol=BTC" \
  -H "x-api-key: $API_KEY"
```

**Paginate**
```bash
# Pass the `cursor` value from the previous response
curl "$BASE_URL/assets?cursor=<cursor>&pageSize=50" \
  -H "x-api-key: $API_KEY"
```

**Get current price**
```bash
curl "$BASE_URL/assets/<asset-id>/ticker" \
  -H "x-api-key: $API_KEY"
```

---

## Portfolio

**Holdings (EUR valuation)**
```bash
curl "$BASE_URL/portfolio/holdings" \
  -H "x-api-key: $API_KEY"
```

**Holdings valued in a different currency**
```bash
curl "$BASE_URL/portfolio/holdings?equivalentCurrencyId=<currency-uuid>" \
  -H "x-api-key: $API_KEY"
```

**Performance over the last month**
```bash
curl "$BASE_URL/portfolio/history?timeframe=MONTH" \
  -H "x-api-key: $API_KEY"
```

**Operation history with date filter**
```bash
curl "$BASE_URL/operations?from=2025-01-01T00:00:00Z&to=2025-03-31T23:59:59Z" \
  -H "x-api-key: $API_KEY"
```

---

## Earn

**List all flexible earn products**
```bash
curl "$BASE_URL/earn/configs?type=FLEXIBLE" \
  -H "x-api-key: $API_KEY"
```

**List staking products for a specific asset**
```bash
curl "$BASE_URL/earn/configs?assetId=<asset-uuid>&mode=STAKING_EARN" \
  -H "x-api-key: $API_KEY"
```

**Stake**
```bash
curl -X POST "$BASE_URL/earn/stake" \
  -H "x-api-key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "configId": "<earn-config-uuid>",
    "assetAmount": "0.5"
  }'
```

**Unstake**
```bash
curl -X POST "$BASE_URL/earn/unstake" \
  -H "x-api-key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "configId": "<earn-config-uuid>",
    "assetAmount": "0.5"
  }'
```

---

## Trading (RFQ)

**Request a quote — buy €100 of BTC**
```bash
curl -X POST "$BASE_URL/rfq/quotes" \
  -H "x-api-key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "assetId": "<btc-asset-uuid>",
    "currencyId": "<eur-currency-uuid>",
    "side": "BUY",
    "notional": "100"
  }'
```

**Request a quote — sell 0.01 BTC**
```bash
curl -X POST "$BASE_URL/rfq/quotes" \
  -H "x-api-key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "assetId": "<btc-asset-uuid>",
    "currencyId": "<eur-currency-uuid>",
    "side": "SELL",
    "quantity": "0.01"
  }'
```

**Accept a quote**
```bash
curl -X POST "$BASE_URL/rfq/quotes/<quote-uuid>/accept" \
  -H "x-api-key: $API_KEY"
```

> Only one quote can be active at a time. Accept or wait for expiry before requesting another.

---

## Python example

```python
import requests

BASE_URL = "https://api.public.bitpanda.com"
API_KEY = "<your-api-key>"

session = requests.Session()
session.headers.update({"x-api-key": API_KEY})

# Find BTC asset ID
assets = session.get(f"{BASE_URL}/assets", params={"symbol": "BTC"}).json()
btc_id = assets["data"][0]["id"]

# Get current price
ticker = session.get(f"{BASE_URL}/assets/{btc_id}/ticker").json()
print(f"BTC price: {ticker['price']} {ticker['currency']}")

# Get portfolio holdings
holdings = session.get(f"{BASE_URL}/portfolio/holdings").json()
for h in holdings:
    print(h)
```
