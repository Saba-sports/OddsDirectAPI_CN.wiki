
此 API 用于获取 HotCombo 推荐注单信息，包括串关组合、赔率及盘口详情。

## Request
```http request
GET /sports/{version}/GetHotComboRecommendTickets?language=en
Accept: application/json
Authorization: Bearer {JWT token}
```

| Name | Format | Description |
| ------ | ------ | ------ |
|language|string|指定响应内容的语言。<br>默认值：en。<br>必须为系统支持的语言。|

## Response
```
{
    "parlayTicketResult": [
        {
            "cardId": "1102722765-1102737961-1103286932",
            "templateId": "T3-01",
            "combos": [
                {
                    "comboType": "3",
                    "comboTypeName": "3-Fold",
                    "odds": 12.50,
                    "originalOdds": 10.00,
                    "maxBet": 1000.00,
                    "minBet": 10.00,
                    "oddsBoostPercentage": 25
                }
            ],
            "priceInfo": [
                {
                    "marketId": 1102722765,
                    "key": "o",
                    "sportType": 1,
                    "point": 2.5,
                    "betType": 3,
                    "oddsType": 1,
                    "currentPrice": 2.10,
                    "stateCode": 0,
                    "stateMessage": "Success",
                    "legOdds": 2.10,
                    "leagueName": "Premier League",
                    "sportName": "Soccer",
                    "isLive": false,
                    "choiceValue": "Over 2.5",
                    "betTypeName": "Over/Under",
                    "isCashOutEnable": true,
                    "kickOffTime": "2026-11-20T15:00:00",
                    "awayTeamName": "Team B",
                    "homeTeamName": "Team A",
                    "awayId": 1002,
                    "homeId": 1001
                }
            ]
        }
    ]
}
```

| Name | Format | Description |
| ------ | ------ | ------ |
|parlayTicketResult|ParlayTicketRecommendResult[]|返回推荐的串关注单列表。|

### **ParlayTicketRecommendResult**
```
{
    "cardId": string,
    "templateId": string,
    "combos": HotComboParlayCombo[],
    "priceInfo": HotComboParlayMarketReturn[]
}
```

| Name | Format | Description |
| ------ | ------ | ------ |
|cardId|string|指定推荐注单的唯一标识。|
|templateId|string|指定推荐注单的模板标识。|
|combos|HotComboParlayCombo[]|返回推荐注单的串关组合信息。|
|priceInfo|HotComboParlayMarketReturn[]|返回推荐注单的盘口及赔率信息。|

### **HotComboParlayCombo**
```
{
    "comboType": string,
    "comboTypeName": string,
    "odds": decimal,
    "originalOdds": decimal,
    "maxBet": decimal,
    "minBet": decimal,
    "oddsBoostPercentage": int
}
```

| Name | Format | Description |
| ------ | ------ | ------ |
|comboType|string|指定串关组合的类型。|
|comboTypeName|string|指定串关组合类型的名称。|
|odds|decimal|指定应用赔率加成后的串关组合赔率。|
|originalOdds|decimal|指定串关组合的原始赔率。|
|maxBet|decimal|指定串关组合的最大投注金额。|
|minBet|decimal|指定串关组合的最小投注金额。|
|oddsBoostPercentage|int|指定串关组合的赔率加成百分比。|

### **HotComboParlayMarketReturn**
```
{
    "marketId": int,
    "key": string,
    "sportType": int,
    "point": decimal,
    "point2": decimal?,
    "betType": int,
    "oddsType": int,
    "currentPrice": decimal,
    "stateCode": int,
    "stateMessage": string,
    "legOdds": decimal,
    "leagueName": string,
    "sportName": string,
    "isLive": bool,
    "choiceValue": string,
    "betTypeName": string,
    "isCashOutEnable": bool,
    "kickOffTime": DateTime,
    "awayTeamName": string,
    "homeTeamName": string,
    "awayId": int,
    "homeId": int
}
```

| Name | Format | Description |
| ------ | ------ | ------ |
|marketId|int|指定盘口的唯一标识。|
|key|string|指定投注选项的标识。|
|sportType|int|指定体育项目的标识。|
|point|decimal|指定盘口的让分或大小分数值。|
|point2|decimal?|指定盘口的第二个让分或大小分数值。<br>当值为 null 时，此字段不会返回。|
|betType|int|指定投注类型。|
|oddsType|int|指定赔率类型。|
|currentPrice|decimal|指定投注选项的当前赔率。|
|stateCode|int|指定盘口投注选项的状态代码。|
|stateMessage|string|指定盘口投注选项的状态信息。|
|legOdds|decimal|指定串关中单个投注选项的赔率。|
|leagueName|string|指定联赛名称。|
|sportName|string|指定体育项目名称。|
|isLive|bool|指定赛事是否为滚球赛事。|
|choiceValue|string|指定投注选项的显示内容。|
|betTypeName|string|指定投注类型的名称。|
|isCashOutEnable|bool|指定该投注选项是否支持提前结算（Cash Out）。|
|kickOffTime|DateTime|指定赛事的开赛时间。|
|awayTeamName|string|指定客队名称。|
|homeTeamName|string|指定主队名称。|
|awayId|int|指定客队的唯一标识。|
|homeId|int|指定主队的唯一标识。|
