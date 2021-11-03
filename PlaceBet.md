此API用于单注注单的下注

## **Request**
```http request
POST /betting/{version}/PlaceBet?VendorTransId=123456&SportType=2&MarketId=312477279&Price=6.25&Point=0.0&Key=h&Stake=10&oddsType=4
Content-Type: application/json
Authorization: Bearer {JWT token}
```

| Parameter | Format |Length| Mandatory | Description |
| ------ | ------ | ------ |------ | ------ |
|VendorTransId|string|50|Yes|厂商注单号码|
|SportType|int| |Yes|体育项目 ID|
|MarketId|int| |Yes|盘口ID|
|Price|decimal|8.2|Yes|赔率|
|Point|decimal|8.2|Yes|球头|
|Key|string|10|Yes|投注类型选项|
|Stake|int| |Yes|下注金额|
|OddsOption|int| |--|下注选项<p>0：不接受盘口变更(预设) ; 1：只接受更好的赔率; 2：接受任何赔率变更</p>|
|OddsType|int| |--|盘口赔率类型.<p>0 : by member setting (default) ; 1 : Malay Odds ; 2 : Hong Kong Odds ; 3 : Decimal Odds ; 4 : Indo Odds ; 5 : American Odds</p>|
|Language|string| |--|指定欲回应的数据语系，请参阅[Language Table](/Saba-sports/OddsDirectAPI_CN/wiki/Language-Table)|

## **Response**
```
{
    "betPrice": decimal,
    "transId": long,
    "currentPrice": decimal,
    "stake": decimal,
    "betStatus": short,
    "betAcceptSecond": int,
    "ticketStatus": string,
    "maxBet": decimal,
    "minBet": decimal
}
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|betPrice|decimal|下注赔率|
|transId|long|沙巴注单号码|
|currentPrice|decimal|盘口当下的赔率|
|stake|decimal|下注额度|
|betStatus|short|注单状态<br>0 ：下注成功 ；1 ：下注失败 ；2 ：未知状态(如果遇到此情况请呼叫[/CheckPlaceBet]( /Saba-sports/OddsDirectAPI_CN/wiki/CheckPlaceBet)再次确认状况)| 
|betAcceptSecond|int|等待秒数|
|ticketStatus|string|注单状态<br>won/lose/void/running/draw/reject/refund/waiting|
|maxBet|decimal|最大投注限额|
|minBet|decimal|最小投注限额
