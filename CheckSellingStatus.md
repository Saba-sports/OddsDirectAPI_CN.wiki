该API用于获取兑现票据的状态。

## Request
```http request
GET  /cashout/{version}/CheckSellingStatus?transId=123456
Accept: application/json
Authorization: Bearer {JWT token}
```
| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
| transId | long | Yes | 沙巴注单号码 |

## Response
```
{    
    "transId": long,
    "sellingStatus": int,
    "soldStake": decimal,
    "paid":decimal,
} 
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
| transId | long | 沙巴注单号码 |
| sellingStatus | int | 兑现票据的状态<br>0：Waiting, 1：Accept, 2：Reject, 3：Void|
| soldStake | decimal | 兑现的注额 |
| paid | decimal | 兑现的金额 |

