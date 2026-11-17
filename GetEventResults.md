此 API 用于获取指定时间区间内运动的赛果信息。
* 仅支持查询最近 12 天内的结果。

## Request
```http request
GET  /sports/{version}/GetEventResults?from=2022-01-01&until=2022-01-02&language=cs
Accept: application/json
Accept-Encoding: br, gzip, deflate
X-Forwarded-For: client ip (如果通过代理使用API需要额外带入)
Authorization: Bearer {JWT token}
```

| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
| from | DateTime | Yes |指定赛事开始日期(GMT+0)<br>日期字串格式應符合: "2021-01-01T00:00:00"(可 encode) |
| until | DateTime | Yes |指定赛事结束日期(GMT+0)<br>日期字串格式應符合: "2021-01-01T00:00:00"(可 encode) |
| language | string | |指定欲回应的数据语系，预设 "**en**".<br>请参阅 [Language Table](/Saba-sports/OddsDirectAPI/wiki/Language-Table)|
| query | string | |使用Odata指定特定格式的查询<br>预设查询**足球**| 

## Response
```
{ 
    "result": [ 
        { 
            "sportType": int, 
            "sportName": string, 
            "leagueId": int, 
            "leagueName": string, 
            "countryCode": string, 
            "eSportGroup": int?, 
            "gameSession": int, 
            "isTest": bool, 
            "leagueIconUrl": string,
            "leagueSort": int | null,
            "events": [ 
                { 
                    "eventId": int, 
                    "childMatchType": int,
                    "isPackagedMatches": bool,
                    "homeId": int, 
                    "homeName": string, 
                    "homeIconUrl": string,
                    "awayId": int, 
                    "awayName": string, 
                    "awayIconUrl": string,
                    "htHomeScore": string, 
                    "htAwayScore": string, 
                    "homeScore": string, 
                    "awayScore": string, 
                    "firstHomeScore": string, 
                    "firstAwayScore": string, 
                    "secondHomeScore": string, 
                    "secondAwayScore": string, 
                    "homeGameScore": string, 
                    "awayGameScore": string, 
                    "sessionScores": [ 
                        { 
                            "homeScore": string, 
                            "awayScore": string, 
                            "isRefund": bool 
                        } 
                    ], 
                    "overTimeScores": [ 
                        { 
                            "homeScore": string, 
                            "awayScore": string, 
                            "isRefund": bool 
                        } 
                    ], 
                    "gameStatus": string, 
                    "winDetail": string 
                    "eventTime": dateTime, 
                    "soccerDetail": { 
                        "firstGoal": string, 
                        "lastGoal": string, 
                        "firstHtGoal": string, 
                        "lastHtGoal": string, 
                        "goalSequence": string, 
                        "cornerSequence": string, 
                        "penaltySequence": string, 
                        "firstGoalMethod": string, 
                        "firstGoalScorerPlayer": string, 
                        "specialData": [ 
                            { 
                                "leagueId": int, 
                                "leagueName": string, 
                                "eventId": int,
                                "childMatchType": int,
                                "isPackagedMatches": bool,
                                "homeId": int, 
                                "homeName": string, 
                                "awayId": int, 
                                "awayName": string, 
                                "htHomeScore": string, 
                                "htAwayScore": string, 
                                "homeScore": string, 
                                "awayScore": string, 
                                "sort": int, 
                                "status": string 
                            } 
                        ],
                        "deathSuddenPenaltySequence": string,
                        "isPenaltyHandicap": bool,
                        "isPenaltyOverUnder": bool
                    }, 
                    "eSportMapDetail": { 
                        "maps": [ 
                            { 
                                "map": int, 
                                "homeScore": string 
                                "awayScore": string 
                                "status": string 
                            } 
                        ] 
                    },
                    "playerDetails": {
                        "1302599": {
                            "points": null,
                            "assists": null,
                            "rebounds": null,
                            "threePtFgMade": "8",
                            "blocks": null,
                            "steals": null,
                            "otherInfo": "1302599,918747",
                            "playerId": "1302599",
                            "teamId": "918747",
                            "playerName": "Player A (Aces)",
                            "teamName": "Las Vegas Aces (W)"
                        }
                    },
                    "baseballHits": {
                        "homeScore": string, 
                        "awayScore": string,
                        "isRefund": bool
                    }
                } 
            ] 
        } 
    ] 
} 
```
| Parameter | Format | Description | 
| ------ | ------ | ------ | 
| result | Object Array| 赛果信息列表|

### Result Object
| Parameter | Format | Description | Queryable |  Query Example |
| ------ | ------ | ------ | ------ | ------ |
|sportType |int|体育项目ID|Yes|$filter=sporttype eq 1|
|sportName |string|体育项目名称|Yes|$filter=sportname eq 'Soccer' |
|leagueId |int|联赛ID|Yes|$filter=leagueid eq 56038 |
|leagueName |string|联赛名称|Yes|$filter=leaguename eq '*UEFA CHAMPIONS LEAGUE' or $filter=contains(leaguename,'NBA') |
|countryCode|string|联赛国别代码|No| — |
|eSportGroup|int?|电子竞技群组<br>联赛信息<br/> [eSportGroup](#eSportGroup) |No| — |
|gameSession|int|赛事比赛有多少节|No| — |
|isTest|bool|是否为测试赛事|No| — |
|leagueIconUrl|string|联赛图片URL, 如果图片不存在请使用预设联赛图片URL<br>{domain}/LeagueImg/league_flag.png<br>domain请用leagueIconUrl返回的domain取代|No|-|
|leagueSort|int?|联赛排序|No|-|
|events|Object Array|赛事赛果信息列表|No| — |

#### eSportGroup
| ID | Name |
| ------ | ------ |
| 1 | Dota2 |
| 2 | 英雄联盟 |
| 3 | 反恐精英2  |
| 4 | 王者荣耀 |
| 5 | 英雄联盟手游 |
| 6 | 无畏契约 |
| 7 | 传说对决 |
| 8 | 绝地求生 |
| 9 | 无尽对决 |
| 10 | 守望先锋 |
| 11 |  彩虹六号 |
| 12 | 星际争霸2 |
| 13 | 魔兽争霸3 |
| 14 | 穿越火线 |
| 15 | 穿越火线手游 |
| 16 | 使命召唤 |
| 17 | 绝地求生手游 |
| 18 | Apex英雄 |
| 19 | 火箭联盟 |
| 20 | 帝国时代 |
| 21 | 使命召唤手游 |
| 22 | 荒野乱斗 |
| 23 | Freefire |
| 24 | 虚拟电子竞技 |
| 25 | 其他 |

#### Events Object
| Parameter | Format | Description | Queryable |  Query Example |
| ------ | ------ | ------ | ------ | ------ |
|eventId|int|赛事ID|Yes| $filter=eventid eq 38255274 |
|childMatchType|int|子賽事類型[[child match type](https://github.com/Saba-sports/OddsDirectAPI_CN/wiki/Child-Match-Type)]|No|—|
|isPackagedMatches|bool|用於查看組合賽事清單|No|—|
|homeId|int|主队ID|Yes| $filter=homeId eq 17892 |
|homeName|string|主队名称|Yes| $filter=contains(homename,'Field') |
|homeIconUrl|string|主队队徽URL, 如果图片不存在请使用预设主队队徽URL<br>{domain}/TeamImg/team_flag_home.png<br>domain请用homeIconUrl返回的domain取代|No|-|
|awayId|int|客队ID|Yes| $filter=awayid eq 714227 |
|awayName|string|客队名称|Yes| $filter=contains(awayname,'Lakers') |
|awayIconUrl|string|客队队徽URL, 如果图片不存在请使用预设客队队徽URL<br>{domain}/TeamImg/team_flag_away.png<br>domain请用homeIconUrl返回的domain取代|No|-|
|htHomeScore|string|主队半场得分|No| — |
|htAwayScore|string|客队半场得分|No| — |
|homeScore|string|主队终场得分|No| — |
|awayScore|string|客队终场得分|No| — |
|firstHomeScore|string|主队第一局的得分 <br> 仅适用 板球(50)|No| — |
|firstAwayScore|string|客队第一局的得分 <br> 仅适用 板球(50)|No| — |
|secondHomeScore|string|主队第二局的得分 <br> 仅适用 板球(50) |No| — |
|secondAwayScore|string|客队第二局的得分 <br> 仅适用 板球(50)|No| — |
|homeGameScore|string|主隊的總比賽得分 <br>适用 网球(5),排球(6),羽毛球(9),壁球(30),沙滩排球(45),藤球(48) |No| — |
|awayGameScore|string|客队的總比賽得分 <br>适用 网球(5),排球(6),羽毛球(9),壁球(30),沙滩排球(45),藤球(48) |No| — |
|sessionScores|Object Array|各节的详细信息|No| — |
|overTimeScores|Object Array|各加时賽的详细信息 |No| — |
|gameStatus|string|赛事状态<br>Running(进行中),Completed(已完场),Refund FT(退款(全场)),Refund HT(退款(半场)),Refund(退款),Pending(延期),Abandoned 1H(在上半场中止),Abandoned 2H(在下半场中止),Under Settlement(结算中),Result Pending(赛果待定)<br>查询仅支援以下状态字串<br>running<br>internal<br>completed<br>refundft<br>refundht<br>refund<br>postponed<br>abandoned1h<br>abandoned2h<br>resultpending<br>undersettlement|No| $filter=gameStatus eq 'refundft' |
|winDetail|string|获胜方法的详细信息<br>仅适用 泰拳(44) |No| — |
|eventTime|DateTime|赛事时间 (时区GMT+0)|No| — |
|soccerDetail| SoccerDetail Array|足球赛果详细信息 |No| — |
|eSportMapDetail| eSportMapDetail Array|电子竞技赛果详细信息|No| — |
|playerDetails| playerDetail Dict|球员数据详细信息 |No| - |
|baseballHits|Object|棒球安打信息|No| - |

### SessionScores / OverTimeScores / BaseballHits
| Parameter | Format | Description | Queryable |  Query Example |
| ------ | ------ | ------ | ------ | ------ |  
|homeScore|string| 主队各节的得分|No| — |
|awayScore|string| 客队各节的得分|No| — |
|isRefund|string| 此节是否需退款|No| — |

### SoccerDetail
| Parameter | Format | Description | Queryable |  Query Example | 
| ------ | ------ | ------ | ------ | ------ |  
|firstGoal|string|哪支球队在全场比赛中获得第一个进球<br>将返回"h"、"a"或 null |No| — |
|lastGoal|string|哪支球队在全场比赛中获得最后一个进球<br>将返回"h"、"a"或 null  |No| — |
|firstHtGoal|string|哪支球队在上半场获得第一个进球<br>将返回"h"、"a"或 null  |No| — |
|lastHtGoal|string|哪支球队在上半场获得最后一个进球<br>将返回"h"、"a"或 null  |No| — |
|goalSequence|string| 进球顺序|No| — |
|cornerSequence|string|角球进球顺序 |No| — |
|penaltySequence|string|点球进球顺序|No| — |
|firstGoalMethod|string|第一个进球的方法<br>Shot(射门), Header(头球), Penalty(点球), Free Kick(任意球), Own Goal(乌龙球), No Goal(无进球) |No| — |
|specialData|Object Array|球赛事的特殊信息 |No| — |
|deathSuddenPenaltySequence|string|骤死赛点球进球顺序|No| — |
|isPenaltyHandicap|bool|此赛事是否为点球让分盘赛果|No| — |
|isPenaltyOverUnder|bool|此赛事是否为点球大小盘赛果|No| — |

[comment]: <> (|firstGoalScorerPlayer|string|Specifies the player who gets the first goal. |No| — |)

#### SpecialData
| Parameter | Format | Description | Queryable |  Query Example |
| ------ | ------ | ------ | ------ | ------ |  
|leagueId|int|联赛ID|No| — |
|leagueName|string|联赛名称|No| — |
|eventId|int|赛事ID|No| — |
|childMatchType|int|子賽事類型[[child match type](https://github.com/Saba-sports/OddsDirectAPI_CN/wiki/Child-Match-Type)(可用: 点球让分盘（HDP）202/点球大小盘（OU）203)]|No|—|
|isPackagedMatches|bool|用於查看組合賽事清單|No|—|
|homeId|int|主队ID|No| — |
|homeName|string|主队名称|No| — |
|awayId|int|客队ID|No| — |
|awayName|string|客队名称|No| — |
|htHomeScore|string|主队半场得分，无数据时为 null |No| — |
|htAwayScore|string|客队半场得分，无数据时为 null |No| — |
|homeScore|string|主队得分，无数据时为 null |No| — |
|awayScore|string|客队得分，无数据时为 null |No| — |
|sort|int|排序|No| — |
|status|string|赛事状态<br>Running(进行中),Completed(已完场),Refund FT(退款(全场)),Refund HT(退款(半场)),Refund(退款),Pending(延期),Abandoned 1H(在上半场中止),Abandoned 2H(在下半场中止),Under Settlement(结算中),Result Pending(赛果待定)|No| — |

### eSportMapDetail
| Parameter | Format | Description | Queryable |  Query Example | 
| ------ | ------ | ------ | ------ | ------ |
|maps|Object Array| 电子竞技各地图的详细信息|No| — |
#### Maps
| Parameter | Format | Description | Queryable |  Query Example |
| ------ | ------ | ------ | ------ | ------ |  
|map|int| 游戏地图|No| — |
|homeScore|string|主队得分 |No| — |
|awayScore|string|客队得分|No| — |
|status|string|赛事状态 <br>Refund FT(退款(全场)), Refund HT(退款(半场)), Refund(退款), Completed(已完场)|No| — |

### playerDetails
| 参数 | 格式 | 说明 | 可查询 | 查询示例 |
| ------ | ------ | ------ | ------ | ------ |
| playerDetails.{playerId} | 对象 PlayerStats | 单个球员的统计与元数据；键名本身是球员的 ID（如 "1302599"）。 | 否 | — |
| points | 字符串 \| null（数字字符串） | 用于投注的球员得分数值（例如门槛/目标）。无数据时为 null。 | 否 | — |
| assists | 字符串 \| null（数字字符串） | 用于投注的球员助攻数值。无数据时为 null。 | 否 | — |
| rebounds | 字符串 \| null（数字字符串） | 用于投注的球员篮板数值。无数据时为 null。 | 否 | — |
| threePtFgMade | 字符串 \| null（数字字符串） | 用于投注的球员三分命中数。无数据时为 null。 | 否 | — |
| blocks | 字符串 \| null（数字字符串） | 用于投注的球员盖帽数值。无数据时为 null。 | 否 | — |
| steals | 字符串 \| null（数字字符串） | 用于投注的球员抢断数值。无数据时为 null。 | 否 | — |
| otherInfo | 字符串 "playerId,teamId" | 将 playerId 与 teamId 以逗号拼接的辅助信息（如 "1302599,918747"）。 | 否 | — |
| playerId | 字符串 | 球员唯一标识符（如 "1302599"）。 | 否 | — |
| teamId | 字符串 | 球队唯一标识符（如 "918747"）。 | 否 | — |
| playerName | 字符串 | 球员显示名称，通常括号中包含球队简称（如 "Player A (Aces)"）。 | 否 | — |
| teamName | 字符串 | 球队显示名称（如 "Las Vegas Aces (W)"；(W) 可能表示女子队）。 | 否 | — |
