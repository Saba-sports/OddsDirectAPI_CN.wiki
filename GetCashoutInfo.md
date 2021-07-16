此API用于获取实时兑现相关信息

## Request
```http request
GET  /cashout/{version}/GetCashoutInfo?transId=123456
Accept: application/json
Authorization: Bearer {JWT token}
```
| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
| transId | long | Yes |沙巴注单号码|

## Response
```
{    
    "priceInfo": PriceInfo[] 
} 
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|priceInfo|PriceInfo array|实时兑现信息列表|

### **PriceInfo**
```
[
    {
        "key": string,
        "transId": long,
        "cashoutEnabled": bool,
        "minStake": int,
        "maxStake": int,
        "cashoutRate": decimal
    }
]
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
| key | string | 实时兑现信息的识别码 |
| transId | long | 沙巴注单号码|
| cashoutEnabled | bool | 當前是否支持实时兑现|
| minStake | int | 最低实时兑现注額|
| maxStake | int | 最高实时兑现注額|
| cashoutRate| decimal | 实时兑现率|

