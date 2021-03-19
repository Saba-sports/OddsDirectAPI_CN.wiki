此API用于获取盘口相关信息

## Request
```http request
GET  /sports/{version}/GetMarkets?query=$filter=eventId eq 38255274 and bettype eq 127&language=cs
Accept: application/json
Authorization: Bearer {JWT token}
```

| Parameter | Description |
| ------ | ------ |
| query | 使用Odata指定特定格式的查询|
| language | 指定欲回应的数据语系，请参阅[Language Table](/nextfortune-evo/SportsbookClientAPI_CN/wiki/Language-Table) |
## Response
```
{    
    "markets": Market[]   
} 
```
| Name| Format | Description |
| ------ | ------ | ------ |
| markets | array| 盘口信息列表 |

### **Market**
```
{
	"eventId": int,
	"betType": int,
	"betTypeName": string,
	"sportType": int,
	"marketId": int,
	"maxBet": decimal,
	"isLive": bool,
	"marketStatus": string,
	"gameMap": short?,
	"gameRound": short?,
	"resourceId": string,
	"category": int,
	"sort": int,
	"combo": int,
	"selections": SelectionInfo[]
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|sportType|int|体育项目ID|Yes|$filter=sporttype eq 1|
|eventId|int|赛事ID|Yes|$filter=eventid eq 38255274|
|betType|int|投注类型|Yes|$filter=bettype eq 128|
|betTypeName|string|投注类型名称|No|—|
|marketId|int|盘口ID|Yes|$filter=marketed eq 274175476|
|maxBet|decimal|Specifies the maximum bet amount for the market.|No|—|
|isLive|bool|是否为滚球赛事|Yes|$filter=islive eq true|
|marketStatus|string|盘口状态<br>running / suspend / closePrice / closed|No|—|
|gameMap|short?|[电子竞技专用]游戏地图<br><br>when sport type = 43 and bet type in 9001-9100 |No|—|
|gameRound|short?|[电子竞技专用] 游戏回合<br><br>when sport type = 43 and bet type = 9007, 9011, 9027, 9062, 9068, 9070, 9071, 9072, 9073, 9077|No|—|
|resourceId|string|资源 ID |No|—|
|category|int|投注类型分类<br><br>0: None ; 1: FullTime ; 2: Half ; 3: Corners ; 4: Bookings ; 5: Intervals ; 6: Specials ; 7: Players ; 8: ExtraTime ; 9: FastMarket ; 10: Quarter ; 11~19: E-Sports Map 1~9|No|—|
|sort|int|排序<br><br>when bet type=1,3,7,8 and have multiple point.|No|—|
|combo|int|赛事串关限制|No|—|
|selections|SelectionInfo[]|盘口赔率项目列表|No|—|

#### **SelectionInfo**
```
[
	{
	    `"key": string,
	    `"keyName": string,
	    `"point": decimal,
	    `"point2": decimal?,
	    `"oddsPrice": OddsPriceInfo
	}
]
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|key|string|投注类型选项|No|—|
|keyName|string|投注类型选项名称|No|—|
|point|decimal|球头|No|—|
|point2|decimal?|球头2 <br>Only for bet type=646;<br> point=HDP, point2=OU|No|—|
|oddsPrice|OddsPriceInfo|赔率相关信息|No|—|

##### **OddsPriceInfo**
```
{
	"parlayPrice": double,
	"malayPrice": double,
	"hongKongPrice": double,
	"decimalPrice": double,
	"indoPrice": double,
	"americanPrice": double
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|parlayPrice|double|串关赔率|No|—|
|malayPrice|double|马来盘赔率|No|—|
|hongKongPrice|double|欧洲盘赔率|No|—|
|decimalPrice|double|香港盘赔率|No|—|
|indoPrice|double|印度尼西亚盘赔率|No|—|
|americanPrice|double|美国盘赔率|No|—|
