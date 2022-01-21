## Antimatter factory contract

## create an Option

The **createOption** function

| Params | Description |
| --- | ----------- |
| underlying | Target Asset: the asset you want to create option for |
| currency | Stable Coin:  the value peg to the target asset. In theory it works with any stable coins. |
| priceFloor | the lowest price that an option will remain effective and is also the strike price of the call option  |
| priceCap |   the highest price that an option will remain effective and is also the strike price |

`createOption(address underlying, address currency, uint priceFloor, uint priceCap) `

 ## get call/put information

The **calls** and **puts** function for getting information of Call Option or Put Option

| Params | Description |
| --- | ----------- |
| underlying | Cryptocurrency |
| currency   | Stable coin |
| priceFloor   | Price Floor of Option |
| priceCap   | Price Ceiling of Option |

`mapping(address => mapping(address => mapping(uint => mapping(uint => address)))) public calls;  `
`mapping(address => mapping(address => mapping(uint => mapping(uint => address)))) public puts;`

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

## calculate option issuance and price

The **calcDeltaWithFeeAndSlippage**  function for calculating this Option’s profit/loss

| Params | Description |
| --- | ----------- |
| priceFloor   | Price Floor of Option |
| priceCap   | Price Ceiling of Option |
| totalCall   | Bull Issuance |
| totalPut   | Bear Issuance |
| dCall   | Amount of bear option |
| dPut   | Amount of bull option |
| slippage   | Slippage |

`calcDeltaWithFeeAndSlippage(uint priceFloor, uint priceCap, uint totalCall, uint totalPut, int dCall, int dPut, uint slippage)`
