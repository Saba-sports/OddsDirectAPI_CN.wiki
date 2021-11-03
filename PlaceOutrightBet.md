用于下注优胜冠军的注单

## **Request**
```http request
POST /betting/{version}/PlaceOutrightBet?VendorTransId=123456&SportType=2&Orid=1234567&Price=6.25&Stake=10
Content-Type: application/json
Authorization: Bearer {JWT token}
```

| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|VendorTransId|string|50|Yes|厂商注单号码|
|SportType|int| |Yes|体育项目 ID|
|Orid|int| |Yes|优胜冠军赔率ID|
|Price|decimal|8.2|Yes|赔率|
|Stake|int| |Yes|下注金额|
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
|ticketStatus|string|注单状态<br>won/lose/void/running/draw/reject/refund/waiting|
|maxBet|decimal|最大投注限额|
|minBet|decimal|最小投注限额