
    
**简要描述：** 

- 1、获取所有币种行情


**请求URL：** 
- ` http://xx.com/api/ticker/getAllCoin `
  
**请求方式：**
- POST 

**参数：** 

无

 **返回示例**

``` 
  {
    "error": 0,
    "msg": "",
    "data": {
        "bbc_eth": {
            "last": 0.000245,
            "buy": 0.000245,
            "sell": 0.000499,
            "turnover": 0,
            "volume": 0,
            "min": 0.000245,
            "max": 0.000245,
            "change": 0
        },
        "btc_eth": {
            "last": 0,
            "buy": 0,
            "sell": 0,
            "turnover": 0,
            "volume": 0,
            "min": 0,
            "max": 0,
            "change": 0
        }
    }

```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|交易币_对标币(市场) |string   |交易市场(如:eth_btc)  |
|last  |double   |最新成交价  |
|buy |double   |买一价  |
|sell |double   |卖一价  |
|turnover |double   |成交额  |
|volume |double   |成交量  |
|min |double   |最低价  |
|max |double   |最高价  |
|change |double   |涨跌幅  |

 **备注** 

- 更多返回错误代码请看首页的错误代码描述


