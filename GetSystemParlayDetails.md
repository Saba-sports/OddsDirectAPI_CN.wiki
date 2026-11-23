获取System Parlay 中的下注详细资料。
* 仅支持查询**结算**的Parlay注单
## **Request**

```http request
GET /betting/{version}/GetSystemParlayDetails?parlayTicketNo=12345
Content-Type: application/json
X-Forwarded-For: client ip (如果通过代理使用API需要额外带入)
Authorization: Bearer {JWT token}
```

| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
| parlayTicketNo | long |  | Yes |串关票券编号,从[GetBetDetails](/Saba-sports/OddsDirectAPI_CN/wiki/GetBetDetails)获得.|

## **Response**

```
{
    systemParlayInfo : [
    {
        "stake": decimal,
        "price": decimal,
        "settlementPrice": decimal,
        "settlementTime": DateTime, 
        "SettlementAmount": decimal,
        "systemParlayDetails":[
        {
            "sportType": int,
            "leagueId": int,
            "eventId": int,
            "homeTeamId": int,
            "awayTeamId": int,
            "kickOffTime": DateTime,
            "parlayPrice": decimal,
            "betType": int,
            "key": string,
            "homePoint": decimal,
            "awayPoint": decimal,
            "isLive": bool,
            "status": string,
            "homeScore": int?,
            "awayScore": int?,
            "hideLiveScore": bool,
            "parlaySettlementTime": DateTime
        },
        {
            "sportType": int,
            "leagueId": int,
            "eventId": int,
            "homeTeamId": int,
            "awayTeamId": int,
            "kickOffTime": DateTime,
            "parlayPrice": decimal,
            "betType": int,
            "key": string,
            "homePoint": decimal,
            "awayPoint": decimal,
            "isLive": bool,
            "status": string,
            "homeScore": int?,
            "awayScore": int?,
            "hideLiveScore": bool,
            "parlaySettlementTime": DateTime
        }]
    }]
}
```

| Parameter | Format | Description |
| ------ | ------ | ------ |
|systemParlayInfo|Array|串关信息列表|

| Parameter | Format | Description |
| ------ | ------ | ------ |
|stake|decimal|下注金额|
|price|decimal|下注赔率|
|settlementPrice|decimal|注单结算的赔率|
|settlementTime|dateTime|注单结算的时间(时区GMT+0)|
|settlementAmount|decimal|结算的赢利或亏损金额|
|systemParlayDetails|Array|串关详细信息列表|

| Parameter | Format | Description |
| ------ | ------ | ------ |
|sportType|int|体育项目ID|
|leagueId|int|联赛ID|
|eventId|int|赛事ID|
|homeTeamId|int|主队ID|
|awayTeamId|int|客队ID|
|kickOffTime|datetime|赛事开赛时间(时区GMT+0)|
|parlayPrice|decimal|串关下注赔率|
|betType|int|投注类型|
|key|string|投注类型选项|
|homePoint|decimal|主队让球|
|awayPoint|decimal|客对让球|
|isLive|bool|是否为滚球赛事|
|status|string|注单状态<br>half won / half lose / won / lose / void / running / draw / reject / refund / waiting |
|homeScore|int?|下注时主队得分|
|awayScore|int?|下注时客队得分|
|hideLiveScore|bool|是否隐藏实时比分<br>true：homeScore、awayScore 原本有值的回传 0，原本是 null 的维持 null<br>false：homeScore、awayScore 回传实际的值<br>依查询当下赛事的设定判断，不是下注当时的设定<br>赛事日之后超过 4 天，一律为 false，回传实际比分<br>仅适用于 sportType 2、3、4、24、26、28、32、47，其他体育项目一律为 false|
|parlaySettlementTime|dateTime|串关结算时间(时区GMT+0)|
