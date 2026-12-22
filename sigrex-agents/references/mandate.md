# The Mandate, Field By Field

The body of `PUT /api/v2/agents/{id}/mandate` is `{"mandate": {...}, "reason": "..."}`.
The mandate is always sent whole. Unknown fields are refused. `null` means
**no limit**, never "use a default", so say it to the user when a limit is
`null`.

`maxAtRisk`, `maxDailyLoss` and `expiresAt` must always be present, even as
`null`: a missing limit is an error, not freedom.

## Complete Example

Paper, BTC and ETH on one Binance spot connection, €500 at risk, asks above
€200, looks every hour, ends on a date:

```json
{
  "mode": "paper",
  "currency": "EUR",
  "timezone": "Europe/Berlin",
  "venues": [{"apiKeyId": 202, "exchange": "binance", "service": "spot", "instruments": {"assets": ["BTC", "ETH"], "symbols": [], "slugs": [], "anyMarket": false}, "maxLeverage": null, "prediction": null}],
  "autonomy": {
    "preset": "custom",
    "open": {"confirmAbove": 200},
    "increase": {"confirmAbove": 200},
    "close": "auto",
    "stops": "auto",
    "playbookEdit": "auto",
    "scheduleWake": "auto",
    "mandateTighten": "auto",
    "code": "confirm",
    "strategies": "confirm",
    "team": "confirm",
    "approvalTtlMinutes": 15
  },
  "access": {"strategies": false, "dataWebhooks": false, "team": false},
  "risk": {
    "maxAtRisk": 500,
    "maxDailyLoss": 100,
    "maxWeeklyLoss": null,
    "maxDrawdownFromPeak": null,
    "maxPerTrade": 250,
    "maxPerPosition": null,
    "maxAddsPerPosition": null,
    "maxOpenPositions": null,
    "maxOrdersPerDay": null,
    "cooldownSeconds": null,
    "pauseAfterConsecutiveLosses": null,
    "maxSlippagePct": null,
    "stopLossPct": 5,
    "takeProfitPct": null,
    "tradingWindow": null
  },
  "cadence": {
    "heartbeatMinutes": 60,
    "agentWakes": {"enabled": true, "minMinutes": 5, "maxMinutes": 1440, "maxPending": 5, "priceTriggers": true, "dataHookIds": []}
  },
  "agentLimits": {
    "maxRunsPerDay": 96,
    "maxRunsWithoutUser": 200,
    "turnTimeoutSeconds": 300
  },
  "code": {
    "maxStrategies": 3,
    "maxAmount": null,
    "wakes": true,
    "minWakeMinutes": 5
  },
  "expiresAt": "2027-01-15T23:59:00+01:00",
  "onExpiry": "keep",
  "onHalt": {
    "closeAll": false
  },
  "notify": {
    "trades": {"push": false, "telegram": false, "email": false},
    "approvals": {"push": true, "telegram": true, "email": false},
    "halts": {"push": true, "telegram": true, "email": false},
    "changes": {"push": false, "telegram": false, "email": false},
    "dailySummary": {"push": false, "telegram": false, "email": false},
    "errors": {"push": true, "telegram": true, "email": false}
  }
}
```

`apiKeyId` is the user's own connection from `GET /api/v2/api/exchange`.
`exchange` and `service` are corrected to that connection.

## Top Level

| Field | Values | Notes |
| --- | --- | --- |
| `mode` | `paper`, `live` | `live` trades with real money. Some plans allow paper only |
| `currency` | `EUR`, `USD`, `USDT`, `USDC`, `GBP` | Every amount in the mandate. Fixed after the first trade |
| `timezone` | IANA, e.g. `Europe/Berlin` | When "a day" starts, and the trading hours |
| `expiresAt` | ISO 8601 with offset, at most 365 days ahead, or `null` | `null`: it runs until it is stopped |
| `onExpiry` | `keep`, `close` | Its open positions at the end |
| `onHalt.closeAll` | boolean | `true`: a reached loss limit also closes everything it holds |

## `venues[]` (1 to 20, each connection once)

| Field | Values | Notes |
| --- | --- | --- |
| `apiKeyId` | number | The exchange connection |
| `instruments.assets` | `["BTC"]` | Any pair with this base asset |
| `instruments.symbols` | `["ETHUSDT"]` | Exactly these pairs, on top of the assets |
| `instruments.anyMarket` | boolean | Everything the exchange lists |
| `maxLeverage` | 1 to 200 or `null` | Futures only. Orders are refused while the account is set higher |
| `instruments.slugs`, `prediction` | leave `[]` and `null` | For prediction markets, which agents don't trade yet |

At least one asset or symbol, or `anyMarket`, is required.

## `autonomy`

`open`, `increase`, `close` and `stops` each take `"auto"` (on its own),
`{"confirmAbove": 200}` (asks above that amount), `"confirm"` (always asks) or
`"off"` (never; it can only suggest).

| Preset | `open`, `increase` | `close`, `stops` | `playbookEdit`, `scheduleWake` | `mandateTighten` | `code` | `strategies`, `team` | `approvalTtlMinutes` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `autopilot` | `auto` | `auto` | `auto` | `auto` | `auto` | `auto` | 15 |
| `balanced` | `{"confirmAbove": 200}` | `auto` | `auto` | `auto` | `auto` | `confirm` | 15 |
| `copilot` | `confirm` | `confirm` | `confirm` | `confirm` | `confirm` | `confirm` | 30 |
| `advisor` | `off` | `off` | `auto` | `confirm` | `off` | `confirm` | 30 |

`preset` is only a label: the actions decide. Set it to `custom` when you
change one of them. `mandateTighten` covers changes that only give the agent
less freedom; more freedom always waits for the user. With `close` on
`confirm` or `off`, the agent can't close a losing position on its own.

`strategies` (`"auto"` or `"confirm"`) decides whether it asks before it
changes one of the user's own strategies or sends to a Data Webhook. It only
matters with `access.strategies` or `access.dataWebhooks` on. On `paper` it
always asks. `team` (the same two) does so for the teammates it creates, with
`access.team` on.

## `access`

All `false` by default. Each one gives the agent more freedom.

| Field | What the agent can do |
| --- | --- |
| `strategies` | Read, edit, start and stop the user's LLM Sessions, LLM Reactions, Code Strategies and Code Reactions. They trade with their own settings, outside this mandate |
| `dataWebhooks` | Send data into the user's Data Webhooks, which runs the Reactions on them. Never into one that wakes an agent or a Terminal check-in |
| `team` | Create teammates of its own, start and stop them and change their strategy, all together within this mandate's `maxAtRisk` and `maxDailyLoss`. Always `false` in one that another agent created |

What it asks for waits as a request: `GET /api/v2/agents/{id}/requests`.

## `risk` (amounts in the mandate's currency)

| Field | Range | When it is reached |
| --- | --- | --- |
| `maxAtRisk` | > 0 | Everything open and pending together, at **full size**: €500 at 5x counts as €500, not €100 |
| `maxPerTrade` | > 0 | Largest single order |
| `maxPerPosition` | > 0 | Largest position, with everything added to it |
| `maxAddsPerPosition` | 0 to 1000 | How often it may add to a position. `0`: never |
| `maxOpenPositions` | 1 to 500 | |
| `maxDailyLoss` | > 0 | Opens nothing until the next day (`halted_day`) |
| `maxWeeklyLoss` | > 0 | Loss over 7 days: `halted` until it is started again |
| `maxDrawdownFromPeak` | > 0 | Fall from its best result: `halted` |
| `pauseAfterConsecutiveLosses` | 1 to 100 | Losing trades in a row: `halted` |
| `stopLossPct`, `takeProfitPct` | from 0.1 | The platform closes the position at this distance from its average price, whatever the agent does |
| `maxOrdersPerDay` | 1 to 10000 | |
| `cooldownSeconds` | up to 7 days | Between two orders on the same market |
| `maxSlippagePct` | 0.01 to 50 | An order isn't placed when the price moved further than this |
| `tradingWindow` | `{"days": [1,2,3,4,5], "from": "09:00", "to": "17:30"}` | Opens only then (0 is Sunday). Closing is always possible |

Losses count open positions too. `maxPerTrade`, `maxPerPosition`,
`maxDailyLoss`, every `confirmAbove` and `code.maxAmount` can't be above
`maxAtRisk`, and `maxPerTrade` can't be above `maxPerPosition`.

## `cadence`

| Field | Range | Notes |
| --- | --- | --- |
| `heartbeatMinutes` | 1 to 10080 or `null` | The regular run. The plan sets the shortest. `null`: only messages, wake-ups and events |
| `agentWakes.enabled` | boolean | It may schedule its own wake-ups |
| `agentWakes.minMinutes`, `maxMinutes` | from 1; up to 7 and 30 days | How soon and how far ahead. `minMinutes` is also the least time between two runs of one Data Webhook |
| `agentWakes.maxPending` | 1 to 100 | Waiting at the same time |
| `agentWakes.priceTriggers` | boolean | Wake at a price; each uses a price alert of the plan |
| `agentWakes.dataHookIds` | up to 20 | Better set with `PUT /{id}/data-webhooks/{hookId}` |

## `agentLimits`

| Field | Range | Notes |
| --- | --- | --- |
| `maxRunsPerDay` | 1 to 1440 or `null` | The user's messages don't count. The plan has its own limit |
| `maxRunsWithoutUser` | 1 to 10000 or `null` | It stops after this many runs without a message from the user |
| `turnTimeoutSeconds` | 30 to 450 | The longest run |

## `code` (used when `autonomy.code` isn't `off`)

| Field | Range | Notes |
| --- | --- | --- |
| `maxStrategies` | 1 to 50 or `null` | Running at the same time. The plan always counts |
| `maxAmount` | > 0 or `null` | The most one of them may hold |
| `wakes`, `minWakeMinutes` | boolean; 1 to 1440 | Whether code may start a run of the agent, and how often |

## `notify`

`trades`, `approvals`, `halts`, `changes`, `dailySummary` and `errors`, each
`{"push": bool, "telegram": bool, "email": bool}`. Keep `approvals`, `halts`
and `errors` on. An active agent can trade many times a day, so leave `trades`
off unless the user wants each one.
