# OpenApi

## Description
### request url
https://openapi.dcoin.com/open/api (https://openapi.dcoinpro.com/open/api for china user)
### Signature
The request parameters are sorted by dictionary, then spliced into a string in the form of keyvalue, and then sign=MD5(string+secretKey). Note: If the value of the request parameter is NULL In the case, the signature string is not counted when splicing the string.
>For example

The parameters are as follows:
```
{
    country = 86;
    mobile = 15882133579;
    password = 654321zz;
    time = 1516007245;
}
```
After spliced:

```
string = country86mobile15882133579password654321zztime1516007278
sign=MD5(string+secretKey)
```

### Request format
- Post request parameters submit data in a form format: 
- content-type:application/x-www-form-urlencoded

- The get request format is as follows:
- http://192.168.50.27:7654/open/api/get_records?symbol=ltcbtc&period=10min

### Return format

| parameter | type | needed | description |
| --- | -------- |:---:| ---:|
| code | int | `true` | Error code, 0 is successful, others fail |
| msg | string | `true` | Error message |
| data | struct | flase | Return data |

## Create order

`Post /open/api/create_order`
<br>
>Request parameters

| **parameter** |  **type** | **needed** | **description** |
| -------- | --------- | -------- | ------- |
| side | string | `true` | Trade side: BUY,SELL |
| type | int | `true` | Consignment type, 1:Limit order 2:Market order |
| volume | float64 | `true` | Purchase quantity (multi-meaning, reuse field)<br>type=1: indicates the number of buy and sell<br>type=2: buy means the total price, sell means the total number |
| price | float64 | false | Price：type=2：This parameter is not required |
| symbol | string | `true` | Symbol pair, for example: ethbtc |
| api_key | string | `true` | Api key |
| sign | string | `true` | Signature |


>data description
```json
"data": {   
    "order_id": order id
}
```
>Return example
```json
{
    "code": 0,
    "msg": "success",
    "data": {
        "order_id": 954582
    }
}
```

## Cancel order

`Post /open/api/cancel_order`
<br>
>Request parameters

| **parameter** |  **type** | **needed** | **description** |
| ------ | --------- | ----- | ------ |
| order_id | int64 | `true` | Order ID |
| symbol | string | `true` | Symbol pair, for example: ethbtc |
| api_key | string | `true` | Api key |
| sign | string | `true` | Signature |

>data description

no data
<br>
>Return example
```json
{
    "code": 0,
    "msg": "success",
    "data": null
}
```

## Query all transaction pairs and precision supported by the system

`Get /open/api/common/symbols`
<br>
>Request parameters

No parameter
<br>
>data description
```json
"data": [
    {
        "symbol": symbol pair,
        "count_coin": measuring currency,
        "amount_precision": measuring currency precision,
        "base_coin": valuation currency,
        "price_precision": valuation currency precision
    }
]
```
>Return example
```json
{
    "code": 0,
    "msg": "success",
    "data": [
        {
            "symbol": "btcusdt",
            "count_coin": "btc",
            "amount_precision": 8,
            "base_coin": "usdt",
            "price_precision": 4
        },
        {
            "symbol": "ethusdt",
            "count_coin": "eth",
            "amount_precision": 4,
            "base_coin": "usdt",
            "price_precision": 4
        }
    ]
}
```

## Get the user's deal and canceled order

`Get /open/api/all_order`
<br>
>Request parameters

| **parameter** |  **type** | **needed** | **description** |
| ------- | ---------- | --------- | ------- |
| symbol | string | `true` | Symbol pair, for example: btcusdt |
| pageSize | int | false | Page size |
| page | int | false | Page number |
| api_key | string | `true` | Api key |
| sign | string | `true` | Signature |

>data description

```
"data": {
    "count": order count,
    "orderList": [
        {
            "id": order id,
            "side": trade side,
            "symbol": symbol pair,
            "type": order type, 1.limit 2.market,
            "price": price,
            "volume": volume,
            "status": order type 0.init, 1.new order 2.deal done，3.part deal, 4.canceled, 5.cancelling, 6.expired
            "deal_volume": deal volume,
            "total_price": total price,
            "fee": fee,
            "age_price": average price,
            "ts": order time (millisecond of timestamp),
            "tradeList": [  trade list,
                {
                    "id": trade id,
                    "price": trade price,
                    "volume": trade volume,
                    "direction": trade side,
                    "ts": trade time
                }
            ]
        }
    ]
}
```
>Return example

```json
{
    "code": 0,
    "msg": "success",
    "data": {
        "count": 310228,
        "orderList": [
            {
                "id": 954898,   
                "side": "BUY",      
                "symbol": "ltcbtc",     
                "type": 1,          
                "price": 0.01308999,    
                "volume": 0.099999, 
                "status": 4,
                "deal_volume": 0,   
                "total_price": 0,   
                "fee": 0,       
                "age_price": 0,     
                "ts": 152991761733, 
                "tradeList": [] 
            },
            {
                "id": 954889,
                "side": "SELL",
                "symbol": "ltcbtc",
                "type": 1,
                "price": 0.01308799,
                "volume": 0.099999,
                "status": 2,
                "deal_volume": 0.099999,
                "total_price": 0.00130888591101,
                "fee": 0,
                "age_price": 0.01308899,
                "ts": 152991757143,
                "tradeList": [  
                    {
                        "id": 433425,   
                        "price": 0.01308899,    
                        "volume": 0.099999, 
                        "direction": "SELL",    
                        "ts": 152991757140  
                    }
                ]
            }
        ]
    }
}
```

## Get the orders that the user has not completed or is trading

`Get /open/api/new_order`
<br>
>Request parameters

| **parameter** |  **type** | **needed** | **description** |
| ------ | -------- | -------- | ------ |
| symbol | string | `true` | Symbol pair, for example: btcusdt |
| pageSize | int | false | Page size |
| page | int | false | Page number |
| api_key | string | `true` | Api key |
| sign | string | `true` | Signature |


>data description

```json
"data": {
    "count": order count,
    "orderList": [
        {
            "id": order id,
            "side": order side,
            "symbol": symbol pair,
            "type": order type, 1.limit order 2.market order
            "price": price,
            "volume": volume,
            "status": order status, 0.init 1.new order 2.deal done 3.part deal 4.canceled 5.cancelling 6.expired
            "deal_volume": deal volume,
            "total_price": total price,
            "fee": fee,
            "age_price": average price,
            "ts": order time (millisecond of timestamp),
            "tradeList": [  trade list,
                {
                    "id": trade id,
                    "price": trade price,
                    "volume": trade volume,
                    "direction": trade side,
                    "ts": trade time
                }
            ]
        }
    ]
}
```
>Return example

```json
{
    "code": 0,
    "msg": "success",
    "data": {
        "count": 10,
        "orderList": [
            {
                "id": 955007,       
                "side": "SELL",     
                "symbol": "ltcbtc",     
                "type": 1,          
                "price": 0.01308099,    
                "volume": 0.099999, 
                "status": 1,    
                "deal_volume": 0,   
                "total_price": 0,       
                "fee": 0,       
                "age_price": 0,     
                "ts": 152991812844, 
                "tradeList": []     
            },
            {
                "id": 954889,
                "side": "SELL",
                "symbol": "ltcbtc",
                "type": 1,
                "price": 0.01308799,
                "volume": 0.199999,
                "status": 2,
                "deal_volume": 0.099999,
                "total_price": 0.00130888591101,
                "fee": 0,
                "age_price": 0.01308899,
                "ts": 152991757143,
                "tradeList": [
                    {
                        "id": 433425,       
                        "price": 0.01308899,    
                        "volume": 0.099999, 
                        "direction": "SELL",    
                        "ts": 152991757140  
                    }
                ]
            }
        ]
    }
}
```

## Get user's trade list

`Get /open/api/all_trade`
<br>
>Request parameters

| **parameter** |  **type** | **needee** | **description** |
| ------ | -------- | ------ | ------- |
| symbol | string | `true` | Symbol pair, for example: btcusdt |
| pageSize | int | false | Page size |
| page | int | false | Page number |
| api_key | string | `true` | Api key |
| sign | string | `true` | Signature |

>data description

```json
"data": {
    "count": 293977,
    "resultList": [
        {
            "id": trade id,
            "price": trade price,
            "volume": trade volume,
            "direction": trade side,
            "created_at": trade time
        }
    ]
}
```
>Return example

```
{
    "code": 0,
    "msg": "success",
    "data": {
        "count": 293977,
        "resultList": [
            {
                "id": 294020,       
                "price": 0.01641,       
                "volume": 0.01,         
                "direction": "BUY",     
                "created_at": 152674785388  
            },
            {
                "id": 294019,
                "price": 0.016404,
                "volume": 0.01,
                "direction": "BUY",
                "created_at": 152674769427
            }
        ]
    }
}
```

## Get Kline records

`Get /open/api/get_records`
<br>
>Request parameters

| **parameter** |  **type** | **needed** | **description** |
| ------- | ---------- | --------- | ------ |
| symbol | string | `true` | 市场标记，例：btcusdt |
| period | string | `true` | k线时间刻度，见下 |
| size | int | false | 请求出数据量，范围[1,2000] 默认150 |

- period value
 1min
5min
15min
30min
60min
2hour
4hour
6hour
12hour
1day
1week
1month

>data description

```json
"data": [
    {
        "id": kline id,
        "amount": amount,
        "vol": volume,
        "open": open price,
        "close": close price,
        "high": highest price,
        "low": lowest price
    }
]
```
>Return example

```json
{
    "code": 0,
    "msg": "success",
    "data": [
        {
            "id": 1529920380,       
            "amount": 10.21281696,  
            "vol": 1.2987000000000002,  
            "open": 7.8649,     
            "close": 7.8653,        
            "high": 7.8674,     
            "low": 7.8614       
        },
        {
            "id": 1529920440,
            "amount": 7.07179113,
            "vol": 0.8991,
            "open": 7.8641,
            "close": 7.8698,
            "high": 7.8698,
            "low": 7.862
        }
    ]
}
```

## Get current market ticker

`Get /open/api/get_ticker`
<br>
>Request parameters

| **parameter** |  **type** | **needed** | **description** |
| ------- | --------- | ------ | ------------ |
| symbol | string | `true` | Symbol pair, for example: btcusdt |

>data description

```json
"data": {
    "time": time,
    "open": open price of 24 hours,
    "close":  close price of 24 hours,
    "high": highest price,
    "low": lowest price,
    "vol": volume,
    "buy": [
        first buy price,
        first buy volume
    ],
    "sell": [
        first sell price,
        first sell volume
    ]
}
```
>Return example

```json
{
    "code": 0,
    "msg": "success",
    "data": {
        "time": 1529920938122,      
        "open": "9.3090",       
        "close": "7.9059",      
        "high": "9.3090",           
        "low": "7.6399",        
        "vol": "37741.0180",        
        "buy": [
            "7.9017",           
            "0.0999"            
        ],
        "sell": [
            "7.9059",           
            "0.0999"            
        ]
    }
}
```

## Get current market trades

`Get /open/api/get_trades`
<br>
>Request parameters

| **parameter** |  **type** | **needed** | **description** |
| ------- | --------- | ----- | -------------- |
| symbol | string | `true` | Symbol pair, for example: btcusdt |
| size | int | false | Request data size, range [1,200] default 100 |

>data description

```json
"data": [
    {
        "id": trade id,
        "price": trade price,
        "volume": trade volume,
        "direction": trade side,
        "ts": trade time
    }
]
```
>Return example

```json
{
    "code": 0,
    "msg": "success",
    "data": [
        {
            "id": 3103714,      
            "price": 7.8946,    
            "volume": 0.0999,       
            "direction": "SELL",        
            "ts": 1529921032304     
        },
        {
            "id": 3103713,
            "price": 7.8939,
            "volume": 0.0999,
            "direction": "SELL",
            "ts": 1529921029961
        },
        {
            "id": 3103712,
            "price": 7.8925,
            "volume": 0.0999,
            "direction": "SELL",
            "ts": 1529921027764
        }
    ]
}
```

## Query market depth of asks and bids

`Get /open/api/market_dept`
<br>
>Request parameters

| **parameter** |  **type** | **needed** | **description** |
| ------- | --------- | ---- | -------------- |
| symbol | string | `true` | Symbol pair, for example: btcusdt |
| type | string | `true` | depth type: step0, step1, step2(Merging depth 0-2); The highest precision when step0 |

>data description

```json
"data": {
    "asks": [
        [
            price,
            volume
        ]
    ],
    "bids": [
        [
            price,
            volume
        ]
    ]
}
```
>Return example

```json
{
    "code": 0,
    "msg": "success",
    "data": {
        "asks": [           
            [
                9.3119,     
                25.2012     
            ],
            [
                9.3121,
                93.2897
            ]
        ],
        "bids": [           
            [
                8.12,       
                0.2997      
            ],
            [
                8.1199,
                0.1998
            ]
        ]
    }
}
```
## Get the newest trade price of eath symbol pairs

`Get /open/api/market`
<br>
>Request parameters

no parameter
<br>
>data description

<br>
>Return example

```json
{
    "code": 0,
    "msg": "success",
    "data": {
        "avhbtc": "0.02000000",
        "avhusdt": "0.0100",
        "bchbtc": "0.12288899",
        "bchusdt": "760.4799",
        "btcusdt": "6189.6999",
        "eosbtc": "0.00130658",
        "eoseth": "0.02700000",
        "eosusdt": "8.0815",
        "etcbtc": "0.00249199",
        "etcusdt": "15.3999",
        "ethbtc": "0.07396799",
        "ethusdt": "457.9999",
        "icxbtc": "0.00031108",
        "icxusdt": "1.6261",
        "ltcbtc": "0.01315399",
        "ltcusdt": "81.3299",
        "xrpbtc": "0.00007843",
        "xrpusdt": "0.4853"
    }
}
```

## Get the order information

`Get /open/api/order_info`
<br>
>Request parameters

| **parameter** |  **type** | **needed** | **description** |
| ------- | ------- | ----- | ----------- |
| symbol | string | `true` | Symbol pair, for example: btcusdt |
| order_id | int64 | `true` | Order ID |
| api_key | string | `true` | Api key |
| sign | string | `true` | Signature |

>data description

```json
"data": {
    "order_info": {
        "id": order id,
        "side": order side,
        "symbol": symbol,
        "type": order type: 1.limit order 2.market order
        "price": price,
        "volume": volume,
        "status": order status: 0.init 1.new order 2.deal done 3.part deal 4.canceled 5.cancelling 6.expired
        "deal_volume": deal volume,
        "total_price": total price,
        "fee": fee,
        "age_price": average price,
        "ts": order time
    },
    "trade_list": [
        {
            "id": trade id,
            "price": trade price,
            "volume": trade volume,
            "direction": trade side,
            "ts": trade time
        }
    ]
}
```
>Return example

```json
{
    "code": 0,
    "msg": "success",
    "data": {
        "order_info": {
            "id": 900,          
            "side": "BUY",      
            "symbol": "ltcbtc",     
            "type": 1,      
            "price": 0.017006,      
            "volume": 0.01,     
            "status": 2,            
            "deal_volume": 0.01,        
            "total_price": 0.00017006,  
            "fee": 0,           
            "age_price": 0.017006,  
            "ts": 152401889365      
        },
        "trade_list": [         
            {
                "id": 442,          
                "price": 0.017006,      
                "volume": 0.01,     
                "direction": "SELL",    
                "ts": 152401889435  
            }
        ]
    }
}
```

## Query asset balance 

`Get /open/api/user/account`
<br>
>请求参数

| **参数** |  **参数类型** | **必填** | **说明** |
| ------ | ------ | ------ | ------- |
| api_key | string | `true` | api_key |
| sign | string | `true` | 签名 |

>data description

```json
"data": {
    "coin_list": [
        {
            "coin": coin,
            "normal": normal balance,
            "locked": locked balance
        },
    ]
}
```
>Return example

```json
{
    "code": 0,
    "msg": "success",
    "data": {
        "coin_list": [
            {
                "coin": "btc",              
                "normal": 9998982.75249555, 
                "locked": 1012.2169556020048        
            },
            {
                "coin": "eth",
                "normal": 9999999.920856,
                "locked": 0.01
            },
            {
                "coin": "eos",
                "normal": 3026200.663839374,
                "locked": 5817883.48498
            },
            {
                "coin": "usdt",
                "normal": 15536399.907653771,
                "locked": 7786583.007629702
            }
        ]
    }
}
```