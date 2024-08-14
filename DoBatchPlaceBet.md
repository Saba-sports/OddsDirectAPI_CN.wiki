此API提供最多10张单注注单来做批次下注

## **Request**
```http request
POST /betting/{version}/DoBatchPlaceBet
Content-Type: application/json
X-Forwarded-For: client ip (If using API via proxy)
Authorization: Bearer {JWT token}
```
#### **use json request**
```
{
  "oddsOption": int,
  "oddsType" : int,
  "language": string,
  "batchTickets": [
    {
      "vendorTransId": string,
      "sportType": int,
      "marketId": int,
      "point": decimal?,
      "price": decimal,
      "key": string,
      "stake": int
    },
    {
      "vendorTransId": string,
      "sportType": int,
      "marketId": int,
      "point": decimal?,
      "price": decimal,
      "key": string,
      "stake": int
    }
  ]
}
```
| Parameter |    Format    | Mandatory | Description |
| ------ | --------------- | ------ | ----------------- |
|batchTickets|batchTicketsInfo Array|Yes| Specifies the information of batch tickets.    |           
|oddsOption| int | | 下注选项<p>0：不接受盘口变更(预设) ; 1：只接受更好的赔率; 2：接受任何赔率变更</p>|
|oddsType| int | | 盘口赔率类型.<p>0 : by member setting (default) ; 1 : Malay Odds ; 2 : Hong Kong Odds ; 3 : Decimal Odds ; 4 : Indo Odds ; 5 : American Odds</p>                                                                           |
|language| string | | 指定欲回应的数据语系，请参阅[Language Table](/Saba-sports/OddsDirectAPI_CN/wiki/Language-Table)                                                                                                                                                                                             |

#### **BatchTickets**
| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|vendorTransId|string|50|Yes| 厂商注单号码<br>当呼叫下注时碰到连线逾时，请使用此ID来呼叫 [/CheckPlaceBet](/Saba-sports/OddsDirectAPI_CN/wiki/CheckPlaceBet) 确认注单状态，建议使用不重复的值 
|sportType|int| |Yes|体育项目 ID  |
|marketId|int| |Yes|盘口ID|
|price|decimal|8.2|Yes| 赔率 .                                                                                                                                                                                                                        
|point|decimal?|8.2| |球头 |
|key|string|10|Yes|投注类型选项   |
|stake|int| |Yes| 下注金额

## **Response**
```
{
    "placeBetResult": [
        {
            "betPrice": decimal,
            "transId": long,
            "vendorTransId": string,
            "currentPrice": decimal,
            "stake": decimal,
            "betStatus": short,
            "betAcceptSecond": int,
            "ticketStatus": "string",
            "maxBet": decimal,
            "minBet": decimal
        },
        {
            "betPrice": decimal,
            "transId": long,
            "vendorTransId": string,
            "currentPrice": decimal,
            "stake": decimal,
            "betStatus": short,
            "betAcceptSecond": int,
            "ticketStatus": "string",
            "maxBet": decimal,
            "minBet": decimal
        }
    ]
}
```
| Parameter |    Format    | Mandatory | Description |
| ------ | --------------- | ------ | ----------------- |
|placeBetResult|placeBetResult Array|Yes| Specifies the information of batch bet result.    | 

#### **placeBetResult**
| Parameter | Format | Description |
| ------ | ------ | ------ |
|betPrice|decimal|Specifies the odds price of betting.|
|transId|long|Specifies the transaction number of saba system.|
|currentPrice|decimal|Specifies the current price of betting.|
|stake|decimal|Specifies the stake amount of the bet.|
|betStatus|short|Specifies the status of betting.<br>0 ：success ；1 ：fail |
|betAcceptSecond|int|Specifies the waiting time of betting.|
|ticketStatus|string|Specifies the initial status of the ticket<br>running/reject/waiting|
|maxBet|decimal|Specifies the maximum bet amount for the market.|
|minBet|decimal|Specifies the minimum bet amount for the market.|