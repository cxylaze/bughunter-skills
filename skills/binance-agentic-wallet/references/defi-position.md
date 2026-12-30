# `defi position` Response Detail

Detail for `defi.md`: the response hierarchy, field meanings, question routing, and derived insights for `baw defi position`.

## Hierarchy (Protocol → Pool → PositionCollection → Position → Token)

```
Response
└── deFiTotalValue  (USD total across all protocols)
└── deFiProtocolVOList[]                       ← Protocol layer
    ├── binanceChainId / protocolId / defiProtocolId / protocolName
    ├── protocolTotalValue
    ├── healthRiskThresholds  (JSON string with health-factor color thresholds for Lending)
    └── poolList[]                              ← Pool layer
        ├── bnPoolId / poolCa / poolType / poolTemplateCode
        ├── poolDetail  (feeTier, spokeName, vaultName, etc — varies by poolType)
        └── positionCollectionList[]            ← PositionCollection layer
            ├── positionCollectionId / positionCollectionTotalValue
            ├── positionCollectionDetail  (healthRate for Lending, collectionDisplayName)
            └── positionList[]                   ← Position layer
                ├── positionId / underlyingAssetName / underlyingAssetId
                ├── assetType  (null / "locked" / "farming")
                ├── investmentIds[]
                ├── positionDetail  (nftId, tickLower, tickUpper, unlockTime, ...)
                └── tokenList                    ← Token layer (grouped by type)
                    ├── supply: TokenVO[]
                    ├── borrow: TokenVO[]
                    └── reward: TokenVO[]
```

## Field meanings

| Layer | Field | Meaning |
|---|---|---|
| Protocol | `protocolId` | Chain + version unique (e.g. `bsc_protocol_abc`, `bsc_protocol_xyz`) |
| Protocol | `defiProtocolId` | Cross-chain protocol group (e.g. `protocol_abc`, `protocol_xyz`) |
| Pool | `poolType` | `Lending` / `Liquidity Pool` / `Farming` / `Locked` / `Yield` / etc. |
| Pool | `poolTemplateCode` | Drives client rendering (e.g. `Concentrated_Liquidity_V3`, `Lending_Hub_Spoke`) |
| PositionCollection | `positionCollectionDetail.healthRate` | Lending account health factor (only for `poolType=Lending`) |
| Position | `assetType` | `null` normal, `"locked"`, or `"farming"` |
| Position | `tokenList.supply` / `borrow` / `reward` | Tokens grouped by direction |
| Position | `positionDetail.tickLower/tickUpper` | LP V3/V4 price range as raw ticks (no auto-conversion) |
| Position | `positionDetail.unlockTime` | Lock-end timestamp (seconds) for `Staked_Locked` pools |
| Position | `positionDetail.unlockTimeReached` | Server-computed boolean for whether `unlockTime` has passed. Use it directly; do not re-compute from current time. |
| Position | `positionDetail.nftId` | NFT-based LP position ID |
| Position | `positionDetail.active` | `false` means current price is outside `tickLower..tickUpper` (LP out of range) |
| Position | `positionDetail.positionIndex` | The `redemptionId` for `defi claim --claimType REDEMPTION` |

## Where to look by question

| Question | Where |
|---|---|
| Total DeFi value | `deFiTotalValue` |
| Which protocols | `deFiProtocolVOList[].protocolName` + `protocolTotalValue` |
| Lending health factor | `poolType=Lending` → `positionCollectionDetail.healthRate`. Health < 1.5 = high risk. |
| LP positions | Pools with `poolType="Liquidity Pool"`; `positionDetail.nftId` is the NFT ID |
| LPs out of range | `positionDetail.active=false` |
| What can be claimed | `tokenList.reward[]` (unclaimed rewards / fees) |
| What is borrowed | `tokenList.borrow[]` (only for `Lending` positions) |
| Protocol supported by Binance Wallet | Derived insights below |
| Redemptions in progress / claimable | Derived insights below; for claimable, suggest `defi claim --claimType REDEMPTION ...` |

## Derived insights (compute at render time; not in the response)

| Concept | Derivation |
|---|---|
| Protocol supported by Binance Wallet | Reuse `defi protocol-list` results already in the current conversation: a position's `defiProtocolId` in those results means supported. Do NOT auto-invoke `defi protocol-list` just to check this. If the user has not run it this session and explicitly asks whether a protocol is supported, suggest they run `defi protocol-list` to get the supported set. |
| Redemption in progress | `poolType="Staked"` AND `assetType="locked"` AND `positionDetail.unlockTime` set AND `unlockTimeReached=false`. Show `unlockTime` so the user knows when funds will be claimable. |
| Claimable redemption | `poolType="Staked"` AND `assetType="locked"` AND `positionDetail.unlockTime` set AND `unlockTimeReached=true`. Tell the user they can call `defi claim --claimType REDEMPTION ...`. |

## Example (abbreviated)

```json
{
  "success": true,
  "data": {
    "deFiTotalValue": "1807.99",
    "deFiProtocolVOList": [
      {
        "binanceChainId": "56",
        "protocolId": "bsc_protocol_abc",
        "defiProtocolId": "protocol_abc",
        "protocolName": "Protocol ABC",
        "protocolTotalValue": "57.40",
        "healthRiskThresholds": "{...}",
        "poolList": [
          {
            "poolType": "Lending",
            "poolTemplateCode": "Lending_Hub_Spoke",
            "poolDetail": { "spokeName": "Main Market" },
            "positionCollectionList": [
              {
                "positionCollectionDetail": { "healthRate": "1.85" },
                "positionList": [
                  {
                    "underlyingAssetName": "USDT",
                    "tokenList": {
                      "supply": [
                        { "tokenSymbol": "USDT", "tokenAddress": "0x55d3...", "tokenAmount": "100", "tokenValue": "100.00" }
                      ]
                    }
                  }
                ]
              }
            ]
          }
        ]
      }
    ]
  }
}
```
