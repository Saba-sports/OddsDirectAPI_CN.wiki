此API用于下注串关的注单

## **Request**
```http request
POST  /betting/{version}/PlaceParlayBet
Content-Type: application/json
X-Forwarded-For: client ip (如果通过代理使用API需要额外带入)
Authorization: Bearer {JWT token}
```
#### **使用json方式将参数带入请求** 
```
{
    "betInfo": 
    {
        "isHotCombo": bool,
        "vendorTransId": string,
        "priceOption": int,
        "cardId": string,
        "templateId": string,
        "tickets": [
        {
            "sporttype": int,
            "marketid": int,
            "point": decimal,
            "key": string,
            "price": decimal,
            "betType": int
        }, 
        {
            "sporttype": int,
            "marketid": int,
            "point": decimal,
            "key": string,
            "price": decimal,
            "betType": int
        }],
        "combos": [
        {
            "combotype": string,
            "stake": int
        }],
        "language": string,
        "BetBuilderPlusInfos": [
        {
            "marketIds": int[],
            "price": decimal,
            "eventId": int
        }
        ]
    },
    "isBetBuilderPlus": bool
    }
}
```
| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
|betInfo|BetInfo|Yes|下注相关信息|
|isBetBuilderPlus|bool|No|是否为灵活串关|

#### **BetInfo**
| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ |----- | ------ |
|vendorTransId|string|50|Yes|厂商注单号码<br>当呼叫下注时碰到连线逾时，请使用此ID来呼叫 [/CheckPlaceBet](/Saba-sports/OddsDirectAPI_CN/wiki/CheckPlaceBet) 确认注单状态，建议使用不重复的值|
|priceOption|byte|byte|--|下注选项<br>0：不接受盘口变更 (预设) ; 1：接受較佳赔率 ; 2：接受任何赔率|
|tickets|Tickets Array| |Yes|注单相关信息|
|combos|Combos Array| |Yes|串关赛事相关信息|
|language|string| |--|指定欲回应的数据语系，请参阅[Language Table](/Saba-sports/OddsDirectAPI_CN/wiki/Language-Table)|
|BetBuilderPlusInfos|BetBuilderPlusInfo Array| |--| 指定 灵活串关 信息数组（当 isBetBuilderPlus = true 时）  
|cardId|string||Yes(hotCombo)|指定 HotCombo 卡片 ID。|
|templateId|string||Yes(hotCombo)|指定 HotCombo 模板 ID。|
|isHotCombo|bool||--|指定是否为 HotCombo。|

##### **Tickets**
| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|sportType|int| |Yes|体育项目ID |
|marketId|int| |Yes|盘口ID|
|point|decimal|8.2|Yes|球头|
|key|string|10|Yes|投注类型选项|
|price|decimal|8.2|Yes|赔率|
|betType|int| |Yes|如果有带会先检查key是否正确|

##### **Combos**
| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|comboType|string| |Yes|串关组合，请参考[Parlay Combo Enumeration](/Saba-sports/OddsDirectAPI_CN/wiki/Parlay-Combo-Enumeration)|
|stake|int| |Yes|下注金额|

##### **BetBuilderPlusInfo**
| Parameter | Format | Length |Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|marketIds|int[]| |Yes|指定该 灵活串关 组合中包含的 market id 列表|
|price|decimal| |Yes|指定 灵活串关 组计算后的价格（赔率）|
|eventId|decimal| |Yes|指定赛事（event）的标识|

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
    "priceInfo": PriceInfo[],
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
|betStatus|short|注单状态<br>0 ：下注成功 ；1 ：下注失败 |
|parlayBetAcceptSec|int|串关下注等待秒数|
|parlayTicketStatus|string|串关下注状态<br>running / waiting|
|singleTickets|SingleTicketInfo Array|[**Lucky Parlay专用**] 单注注单信息列表|
|currentCombos|CurrentComboInfo Array|串关信息列表|
|priceInfo|PriceInfo Array|串关盘口与赔率信息列表|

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
| TicketStatus | string | 注单状态<br>running/reject/waiting|

#### **CurrentComboInfo**
```
[
    {
        "comboPrice": double,
        "comboType": string,
        "comboTypeName": string,
        "stake": int,
        "betCount": int,
        "maxBet": decimal,
        "abnormalMarketList": ParlayAbnormalMarket[]
    }
]
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|comboPrice|double|此串关组合之赔率|
|comboType|string|串关组合，请参考[Parlay Combo Enumeration](/Saba-sports/OddsDirectAPI_CN/wiki/Parlay-Combo-Enumeration)|
|comboTypeName|string|串关组合名称含注单张数|
|stake|int|此串关组合之投注金额|
|betCount|int|此串关组合总注单数|
|maxBet|decimal|最大投注限额|
|abnormalMarketList|ParlayAbnormalMarket[]|赔率小于串关最小限制赔率列表，僅用於Exception:Parlay odds lower than min odds(B039)，请参阅[Exception](/Saba-sports/OddsDirectAPI_CN/wiki/Exception) |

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
        "liveAwayScore": int,
        "hideLiveScore": bool
    }
]
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|stateCode|int|该串关选择的状态代码<br>0：可下注状态<br>6： 球头已不存在<br>8： 赔率已改变<br>12：赔率调整中<br>17：赔率错误<br>18：[**E-Sport 专用**] 赛事状态改变 ( **In-Play** 和 **Starting Soon**)<br>22：赛事比分改变<br>23：赛事球头改变|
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
|hideLiveScore|bool|是否隐藏实时比分<br>true：liveHomeScore、liveAwayScore 原本有值的回传 0，原本是 null 的维持 null<br>false：liveHomeScore、liveAwayScore 回传实际的值，依赛事当下主/客队的得分<br>盘口、赔率、下注流程不受影响<br>仅适用于 sportType 2、3、4、24、26、28、32、47，其他体育项目一律为 false|
#### **ParlayAbnormalMarket**
| Parameter | Format | Description |
| ------ | ------ | ------ |
|marketId|int|盘口ID|
|minOdds|decimal|赔率最小限制|