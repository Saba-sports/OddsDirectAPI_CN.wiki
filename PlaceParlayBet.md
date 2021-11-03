此API用于下注串关的注单

## **Request**
```http request
POST  /betting/{version}/PlaceParlayBet
Content-Type: application/json
Authorization: Bearer {JWT token}
```
#### **使用json方式将参数带入请求** 
```
{
    "betInfo": 
    {
        "VendorTransId": string,
        "PriceOption": int,
        "Tickets": [
        {
            "sporttype": int,
            "marketid": int,
            "point": decimal,
            "key": string,
            "price": decimal
        }, 
        {
            "sporttype": int,
            "marketid": int,
            "point": decimal,
            "key": string,
            "price": decimal
        }],
        "Combos": [
        {
            "combotype": string,
            "stake": int
        }]
    }
}
```
| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
|BetInfo|BetInfo|Yes|下注相关信息|

#### **BetInfo**
| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ |----- | ------ |
|VendorTransId|string|50|Yes|厂商注单号码|
|PriceOption|byte|byte|--|下注选项<br>0：不接受盘口变更 (预设) ; 1：接受任何赔率|
|Tickets|Tickets Array| |Yes|注单相关信息|
|Combos|Combos Array| |Yes|串关赛事相关信息|
|Language|string| |--|指定欲回应的数据语系，请参阅[Language Table](/Saba-sports/OddsDirectAPI_CN/wiki/Language-Table)|

##### **Tickets**
| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|SportType|int| |Yes|体育项目ID |
|MarketId|int| |Yes|盘口ID|
|Point|decimal|8.2|Yes|球头|
|Key|string|10|Yes|投注类型选项|
|Price|decimal|8.2|Yes|赔率|

##### **Combos**
| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|ComboType|string| |Yes|串关组合，请参考[Parlay Combo Enumeration](/Saba-sports/OddsDirectAPI_CN/wiki/Parlay-Combo-Enumeration)|
|Stake|int| |Yes|下注金额|

## **Response**
```
{
    "transId": long,
    "sysTransId": long,
    "luckyTransId": long,
    "totalStake": int,
    "maxBet": decimal,
    "minBet": decimal,
    "betStatus": short,
    "parlayBetAcceptSec": int,
    "parlayTicketStatus": string,
    "singleTickets": SingleTicketInfo[],
    "currentCombos": CurrentComboInfo[],
    "priceInfos": PriceInfo[],
}
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|transId|long|沙巴注单号码|
|sysTransId|long| System parlay transaction ID |
|luckyTransId|long| Lucky parlay transaction ID|
|totalStake|int|总下注额|
|maxBet|decimal|最大投注限额|
|minBet|decimal|最小投注限额|
|betStatus|short|注单状态<br>0 ：下注成功 ；1 ：下注失败 ；2 ：未知状态(如果遇到此情况请呼叫[/CheckPlaceBet]( /Saba-sports/OddsDirectAPI_CN/wiki/CheckPlaceBet)再次确认状况)|
|parlayBetAcceptSec|int|串关下注等待秒数|
|parlayTicketStatus|string|串关下注状态<br>running / waiting|
|singleTickets|SingleTicketInfo Array|[**Lucky Parlay专用**] 单注注单信息列表|
|currentCombos|CurrentComboInfo Array|串关信息列表|
|priceInfos|PriceInfo Array|串关盘口与赔率信息列表|

#### **SingleTicketInfo**
```
[
    {
        "transId": long,
        "price": double,
        "stake": int,
        "maxBet": decimal,
        "minBet": decimal,
        "ticketStatus": string,
    }
]
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
| TransId | long | 单注注单号|
| Price | double | 赔率|
| Stake | int |	下注金额|
| MaxBet | decimal | 最大投注限额|
| MinBet | decimal | 最小投注限额|
| TicketStatus | string | 注单状态<br>won/lose/void/running/draw/reject/refund/waiting|

#### **CurrentComboInfo**
```
[
    {
        "comboPrice": double,
        "comboType": string,
        "stake": int,
        "betCount": int,
        "maxBet": decimal
    }
]
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|comboPrice|double|此串关组合之赔率|
|comboType|string|串关组合，请参考[Parlay Combo Enumeration](/Saba-sports/OddsDirectAPI_CN/wiki/Parlay-Combo-Enumeration)|
|stake|int|此串关组合之投注金额|
|betCount|int|此串关组合总注单数|
|maxBet|decimal|最大投注限额|

#### **PriceInfo**
```
[
    {
        "stateCode": int,
        "stateMessage": string,
        "currentPrice": decimal,
        "marketId": int,
        "key": string,
        "sportType": int,
        "point": decimal,
        "betType": int,
        "oddsType": int,
        "status": string,
        "liveHomeScore": int,
        "liveAwayScore": int
    }
]
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|stateCode|int|该串关选择的状态代码<br>0：可下注状态；12：赔率调整中；18：[**E-Sport 专用**] 赛事状态改变 ( **In-Play** 和 **Starting Soon**)；22：赛事比分改变；23：赛事球头改变|
|stateMessage|string|该串关选择的状态消息|
|currentPrice|decimal|投注当下实时赔率|
|marketId|int|盘口ID|
|key|string|投注类型选项|
|sportType|int|体育项目ID|
|point|decimal|球头|
|betType|int|投注类型|
|oddsType|int|盘口赔率类型<br>1 : Malay Odds ; 2 : Hong Kong Odds ; 3 : Decimal Odds ; 4 : Indo Odds ; 5 : American Odds|
|status|string|盘口状态<br>running / suspend / closePrice / closed |
|liveHomeScore|int|主队得分|
|liveAwayScore|int|客队得分|
