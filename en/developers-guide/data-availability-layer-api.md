---
description: Pull-based oracle submission using Data Availability Layer API
---

# Data Availability Layer API (DAL)

The onchain price data can be updated on-demand by a user through the pull-based oracle. Offchain price data are updated at sub-second intervals. Users with valid API key can access and [submit the latest price data onchain](data-availability-layer-api.md#onchain-price-data-submission). The price data can be either accessed through [REST API](data-availability-layer-api.md#rest-api) or [WebSocket API](data-availability-layer-api.md#websocket-api).

The DAL API requires the `X-API-Key` header. Please [contact us](mailto:business@orakl.network) to receive a valid API key.

## Endpoints

| Network | REST | WebSocket |
| ------- | ---- | --------- |
| Mainnet | `https://dal.mainnet.orakl.network` | `wss://dal.mainnet.orakl.network/v2/ws` |
| Testnet (Kairos) | `https://dal.kairos.orakl.network` | `wss://dal.kairos.orakl.network/v2/ws` |

The examples below use a shell variable for the host and your API key:

```bash
DAL_HOST=dal.mainnet.orakl.network   # or dal.kairos.orakl.network
API_KEY=<your API key>
```

## Feed Object

| Property      | Type   | Explanation |
| ------------- | ------ | ----------- |
| symbol        | string | pair symbol, `{BASE}-{QUOTE}` |
| value         | string | price as an integer string, scaled by `decimals` |
| aggregateTime | string | aggregation time, Unix milliseconds |
| proof         | string | signatures hexstring, for [onchain submission](data-availability-layer-api.md#onchain-price-data-submission) |
| feedHash      | string | feed hash hexstring |
| decimals      | number | decimals of `value` |

`value`, `aggregateTime`, `proof` and `feedHash` are strings so large integers stay exact. The price is `value / 10^decimals`.

## REST API

Successful responses are JSON objects with a `data` field. Symbols are case-insensitive; lists are sorted by symbol.

### GET `/v2/symbols`

Returns the supported symbols.

<details>

<summary>Example</summary>

```bash
curl "https://$DAL_HOST/v2/symbols" -H "X-API-Key: $API_KEY"
```

```json
{
  "data": ["ADA-USDT", "BTC-USDT", "ETH-USDT", "KAIA-USDT", "USDT-KRW", "..."]
}
```

</details>

### GET `/v2/feeds`

Returns the latest feed object of every requested symbol.

| Query | Default | Explanation |
| ----- | ------- | ----------- |
| `symbols` | all symbols | comma-separated list, e.g. `BTC-USDT,ETH-USDT` |
| `partial` | `false` | `false`: an unknown symbol fails the whole request (404 `symbol_not_found`). `true`: known symbols are returned and the rest are listed in `missing` |
| `format`  | `rows` | `rows`: an array of feed objects. `columnar`: one array per field (`symbols`, `values`, `aggregateTimes`, `proofs`, `feedHashes`, `decimals`), handy for the batch [`submit`](data-availability-layer-api.md#submit-function) call |

<details>

<summary>Example</summary>

```bash
curl "https://$DAL_HOST/v2/feeds?symbols=BTC-USDT,ETH-USDT" -H "X-API-Key: $API_KEY"
```

```json
{
  "data": [
    {
      "symbol": "BTC-USDT",
      "value": "6426575817343",
      "aggregateTime": "1796004167507",
      "proof": "0x6cb90489dddc93c376425355cb497353695e53d91a7d61c3f1e122b1e5c0e2367dc95d36f40d5960784250008ed4a9f18d75b189f0d72eb9e2564e0a05ad374a1c",
      "feedHash": "0xa92bcb5bc51aa5535ed0cc3f522992dd9a6fb2e8dd6dcf484705d93eb3cd167a",
      "decimals": 8
    },
    {
      "symbol": "ETH-USDT",
      "value": "318659264245",
      "aggregateTime": "1796004167521",
      "proof": "0xd7c13dd825dd112de3ce52f704514d60c41f6d34bea3be13fc44a46394376ebd3947bdcb8d8dec9ae2959d1992b99220d4bf60988c7482b9ee98d3079199096b1b",
      "feedHash": "0x7020b52841bb268cbc78137a54d4bf1f5305eed1039fb5d003ba95b8ededc46c",
      "decimals": 8
    }
  ],
  "missing": []
}
```

</details>

<details>

<summary>Example: columnar, partial</summary>

```bash
curl "https://$DAL_HOST/v2/feeds?symbols=BTC-USDT,FOO-USDT&partial=true&format=columnar" -H "X-API-Key: $API_KEY"
```

```json
{
  "data": {
    "symbols": ["BTC-USDT"],
    "values": ["6426575817343"],
    "aggregateTimes": ["1796004167507"],
    "proofs": ["0x6cb9…"],
    "feedHashes": ["0xa92b…"],
    "decimals": [8]
  },
  "missing": ["FOO-USDT"]
}
```

</details>

### GET `/v2/feeds/history`

Returns recent price history per symbol: the last value in each `step` over the `range`.

| Query | Default | Explanation |
| ----- | ------- | ----------- |
| `symbols` | all symbols | comma-separated list; an unknown symbol fails the request (404 `symbol_not_found`) |
| `range` | `24h` | `24h` or `7d` |
| `step` | `5m` | a multiple of `5m`, at most `range`, e.g. `1h` |

<details>

<summary>Example</summary>

```bash
curl "https://$DAL_HOST/v2/feeds/history?symbols=BTC-USDT&range=24h&step=1h" -H "X-API-Key: $API_KEY"
```

```json
{
  "data": {
    "BTC-USDT": {
      "decimals": 8,
      "points": [
        { "time": 1796112000000, "value": "6090088801929" },
        { "time": 1796115600000, "value": "6094213370012" }
      ]
    }
  }
}
```

`time` is the start of the step, Unix milliseconds.

</details>

### Errors

Errors return a JSON body with an `error` object:

```json
{ "error": { "code": "symbol_not_found", "message": "symbol not found: FOO-USDT", "symbols": ["FOO-USDT"] } }
```

`symbols` is present only for symbol errors.

| Status | `code` | Cause |
| ------ | ------ | ----- |
| 400 | `invalid_symbol` | malformed symbol list (symbols must be `{BASE}-{QUOTE}`, comma-separated) |
| 400 | `invalid_parameter` | invalid `partial`, `format`, `range` or `step` |
| 401 | `unauthorized` | missing or invalid `X-API-Key` |
| 404 | `symbol_not_found` | requested symbol unknown or without data |
| 404 | `not_found` | unknown route |
| 429 | `too_many_connections` | WebSocket only: the API key already has the maximum number of open connections |
| 503 | `key_store_unavailable` | API key could not be verified, retry later |
| 500 | `internal` | DAL error, retry later |

## WebSocket API

Connect to `wss://<host>/v2/ws` with the `X-API-Key` header, then send requests as JSON text messages.

<details>

<summary>Example</summary>

```bash
websocat "wss://$DAL_HOST/v2/ws" -H "X-API-Key: $API_KEY"
{"id": 1, "method": "SUBSCRIBE", "params": ["BTC-USDT", "ETH-USDT"]}
```

```json
{"id": 1, "result": {"subscribed": ["BTC-USDT", "ETH-USDT"], "invalid": []}}
{"event": "snapshot", "data": {"symbol": "BTC-USDT", "value": "6426575817343", "aggregateTime": "1796004167507", "proof": "0x6cb9…", "feedHash": "0xa92b…", "decimals": 8}}
{"event": "snapshot", "data": {"symbol": "ETH-USDT", "value": "318659264245", "aggregateTime": "1796004167521", "proof": "0xd7c1…", "feedHash": "0x7020…", "decimals": 8}}
{"event": "update", "data": {"symbol": "BTC-USDT", "value": "6426612034411", "aggregateTime": "1796004167907", "proof": "0x41aa…", "feedHash": "0xa92b…", "decimals": 8}}
```

</details>

### Requests

| Method | `params` | Reply `result` |
| ------ | -------- | -------------- |
| `SUBSCRIBE` | symbols | `{"subscribed": [...], "invalid": [...]}`: symbols now subscribed, and unknown symbols (ignored) |
| `UNSUBSCRIBE` | symbols | `{"unsubscribed": [...]}` |
| `LIST_SUBSCRIPTIONS` | none | `{"subscriptions": [...]}` |

`id` is a number or a string chosen by you and echoed in the reply (`null` if omitted). Every request gets exactly one reply. A message that is not valid JSON, has an unknown `method` or an invalid `id` gets an error reply and the connection stays open:

```json
{"id": 4, "error": {"code": "invalid_request", "message": "unknown method: PING"}}
```

### Messages

Data messages carry an `event` and a [feed object](data-availability-layer-api.md#feed-object) in `data`; replies carry `id`. A message never has both.

- `snapshot`: right after a `SUBSCRIBE`, once per newly subscribed symbol, its latest value. The reply always comes first.
- `update`: every new value of a subscribed symbol.

A snapshot may repeat a value you already have (for example after reconnecting); keep the newest `aggregateTime` per symbol.

### Limits

- Each API key can hold up to **10 WebSocket connections** at the same time. Further connection attempts are refused with HTTP 429 (`too_many_connections`) until one of the key's connections closes. A connection that dropped without closing (for example, a network failure) keeps its slot until the server detects it, within about 40 seconds. One connection can subscribe to any number of symbols, so open one per application instead of one per symbol. If you need more connections, [contact us](mailto:business@orakl.network).
- The server sends a WebSocket ping every 30 seconds and closes the connection if no pong arrives within 10 seconds. Standard WebSocket clients answer pings automatically while reading.
- A client that does not read fast enough is disconnected (close code 1008). Reconnect and subscribe again.
- A connection without any subscription may be closed by the hourly cleanup; subscribe right after connecting.

## Onchain Price Data Submission

The price data is submitted onchain through [SubmissionProxy](https://github.com/Bisonai/orakl/blob/master/contracts/v0.2/src/SubmissionProxy.sol) contract. The contract address can be found at [JSON configuration](https://raw.githubusercontent.com/Bisonai/orakl/master/contracts/v0.2/addresses/core.json).

### `submit` function

Submits in bulk without strict checks.
It will silently skip invalid submissions and submit only valid submissions.

#### Signature

```solidity
function submit(
    bytes32[] calldata _feedHashes,
    int256[] calldata _answers,
    uint256[] calldata _timestamps,
    bytes[] calldata _proofs
)
```

#### ABI

```json
[
  {
    "type": "function",
    "name": "submit",
    "inputs": [
      {
        "name": "_feedHashes",
        "type": "bytes32[]",
        "internalType": "bytes32[]"
      },
      {
        "name": "_answers",
        "type": "int256[]",
        "internalType": "int256[]"
      },
      {
        "name": "_timestamps",
        "type": "uint256[]",
        "internalType": "uint256[]"
      },
      {
        "name": "_proofs",
        "type": "bytes[]",
        "internalType": "bytes[]"
      }
    ],
    "outputs": [],
    "stateMutability": "nonpayable"
  }
]
```

### `submitStrict` function

Submits in bulk with strict checks.
If one of the submission entry fails, the whole tx will fail with error

- signature

```solidity
function submitStrict(
        bytes32[] calldata _feedHashes,
        int256[] calldata _answers,
        uint256[] calldata _timestamps,
        bytes[] calldata _proofs
    )
```

- abi

```json
[
  {
    "type": "function",
    "name": "submitStrict",
    "inputs": [
      {
        "name": "_feedHashes",
        "type": "bytes32[]",
        "internalType": "bytes32[]"
      },
      { "name": "_answers", "type": "int256[]", "internalType": "int256[]" },
      {
        "name": "_timestamps",
        "type": "uint256[]",
        "internalType": "uint256[]"
      },
      { "name": "_proofs", "type": "bytes[]", "internalType": "bytes[]" }
    ],
    "outputs": [],
    "stateMutability": "nonpayable"
  }
]
```

### `submitSingle` function

Submits single entry with checks.

- signature

```solidity
function submitSingle(bytes32 _feedHash, int256 _answer, uint256 _timestamp, bytes calldata _proof)
```

- abi

```json
[
  {
    "type": "function",
    "name": "submitSingle",
    "inputs": [
      { "name": "_feedHash", "type": "bytes32", "internalType": "bytes32" },
      { "name": "_answer", "type": "int256", "internalType": "int256" },
      { "name": "_timestamp", "type": "uint256", "internalType": "uint256" },
      { "name": "_proof", "type": "bytes", "internalType": "bytes" }
    ],
    "outputs": [],
    "stateMutability": "nonpayable"
  }
]
```

### `submitWithoutSupersedValidation` function

Submit a batch of answers to multiple feeds. The answers are ignored if they have been superseded. If any of the answers do not meet the rest of required conditions the whole batch is reverted.

- signature

```solidity
    function submitWithoutSupersedValidation(
        bytes32[] calldata _feedHashes,
        int256[] calldata _answers,
        uint256[] calldata _timestamps,
        bytes[] calldata _proofs
    )
```

- abi

```json
[
  {
    "type": "function",
    "name": "submitWithoutSupersedValidation",
    "inputs": [
      {
        "name": "_feedHashes",
        "type": "bytes32[]",
        "internalType": "bytes32[]"
      },
      { "name": "_answers", "type": "int256[]", "internalType": "int256[]" },
      {
        "name": "_timestamps",
        "type": "uint256[]",
        "internalType": "uint256[]"
      },
      { "name": "_proofs", "type": "bytes[]", "internalType": "bytes[]" }
    ],
    "outputs": [],
    "stateMutability": "nonpayable"
  }
]
```

### `submitSingleWithoutSupersedValidation` function

Submit a single submission to a feed. The submission is ignored if it has been superseded. If the submission does not meet the rest of required conditions the submission is reverted.

- signature

```solidity
function submitSingleWithoutSupersedValidation(bytes32 _feedHash, int256 _answer, uint256 _timestamp, bytes calldata _proof)
```

- abi

```json
{
  "type": "function",
  "name": "submitSingleWithoutSupersedValidation",
  "inputs": [
    { "name": "_feedHash", "type": "bytes32", "internalType": "bytes32" },
    { "name": "_answer", "type": "int256", "internalType": "int256" },
    { "name": "_timestamp", "type": "uint256", "internalType": "uint256" },
    { "name": "_proof", "type": "bytes", "internalType": "bytes" }
  ],
  "outputs": [],
  "stateMutability": "nonpayable"
}
```
