# KlineApi
## 请求说明
 
- 请求地址
    wss://ws.dcoin.com/kline-api/ws
- 所有返回数据使用了gzip压缩 

所有返回数据使用了gzip压缩 
<br>

 - 请求参数

| 参数 | 类型 | 说明 |
| ---- | ---- | --- |
| event | string | 请求类型 `sub:订阅` `unsub:取消订阅` `req:请求` |
| params | struct | 具体见各功能 | 

## 订阅-前24小时行情

>params参数说明

| ~参数 | ~类型 | ~说明 |
| ---- | ------ | ------------ |
| channel | string | 格式为`market_$coin$base_ticker` |
| cb_id | string | 回调id，用户自定义 |

>请求示例
```json
{
	"event": "sub",
	"params": {
		"channel": "market_eosusdt_ticker",
		"cb_id": "自定义"
	}
}
```
<br>

>返回订阅状态（1次）示例
```json
{
"event_rep": "subed",
"channel": "market_eosusdt_ticker",
"cb_id": "自定义",
"ts": 1506584998239,
"status ": "ok"
}
```
<br>

>持续返回订阅消息示例
```json
{
 "channel":"market_$coin$base_ticker",//订阅的交易对行情$coin$base表示btckrw等
 "ts":1506584998239,//请求时间
 "tick":{
 "id":1506584998,//冗余，无实际意义，时间戳
 "amount":123.1221,//交易额
 "vol":1212.12211,//交易量
 "open":2233.22,//开盘价
 "close":1221.11,//收盘价
 "high":22322.22,//最高价
 "low":2321.22,//最低价
 "rose":-0.2922,//涨幅
 "ts":1506584998239//数据产生时间
 }
}
```
<br>

>取消订阅请求示例
```json
{
	"event":"unsub",
	"params":{
		"channel":"market_eosusdt_ticker"
	}
}
```

## 订阅-涨幅榜(24小时行情按涨幅排序)
>params参数说明

| ~参数 | ~类型 | ~说明 |
| ------ | ----- | -------------- |
| channel | string | `market_sorted_ticker` |
| cb_id | string | 回调id，用户自定义 |


>请求示例
```json
{
	"event": "sub",
	"params": {
		"channel": "market_sorted_ticker",
		"cb_id": "自定义"
	}
}
```
<br>

>返回订阅状态（1次）示例
```json
{
"event_rep": "subed",
"channel": "market_sorted_ticker",
"cb_id": "自定义",
"ts": 1506584998239,
"status ": "ok"
}
```
<br>

>持续返回订阅消息示例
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

>取消订阅请求示例
```json
{
	"event":"unsub",
	"params":{
		"channel":"market_sorted_ticker"
	}
}
```

##订阅-深度盘口
>params参数说明

| ~参数 | ~类型 | ~说明 |
| ------- | ------ | ---------------------------- |
| channel | string | 格式为`market_$coin$base_depth_step[0-2]` |
| cb_id | string | 回调id，用户自定义 |
| asks | int | 请求的卖出的个数 |
| bids | int | 请求的买入的个数 |


>请求示例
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

>返回订阅状态（1次）示例
```json
{
    "event_rep":"sub",//请求的event信息
    "channel":"market_ltcusdt_depth_step0",//请求的channel信息
    "cb_id":"",//回调id
    "ts":"1530698688411",//时间戳
    "status":"ok"//订阅状态
}
```
<br>

>持续返回订阅消息示例
```json
{
	"channel":"market_ltcusdt_depth_step0",
	"ts":1530698473461,	//时间戳
	"tick":{
		"asks":[	//卖盘
			["85.2800","0.1000","0.1000"],//[价格，数量，累计]
			["85.3100","0.2000","0.3000"],
			["85.3800","0.5000","0.8000"]
		],
		"buys":[	//买盘
			["85.1400","0.1000","0.1000"]
		]
	}
}
```
<br>

>取消订阅请求示例
```json
{
	"event":"unsub",
	"params":{
		"channel":"market_ltcusdt_depth_step0"
	}
}
```

##订阅-实时成交信息
>params参数说明

| ~参数 | ~类型 | ~说明 |
| ----- | ------- | ------------------------------- |
| channel | string | 格式为`market_$coin$base_trade_ticker` |
| cb_id | string | 回调id，用户自定义 |

>请求示例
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

>返回订阅状态（1次）示例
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

>持续返回订阅消息示例
```json
{
	"channel":"market_ltcusdt_trade_ticker",
	"ts":1530760100311,
	"tick":{
		"data":[
			{
				"id":479027,//交易id
				"side":"BUY",//买卖方向
				"price":"85.6700",//成交价格
				"vol":"0.1000",//成交数量
				"amount":"8.5670",//成交总价
				"ts":1530760099684,//数据产生时间
				"ds":"2018-07-05 11:08:19"
			}
		]
	}
}
```
<br>

>取消订阅请求示例
```json
{
	"event":"unsub",
	"params":{
		"channel":"market_ltcusdt_trade_ticker"
	}
}
```

##订阅-K线行情
>params参数说明

| ~参数 | ~类型 | ~说明 |
| ----- | ------- | --------------------------- |
| channel | string | 格式为`market_$coin$base_kline_$period` |
| cb_id | string | 回调id，用户自定义 |


 - period参数值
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

>请求示例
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

>返回订阅状态（1次）示例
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

>持续返回订阅消息示例
```json
{
	"channel":"market_ltcusdt_kline_1min",
	"ts":1530760100340,
	"tick":{
		"id":1530760080,//时间刻度起始值
		"high":85.67,//最高价
		"low":85.67,//最低价
		"open":85.67,//开盘价
		"close":85.67,//收盘价
		"vol":0.1,//交易量
		"amount":8.567//交易额
	}
}
```
<br>

>取消订阅请求示例
```json
{
	"event":"unsub",
	"params":{
		"channel":"market_ltcusdt_kline_1min"
	}
}
```

## 请求-成交历史数据
>params参数说明

| ~参数 | ~类型 | ~说明 |
| ----- | ----- | ------------------------- |
| channel | string | 格式为`market_$coin$base_trade_ticker` |
| cb_id | string | 回调id，用户自定义 |
| top | int | 请求的数据量 |

>请求示例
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

>返回消息示例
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
			"id":479047,//交易id
			"side":"SELL",//买卖方向
			"price":"85.0500",//成交价格
			"vol":"0.1000",//成交数量
			"amount":"8.5050",//成交总额
			"ts":1530761516396,//数据产生时间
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

## 请求-K线历史数据
>params参数说明

| ~参数 | ~类型 | ~说明 |
| ----- | ------ | ------------------------------------ |
| channel | string | 格式为`market_$coin$base_kline_$period` |
| cb_id | string | 回调id，用户自定义 |
| since | int64 | k线起始时间 |

 - since
nce缺省时返回最新300条，有值时返回大于since的最多1小时数据，since有强校验，不能早于当前1小时

 - period参数值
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

>请求示例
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

>返回消息示例
```json
{
	"event_rep":"rep",
	"channel":"market_ltcusdt_kline_1min",
	"cb_id":"",
	"ts":1530762373971,
	"status":"ok",
	"data":[
		{
			"id":1530706500,//时间起始刻度值
			"amount":0,//交易额
			"vol":0,//交易量
			"open":86.16,//开盘价
			"close":86.16,//收盘价
			"high":86.16,//最高价
			"low":86.16//最低价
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