**REST行情、交易API**
---

**接口说明**

通过接口获取市场行情、下单、撤单等操作

**请求说明：**

接口列表中需要验签的接口都需要添加公共请求参数

公共参数列表：

参数名称 | 是否必填|数据类型|说明
---|---|---|---
accessKey| Y|String|API中申请的key
timesTamp | Y|number|请求时间戳精确到秒（UTC时间）
sign| Y|String|加密生成的字符串

**加密方法：**

1、按照ASCLL码对请求参数名进行排序，sign字段不在加密范围内，例如：
请求参数：

>     {"accessKey":"1111111",
>     "timesTamp":13656365365,
>     "id":"1",
>     "sign":"gasdjhasgdjhasjdasjhdg"}

2、这些字段会被排序为：
> accessKey="1111111"&id="1"&timesTamp=13656365365

3、对排序后字符进行HmacSHA256加密

4、sign=BASE64(HmacSHA256(排序后字符+secretKey))

**接口地址：**

TEST：https://api.toall-ex.com:8181/

PROD:https://api.alltoex.com/


**接口列表**

接口数据类型 | 请求方法 | 类型 | 描述 |是否需要验签  
---|---|---|---|--
市场行情| /tradeFloat | get  |  24H交易情况|否
市场行情| /handicapPrice | post |盘口信息|否 
市场行情| /allTradeLogs | post |最新成交记录|否 
市场行情| /order/create | post |下单|是 
市场行情| /order/cancel | post |撤单|是 
市场行情|  | post |当前委托|是 
市场行情|  | post |历史委托|是 

**24H交易情况**

请求参数

无

返回参数

参数名称 | 是否必填|数据类型|描述|取值范围
---|--- | --- | --- |---
result | 是 |boolean|请求处理结果|true/ false
message |否  |String|错误提示|
data |是  |array|返回数据|

data说明：

>       data: [ {
>             "tradeAmount":12051438.99030247,//成交额
>             "tradeNum":1623.41948078,//成交数量
>             "minPrice":7353.2,//最低价
>             "name":"BTC/USDT",//交易对名字
>             "floatRate":1.59,//浮动百分比（单位%）
>             "maxPrice":7553.1,//最高成交价
>             "tradePrice":7471.15//平均成交价
>         },
>         {
>             "tradeAmount":376391.89711479,
>             "tradeNum":812.17414121,
>             "minPrice":452.15,
>             "name":"ETH/USDT",
>             "floatRate":2.41,
>             "maxPrice":496.3,
>             "tradePrice":464.15
>         },
>         {
>             "tradeAmount":0,
>             "tradeNum":0,
>             "minPrice":0,
>             "name":"ATT/USDT",
>             "floatRate":0,
>             "maxPrice":0,
>             "tradePrice":0
>         }
>     ]

**盘口信息：**

请求参数:


参数名称 | 是否必填|数据类型|描述|取值范围
---|--- | --- | --- |---
tradePairName |是|Stirng|交易对名字|BTC/USDT、ETH/USDT、ATT/USDT

返回参数：

参数名称 | 是否必填|数据类型|描述|取值范围
---|--- | --- | --- |---
result | 是 |boolean|请求处理结果|true/ false
message |否  |String|错误提示|
data |是  |object|返回数据|

data说明：


>        "data":{ "buyTrade":[
>             {
>                 "amount":1882.5375,//总价值
>                 "balanceNum":0.25,//挂单量
>                 "price":7530.15,//挂单价格
>                 "type":"买1价"
>             },
>             {
>                 "amount":106.71087,
>                 "balanceNum":0.0142,
>                 "price":7514.85,
>                 "type":"买2价"
>             },
>             {
>                 "amount":80.6513375,
>                 "balanceNum":0.01075,
>                 "price":7502.45,
>                 "type":"买3价"
>             },
>             {
>                 "amount":418.7764,
>                 "balanceNum":0.056,
>                 "price":7478.15,
>                 "type":"买4价"
>             },
>             {
>                 "amount":373.6575,
>                 "balanceNum":0.05,
>                 "price":7473.15,
>                 "type":"买5价"
>             },
>             {
>                 "amount":33.615675,
>                 "balanceNum":0.0045,
>                 "price":7470.15,
>                 "type":"买6价"
>             },
>             {
>                 "amount":448.197,
>                 "balanceNum":0.06,
>                 "price":7469.95,
>                 "type":"买7价"
>             }
>         ],
>         "sellTrade":[
>             {
>                 "amount":7.53815,
>                 "balanceNum":0.001,
>                 "price":7538.15,
>                 "type":"卖3价"
>             },
>             {
>                 "amount":2.2608468,
>                 "balanceNum":0.0003,
>                 "price":7536.156,
>                 "type":"卖2价"
>             },
>             {
>                 "amount":37.67825,
>                 "balanceNum":0.005,
>                 "price":7535.65,
>                 "type":"卖1价"
>             }
>         ]

**最新成交记录**

请求参数：

参数名称 | 是否必填|数据类型|描述|取值范围
---|--- | --- | --- |---
tradePairName |是|Stirng|交易对名字|BTC/USDT、ETH/USDT、ATT/USDT
 start|是  |number|起始条数|
 length|是  |number|请求数据条数|

返回参数：

参数名称 | 是否必填|数据类型|描述|取值范围
---|--- | --- | --- |---
tradePairName | 是 |boolean|交易对明|true/ false
message |否  |String|错误提示|
data |是  |array|返回数据|
recordsTotal |是  |number|总条数|
recordsFiltered |是  |number|总条数|

data说明：


>        "data": [{
>             "id":1593,
>             "tradeType":"B",//交易类型B:买入，S:卖出
>             "tradePrice":7524.15,//成交价格
>             "tradeNum":0.1242,//成交数量
>             "tradeAmount":934.49943,//成交总额
>             "createTime":1532273961//成交时间
>         },
>         {
>             "id":1592,
>             "tradeType":"B",
>             "tradePrice":7524.15,
>             "tradeNum":0.1242,
>             "tradeAmount":934.49943,
>             "createTime":1532273952
>         },
>         {
>             "id":1591,
>             "tradeType":"S",
>             "tradePrice":7513.15,
>             "tradeNum":0.1758,
>             "tradeAmount":1320.81177,
>             "createTime":1532273483
>         },
>         {
>             "id":1589,
>             "tradeType":"B",
>             "tradePrice":7530.15,
>             "tradeNum":0.21,
>             "tradeAmount":1581.3315,
>             "createTime":1532273342
>         },
>         {
>             "id":1590,
>             "tradeType":"B",
>             "tradePrice":7514.85,
>             "tradeNum":0.0142,
>             "tradeAmount":106.71087,
>             "createTime":1532273342
>         },
>         {
>             "id":1588,
>             "tradeType":"B",
>             "tradePrice":7530.15,
>             "tradeNum":0.04,
>             "tradeAmount":301.206,
>             "createTime":1532273316
>         },
>         {
>             "id":1586,
>             "tradeType":"S",
>             "tradePrice":7517.48,
>             "tradeNum":0.7,
>             "tradeAmount":5262.236,
>             "createTime":1532272698
>         },
>         {
>             "id":1587,
>             "tradeType":"S",
>             "tradePrice":7518.15,
>             "tradeNum":0.05,
>             "tradeAmount":375.9075,
>             "createTime":1532272698
>         },
>         {
>             "id":1585,
>             "tradeType":"S",
>             "tradePrice":7517.48,
>             "tradeNum":0.1,
>             "tradeAmount":751.748,
>             "createTime":1532272687
>         },
>         {
>             "id":1583,
>             "tradeType":"S",
>             "tradePrice":7516.48,
>             "tradeNum":0.05,
>             "tradeAmount":375.824,
>             "createTime":1532272676
>         }
>     ]

**下单**

请求参数：

参数名称 | 是否必填|数据类型|描述|取值范围
---|--- | --- | --- |---
tradePairName |是|Stirng|交易对名字|BTC/USDT、ETH/USDT、ATT/USDT
 price|是  |number|委托单价|
 number|是  |number|委托数量|
 tradetype|是  |String|交易类型|B:买入，S：卖出
 

返回参数：

参数名称 | 是否必填|数据类型|描述|取值范围
---|--- | --- | --- |---
result | 是 |boolean|交易对明|true/ false
message |是  |String|错误提示|

**撤单**

请求参数：

参数名称 | 是否必填|数据类型|描述|取值范围
---|--- | --- | --- |---
tradePairName |是|Stirng|交易对名字|BTC/USDT、ETH/USDT、ATT/USDT
 tradeId|是  |number|交易id|

 

返回参数：

参数名称 | 是否必填|数据类型|描述|取值范围
---|--- | --- | --- |---
result | 是 |boolean|交易对明|true/ false
message |是  |String|错误提示|






 





    
























