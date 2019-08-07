# KlineApi
## Request description
 
- request address
    wss://ws.dcoin.com/kline-api/ws (wss://ws.dcoinpro.com/kline-api/ws for china user)
- All returned data uses gzip compression

<br>

 - Request parameters

| parameter | type | description |
| ---- | ---- | --- |
| event | string | Request Type: `sub:Subscribe` `unsub: Unsubscribe ``req: Request` |
| params | struct | Each function for details | 

## Subscribe - the first 24 hours market ticker

>params description

| ~parameter | ~type | ~description |
| ---- | ------ | ------------ |
| channel | string | format: `market_$coin$base_ticker` |
| cb_id | string | Callback id, user-defined |

>Request example
```json
{
    "event": "sub",
    "params": {
        "channel": "market_eosusdt_ticker",
        "cb_id": "user-defined"
    }
}
```
<br>

>Return to subscription status (1 time) example
```json
{
"event_rep": "subed",
"channel": "market_eosusdt_ticker",
"cb_id": "user-defined",
"ts": 1506584998239,
"status ": "ok"
}
```
<br>

>Continuous return subscription message example
```json
{
 "channel":"market_$coin$base_ticker",//Subscribe to the symbol pair for the market ticker $coin$base for btckrw, etc.
 "ts":1506584998239,//request time
 "tick":{
 "id":1506584998,//Redundant, no practical, time stamp
 "amount":123.1221,//trade amount
 "vol":1212.12211,//volume
 "open":2233.22,//open price
 "close":1221.11,//close price
 "high":22322.22,//highest price
 "low":2321.22,//lowest price
 "rose":-0.2922,//rose
 "ts":1506584998239//Data generation time
 }
}
```
<br>

>Unsubscribe request example
```json
{
    "event":"unsub",
    "params":{
        "channel":"market_eosusdt_ticker"
    }
}
```

## Subscription - increase list (24 hours market ranked by increase)
>params description

| ~parameter | ~type | ~description |
| ------ | ----- | -------------- |
| channel | string | `market_sorted_ticker` |
| cb_id | string | Callback id, user-defined |


>Request example
```json
{
    "event": "sub",
    "params": {
        "channel": "market_sorted_ticker",
        "cb_id": "user-defined"
    }
}
```
<br>

>Return to subscription status (1 time) example
```json
{
"event_rep": "subed",
"channel": "market_sorted_ticker",
"cb_id": "user-defined",
"ts": 1506584998239,
"status ": "ok"
}
```
<br>

>Continuous return subscription message example
```json
{
    "cb_id": "Dcoin",
    "channel": "market_sorted_ticker",
    "ticks": [
        {
            "symbol": "avhbtc",
            "data": {
                "id": 1531817100344,
                "amount": "0.00000000",
                "vol": "0.000",
                "open": "0.00000000",
                "close": "0.00000000",
                "exRate": {
                    "USD": "0",
                    "CNY": "0",
                    "KRW": "0",
                    "JPY": "0"
                },
                "high": "0.00000000",
                "low": "0.00000000",
                "rose": "0.0000",
                "ts": 1531817100344
            }
        },
        {
            "symbol": "avhusdt",
            "data": {
                "id": 1531817100317,
                "amount": "0.0000",
                "vol": "0.000",
                "open": "0.0000",
                "close": "0.0000",
                "exRate": {
                    "USD": "0",
                    "CNY": "0",
                    "KRW": "0",
                    "JPY": "0"
                },
                "high": "0.0000",
                "low": "0.0000",
                "rose": "0.0000",
                "ts": 1531817100317
            }
        }
    ],
    "ts": 1531817315114
}
```
<br>

>Unsubscribe request example
```json
{
    "event":"unsub",
    "params":{
        "channel":"market_sorted_ticker"
    }
}
```

## Subscription - depth market
>params description

| ~parameter | ~type | ~description |
| ------- | ------ | ---------------------------- |
| channel | string | Format: `market_$coin$base_depth_step[0-2]` |
| cb_id | string | Callback id, user-defined |
| asks | int | The number of sellers requested |
| bids | int | The number of purchases requested |


>Request example
```json
{
    "event":"sub",
    "params":{
        "channel":"market_ltcusdt_depth_step0",
        "cb_id":"",
        "asks":150,
        "bids":150
    }
}
```
<br>

>Return to subscription status (1 time) example
```json
{
    "event_rep":"sub",//event information
    "channel":"market_ltcusdt_depth_step0",//channel information
    "cb_id":"",//callback id
    "ts":"1530698688411",//time stamp
    "status":"ok"//subscribe status
}
```
<br>

>Continuous return subscription message example
```json
{
    "channel":"market_ltcusdt_depth_step0",
    "ts":1530698473461, //time stamp
    "tick":{
        "asks":[
            ["85.2800","0.1000","0.1000"],//[price, volume, amount]
            ["85.3100","0.2000","0.3000"],
            ["85.3800","0.5000","0.8000"]
        ],
        "buys":[
            ["85.1400","0.1000","0.1000"]
        ]
    }
}
```
<br>

>Unsubscribe request example
```json
{
    "event":"unsub",
    "params":{
        "channel":"market_ltcusdt_depth_step0"
    }
}
```

## Subscribe - Real-Time transaction information
>params description

| ~parameter | ~type | ~description |
| ----- | ------- | ------------------------------- |
| channel | string | Format: `market_$coin$base_trade_ticker` |
| cb_id | string | Callback id, user-defined |

>Request example
```json
{
    "event":"sub",
    "params":{
        "channel":"market_ltcusdt_trade_ticker",
        "cb_id":""
    }
}
```
<br>

>Return to subscription status (1 time) example
```json
{
    "event_rep":"sub",
    "channel":"market_ltcusdt_trade_ticker",
    "cb_id":"",
    "ts":"1530759764339",
    "status":"ok"
}
```
<br>

>Continuous return subscription message example
```json
{
    "channel":"market_ltcusdt_trade_ticker",
    "ts":1530760100311,
    "tick":{
        "data":[
            {
                "id":479027,//trade id
                "side":"BUY",//trade side
                "price":"85.6700",//price
                "vol":"0.1000",//volume
                "amount":"8.5670",//amount
                "ts":1530760099684,//data generate time
                "ds":"2018-07-05 11:08:19"
            }
        ]
    }
}
```
<br>

>Unsubscribe request example
```json
{
    "event":"unsub",
    "params":{
        "channel":"market_ltcusdt_trade_ticker"
    }
}
```

## Subscribe - Kline market
>params description

| ~parameter | ~type | ~description |
| ----- | ------- | --------------------------- |
| channel | string | Format: `market_$coin$base_kline_$period` |
| cb_id | string | Callback id, user-defined |


 - period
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

>Request example
```json
{
    "event":"sub",
    "params":{
        "channel":"market_ltcusdt_kline_1min",
        "cb_id":""
    }
}
```
<br>

>Return to subscription status (1 time) example
```json
{
    "event_rep":"sub",
    "channel":"market_ltcusdt_kline_1min",
    "cb_id":"",
    "ts":"1530760829996",
    "status":"ok"
}
```
<br>

>Continuous return subscription message example
```json
{
    "channel":"market_ltcusdt_kline_1min",
    "ts":1530760100340,
    "tick":{
        "id":1530760080,//time stamp of start
        "high":85.67,//highest price
        "low":85.67,//lowest price
        "open":85.67,//open price
        "close":85.67,//close price
        "vol":0.1,//volume
        "amount":8.567//amount
    }
}
```
<br>

>Unsubscribe request example
```json
{
    "event":"unsub",
    "params":{
        "channel":"market_ltcusdt_kline_1min"
    }
}
```

## Request transaction history data
>params description

| ~parameter | ~type | ~description |
| ----- | ----- | ------------------------- |
| channel | string | Format: `market_$coin$base_trade_ticker` |
| cb_id | string | Callback id, user-defined |
| top | int | Requested data volume |

>Request example
```json
{
    "event":"req",
    "params":{
        "channel":"market_ltcusdt_trade_ticker",
        "cb_id":"",
        "top":2
    }
}
```
<br>

>Return message example
```json
{
    "event_rep":"req",
    "channel":"market_ltcusdt_trade_ticker",
    "cb_id":"",
    "ts":1530761527872,
    "status":"ok",
    "ds":"2018-07-05 11:32:07",
    "data":[
        {
            "id":479047,//trade id
            "side":"SELL",//trade side
            "price":"85.0500",//trade price
            "vol":"0.1000",//trade volume
            "amount":"8.5050",//trade amount
            "ts":1530761516396,//data time
            "ds":"2018-07-05 11:31:56"
        },
        {
            "id":479046,
            "side":"SELL",
            "price":"85.0500",
            "vol":"0.1000",
            "amount":"8.5050",
            "ts":1530761516396,
            "ds":"2018-07-05 11:31:56"
        }
    ],
    "top":2
} 
```
<br>

## Request kline history data
>params description

| ~parameter | ~type | ~description |
| ----- | ------ | ------------------------------------ |
| channel | string | Format: `market_$coin$base_kline_$period` |
| cb_id | string | Callback id, user-defined |
| since | int64 | Kline start time |

 - since
Since the default returns the latest 300, when there is a value, it returns a maximum of 1 hour data larger than since, and has a strong check, which cannot be earlier than the current 1 hour.

 - period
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

>Request example
```json
{
    "event":"req",
    "params":{
        "channel":"market_ltcusdt_kline_1min",
        "cb_id":"",
        "since":1530762218
    }
}
```
<br>

>Return message example
```json
{
    "event_rep":"rep",
    "channel":"market_ltcusdt_kline_1min",
    "cb_id":"",
    "ts":1530762373971,
    "status":"ok",
    "data":[
        {
            "id":1530706500,//start time
            "amount":0,//amount
            "vol":0,//volume
            "open":86.16,//open price
            "close":86.16,//close price
            "high":86.16,//highest price
            "low":86.16//lowest price
        },
        {
            "id":1530706560,
            "amount":0,
            "vol":0,
            "open":86.16,
            "close":86.16,
            "high":86.16,
            "low":86.16
        }
    ]
}
```