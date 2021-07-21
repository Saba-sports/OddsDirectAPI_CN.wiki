这个API是用来将注单卖回的。

## Request
```http request
POST  /cashout/{version}/SellBack?transId=123456&sellStake=10&cashoutRate=0.7&key=xxxxx
Accept: application/json
Authorization: Bearer {JWT token}
```
| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
| transId | long | Yes | 沙巴注单号码 |
| sellStake | int | Yes | 欲兑现的注额 |
| cashoutRate | decimal | Yes | 实时兑现率,從`/GetCashoutInfo`获取|
| key | string | Yes | 实时兑现信息的识别码,從`/GetCashoutInfo`获取 |

## Response
```
{    
    "transId": long,
    "sellingStatus":  int,
    "soldStake": decimal,
    "paid":decimal,
    "cashoutInfomation":PriceInfo
} 
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
| transId | long | 沙巴注单号码 |
| sellingStatus | int | 兑现票据的状态。<br>0：Waiting, 1：Accept, 2：Reject, 3：Void, 4：New Offer|
| soldStake | decimal | 兑现的注额 |
| paid | decimal | 兑现的金额 |
| cashoutInfomation | PriceInfo |当sellingStatus为4时,提供新的cashout资讯|

### **PriceInfo**
```
{
    "key": string,
    "transId": long,
    "cashoutEnabled": bool,
    "minStake": int,
    "maxStake": int,
    "cashoutRate": decimal
}
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
| key | string | 实时兑现信息的识别码 |
| transId | long | 沙巴注单号码|
| cashoutEnabled | bool | 當前是否支持实时兑现|
| minStake | int | 最低实时兑现注額|
| maxStake | int | 最高实时兑现注額|
| cashoutRate| decimal | 实时兑现率|
