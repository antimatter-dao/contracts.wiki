## Antimatter factory contract

##  buy/sell a Call Option or Put Option

The **swap** function for buying/selling a Call Option or Put Option

| Params | Description |
| --- | ----------- |
| underlying | Cryptocurrency |
| currency   | Stable coin |
| priceFloor   | Price Floor of Option |
| priceCap   | Price Ceiling of Option |
| dCall   | Amount you want to buy/sell Call Option |
| dPut   | Amount you want to buy/sell Put Option |
| undMax   | max underlying you will pay/receive |
| curMax   | Max currency you will pay/receive  |
| data   | The call data (encoded using abi.encode or one of its variants). |

`swap(address underlying, address currency, uint priceFloor, uint priceCap, int dCall, int dPut, int undMax, int curMax, bytes memory data)`

The **calcDeltaWithFeeAndSlippage**  function for calculating this Option’s profit/loss

| Params | Description |
| --- | ----------- |
| priceFloor   | Price Floor of Option |
| priceCap   | Price Ceiling of Option |
| totalCall   | Bull Issuance |
| totalPut   | Bear Issuance |
| dCall   | |
| dPut   |  |
| slippage   |  |

`calcDeltaWithFeeAndSlippage(uint priceFloor, uint priceCap, uint totalCall, uint totalPut, int dCall, int dPut, uint slippage)`
