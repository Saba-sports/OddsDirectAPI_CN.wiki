此API用于获取赛事相关信息包含部分盘口信息 (僅回傳Main Bet Type) 請參閱[Main Bet Type](/Saba-sports/OddsDirectAPI_CN/wiki/MainBetType)

## Request
```http request
GET  /sports/{version}/GetEvents?query=$filter=sporttype eq 1&includeMarkets=$filter=bettype eq 128&language=cs
Accept: application/json
Accept-Encoding: br, gzip, deflate
X-Forwarded-For: client ip (如果通过代理使用API需要额外带入)
Authorization: Bearer {JWT token}
```

| Parameter | Description |
| ------ | ------ |
| query | 使用Odata指定特定格式的查询<br>預設回傳前50筆，若需要超過50筆請使用$skip指令，請參閱[Odata-Query](/Saba-sports/OddsDirectAPI_CN/wiki/Odata-Query) |
| from | 指定赛事开始日期，可以单独输入<br>日期字串格式應符合: "2021-01-01T00:00:00"(可 encode) |
| until | 指定赛事结束日期，可以单独输入<br>日期字串格式應符合: "2021-01-01T00:00:00"(可 encode) |
| language | 指定欲回应的数据语系，请参阅[Language Table](/Saba-sports/OddsDirectAPI_CN/wiki/Language-Table) |
| includeMarkets | 此参数仅在 **/GetEvents** 中使用，指定是否有必要回传market讯息。<br>**如果includeMarkets未指定，则默认回传。** <br /> **includeMarkets = $filter=bettype eq 128;** 仅筛选指定条件(eq, in)Market信息。<br> **includeMarkets = none;** 将不回传Market信息。|

## Response
```
{    
    "events": Event[],
    "markets": Market[] | null 
} 
```
| Name| Format | Description |
| ------ | ------ | ------ |
| events | Event array | 赛事信息列表|
| markets | Market array | 盘口信息列表|

### **Event**
```
{
	"sportType": int,
	"sportName": string,
	"leagueId": int,
	"leagueName": string,
    "leagueIconUrl": string,
	"eventId": int,
	"eventCode": string,
	"eventStatus": string,
	"isMainMarket": bool,
	"kickOffTime": DateTime,
	"globalShowTime": DateTime,
	"countryCode": string,
	"gameSession": int,
	"parentId": int,
    "childMatchType": int,
    "isPackagedMatches": bool,
	"isTest": bool,
	"isLive": bool,
	"isParlay": bool,
	"isCashout": bool,
    "supportBetBuilderPlus": bool,
	"isVirtualEvent": bool,
	"hasLiveMarket": bool,
	"marketCount": int,
	"marketCategories": int[],
	"streamingOption ": int,
	"channelCode ": string,
	"teamInfo": TeamInfo,
	"gameInfo": GameInfo,
	"soccerInfo": SoccerInfo | null,
	"tennisInfo": TennisInfo | null,
	"beachVolleyBallInfo": BeachVolleyBallInfo | null,
	"eSportInfo": ESportInfo | null,
        "basketballInfo": BasketballInfo | null,
        "baseballInfo": BaseballInfo | null,
        "volleyBallInfo": VolleyballInfo | null,
        "footballInfo": FootballInfo | null,
        "tableTennisInfo": TableTennisInfo | null,
        "badmintonInfo": BadmintonInfo | null,
        "kabaddiInfo": KabaddiInfo | null,  // 已移除
        "cricketInfo": CricketInfo | null,  // 已移除
        "leagueGroupingSort": string | null,
        "leagueGroupingName": string | null,
        "leagueGroupingId": string | null,
        "hasPlayerProps": bool,
        "hideLiveScore": bool,
        "hideTimer": bool,
        "leagueSort": int | null
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|sportType|int|体育项目ID|Yes|$filter=sporttype eq 1|
|sportName|string|体育项目名称|Yes|$filter=sportname eq 'Soccer'|
|leagueId|int|联赛ID|Yes|$filter=leagueid eq 56038|
|leagueName|string|联赛名称|Yes|$filter=leaguename eq '*UEFA CHAMPIONS LEAGUE'  or $filter=contains(leaguename,'NBA')|
|leagueIconUrl|string|联赛图片URL, 如果图片不存在请使用预设联赛图片URL<br>{domain}/LeagueImg/league_flag.png<br>domain请用leagueIconUrl返回的domain取代|No|-|
|eventId|int|赛事ID|Yes|$filter=eventid eq 38255274|
|eventCode|string|赛事代码|No|—|
|eventStatus|string|赛事状态<br>running/ closed/ postponed/ deleted|Yes|$filter=eventStatus eq 'running'|
|isMainMarket|bool|是否为主要盘口|Yes|$filter=ismainmarket eq true |
|kickOffTime|DateTime|系统开赛时间 (时区**GMT+0**)|No|—|
|globalShowTime|DateTime|开赛时间 (时区**GMT+0**)|No|—|
|countryCode|string|联赛国别代码|No|—|
|gameSession|int|赛事比赛有多少节|No|—|
|parentId|int|该赛事的母赛事ID|No|—|
|childMatchType|int|子賽事類型[[child match type](https://github.com/Saba-sports/OddsDirectAPI_CN/wiki/Child-Match-Type)]|No|—|
|isPackagedMatches|bool|用于查看组合赛事清单|No|—|
|isTest|bool|是否为测试赛事|No|—|
|isLive|bool|是否为滚球赛事|Yes|$filter=islive eq true|
|isParlay|bool|是否为串关赛事|Yes|$filter=isparlay eq true|
|isCashout|bool|赛事是否支持实时兑现|Yes|$filter=iscashout eq true|
|supportBetBuilderPlus|bool|该赛事是否支持灵活串关|Yes|$filter=supportBetBuilderPlus eq true|
|isVirtualEvent|bool|是否为虚拟赛事|Yes|$filter=isvirtualevent eq true|
|hasLiveMarket|bool|是否有滚球盘口|No|—|
|marketCount|int|该赛事的所有盘口数量|No|—|
|marketCategories|int[]|该赛事的所有盘口投注类型<br>0: None (主要) <br>1: FullTime (全场) <br>2: Half (半场) <br>3: Corners (角球)/Bookings (罚牌) <br>4: Intervals (区间) <br>5: Specials (特别产品) <br>6: Players (选手) <br>7: FastMarket (快速盘口) <br>8: Quarter (节) <br>9: ExtraTime (加时) <br>10: Penalty (点球) <br>11-19: E-Sports Map 1-9 (电子竞技适用 – 地图 1~9)|No|—|
|streamingOption|int|视频ID |Yes|$filter=streamingOption eq 131072|
|channelCode|string|视频代码|Yes|$filter=channelCode ne null|
|teamInfo|TeamInfo|团队相关信息|No|—|
|gameInfo|GameInfo|球赛相关信息|No|—|
|soccerInfo|SoccerInfo|足球相关信息|No|—|
|tennisInfo|TennisInfo|网球相关信息|No|—|
|beachVolleyBallInfo|BeachVolleyBallInfo|沙滩排球相关信息|No|—|
|eSportInfo|ESportInfo|电子竞技相关信息|No|—|
|basketballInfo|BasketballInfo|篮球相关信息|No|—|
|baseballInfo|BaseballInfo|棒球相关信息|No|—|
|volleyballInfo|VolleyballInfo|排球相关信息|No|—|
|footballInfo|FootballInfo|美式足球相关信息|No|—|
|tableTennisInfo|TableTennisInfo|桌球相关信息|No|—|
|badmintonInfo|BadmintonInfo|羽球相关信息|No|—|
|~~kabaddiInfo~~ （已移除）|~~KabaddiInfo~~|~~卡巴迪相关信息~~|~~No~~|—|
|~~cricketInfo~~ （已移除）|~~CricketInfo~~|~~板球相关信息~~|~~No~~|—|
|leagueGroupingSort|string|联赛群组排序|No|-|
|leagueGroupingName|string|联赛群组名称|No|-|
|leagueGroupingId|string|联赛群组编号|No|-
|leagueSort|int?|联赛排序|No|-|
|hasPlayerProps|bool|是否支持球员玩法|No|-|
|hideLiveScore|bool|是否隐藏实时比分<br>true：以下原本有值的回传 0，原本是 null 的维持 null<br>false：回传实际的值，依赛事当下主/客队的得分<br>- gameInfo.liveHomeScore、gameInfo.liveAwayScore<br>- basketballInfo（sportType 2）与 footballInfo（sportType 3）：homeGameScore、awayGameScore、homeOverTimeScore、awayOverTimeScore；footballInfo 另含 homeCurrentPoint、awayCurrentPoint<br>仅适用于 sportType 2、3、4、24、26、28、32、47，其他体育项目一律为 false|No|-|
|hideTimer|bool|是否隐藏比赛计时<br>true：gameInfo.inPlayTime 回传 ""（空字符串，不是 null）<br>false：gameInfo.inPlayTime 回传实际比赛时间|No|-|
#### **TeamInfo**
```
{
	"homeId": int,
	"homeName": string,
	"homeIconUrl": string
	"awayId": int,
	"awayName": string,
	"awayIconUrl": string
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeId|int|主队ID|Yes|$filter=homeId eq 17892|
|homeName|string|主队名称|Yes|$filter=contains(homename,'Field')|
|homeIconUrl|string|主队队徽URL, 如果图片不存在请使用预设主队队徽URL<br>{domain}/TeamImg/team_flag_home.png<br>domain请用homeIconUrl返回的domain取代|No|-|
|awayId|int|客队ID|Yes|$filter=awayid eq 714227|
|awayName|string|客队名称 |Yes|$filter=contains(awayname,'Lakers')|
|awayIconUrl|string|客队队徽URL, 如果图片不存在请使用预设客队队徽URL<br>{domain}/TeamImg/team_flag_away.png<br>domain请用homeIconUrl返回的domain取代|No|-|

#### **GameInfo**
```
{
	"livePeriod": byte,
	"clockDirection": string,
	"seconds": int,
	"isNeutral": bool,
	"isHt": bool,
	"isBreak": bool,
	"isClosed": bool,
	"inJuryTime": byte,
	"delayLive": bool,
	"gameStatus" byte,
	"inPlayTime": string,
	"liveHomeScore": int,
	"liveAwayScore": int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|livePeriod|byte|目前进行到第几节<br>如果值为 0，则前端不显示时间。这意味着比赛正处于特殊时期。<br>仅支援以下运动类型:<br>1: 足球 <br>2: 篮球 <br>3: 美式足球 <br>4: 冰上曲棍球<br>9: 羽毛球<br>24: 手球<br>26: 橄榄球<br>43: 电子竞技|No|—|
|clockDirection|string|赛事时间计算方式<br>inc：从0开始计数到赛事结束<br> dec：从特定值开始计数到0|No|—|
|seconds|int|当前赛事时间以秒为单位。<br>仅支援以下运动类型:<br>1: 足球 <br>2: 篮球 <br>3: 美式足球 <br>4: 冰上曲棍球<br>24: 手球<br>26: 橄榄球<br>43: 电子竞技|No|—|
|isNeutral|bool|是否为中立场|No|—|
|isHt|bool|是否为中场休息|No|—|
|isBreak|bool|赛事是否中断(休息时间)|No|—|
|isClosed|bool|赛事是否关闭|No|—|
|inJuryTime|byte|伤停时间|No|—|
|delayLive|bool|赛事是否延迟|No|—|
|gameStatus|byte|球赛状态<br>1=PRC(有可能被判红牌) <br>2=PPen(有可能被判点球) <br>3=VAR(视频助理裁判) <br>4=Penalty(点球) <br>5=Injury(球员受伤) <br>6=Sudden Death(骤死赛) <br>7=HPEN(主队点球) <br>8=APEN(客队点球) |No|—|
|inPlayTime|string|目前赛事时间|No|适用足球(1)/篮球(2)/美式足球(3)/冰上曲棍球(4)/虚拟篮球(134)|
|liveHomeScore|int|主队滚球分数<br/>(Pingoal賽事不顯示比分，請依照視頻為主)|No|—|
|liveAwayScore|int|客队滚球分数<br/>(Pingoal賽事不顯示比分，請依照視頻為主)|No|—|

#### **SoccerInfo**
```
{
	"homeRedCard":byte,
	"awayRedCard":byte,
	"homeYellowCard":byte,
	"awayYellowCard":byte
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeRedCard|byte|主场红牌数|No|—|
|awayRedCard|byte|客场红牌数|No|—|
|homeYellowCard|byte|主场黄牌数|No|—|
|awayYellowCard|byte|客场黄牌数|No|—|

#### **TennisInfo**
```
{
	"homeGameScore": int[],
	"awayGameScore": int[],
	"homePointScore": string,
	"awayPointScore": string,
	"currentSet": int,
	"currentServe": int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|主队每盘获得局数|No|—|
|awayGameScore|int[]|客队每盘获得局数|No|—|
|homePointScore|string|主队目前局数比分|No|—|
|awayPointScore|string|客队目前局数比分|No|—|
|currentSet|int|目前盘数|No|—|
|currentServe|int|目前发球方<br/>0=无发球方 1=主队 2=客队|No|—|

#### **BeachVolleyBallInfo**
```
{
	"homeGameScore": int[],
	"awayGameScore": int[],
	"currentSet": int,
	"currentServe": int,
	"playerInjury": int,
	"isRain" bool`
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|主队每盘获得局数|No|—|
|awayGameScore|int[]|客队每盘获得局数|No|—|
|currentSet|int|目前盘数|No|—|
|currentServe|int|目前发球方<br/>0=无发球方 1=主队 2=客队|No|—|
|playerInjury|int|哪支队伍有人受伤<br>0=no one(无), 1=home(主队), 2=away(客队), 3=both(两队) |No|—|
|isRain|bool|是否为雨天|No|—|

#### **ESportInfo**
```
{
	"bestOfMap": int,
	"isStartingSoon": bool,
	"moveBO3Down": bool,
	"overTimeSession": int,
	"leagueGroup": string,
	"leagueGroupId": int
}
```
| Name| Format | Description                                                                      | Queryable | Query Example |
| ------ | ------ |----------------------------------------------------------------------------------| ------ | ------ |
|bestOfMap|int| Best Of Map标识会打几个地图                                                              |No|—|
|isStartingSoon|bool| 是否即将开赛                                                                           |No|—|
|moveBO3Down|bool| 控制是否显示网页的旗帜                                                                      |No|—|
|overTimeSession|int| 游戏名称<br> [overTimeSession](#overTimeSession) |Yes|$filter=overTimeSession eq 1|
|leagueGroup|string| 电子竞技联赛名称                                                                         |No|—|
|leagueGroupId|int| 电子竞技联赛ID                                                                         |Yes|$filter=leagueGroupId eq 208 <br>[參考 E-Sports Group](https://github.com/Saba-sports/OddsDirectAPI_CN/wiki/E%E2%80%90Sports%E2%80%90Group%E2%80%90Enumeration)|

#### **overTimeSession**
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


#### **BasketballInfo**
```
{
	"homeGameScore": int[],
	"awayGameScore": int[],
	"latestLivePeriod":int,
	"homeOverTimeScore": int,
	"awayOverTimeScore": int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|主队目前得分|No|—|
|awayGameScore|int[]|客队目前得分|No|—|
|latestLivePeriod|int|目前进行节数|No|—|
|homeOverTimeScore|int|主隊延長賽得分|No|—|
|awayOverTimeScore|int|客队延长赛得分|No|—|
#### **BaseballInfo**
```
{
	"homeGameScore": int[],
	"awayGameScore": int[],
	"homeOverTimeScore": int,
	"awayOverTimeScore": int,
	"baseHasRunner": bool[],
        "currentInning": int,
        "currentBattingTeam": int,
        "currentOuts": int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|主队目前得分|No|—|
|awayGameScore|int[]|客队目前得分|No|—|
|homeOverTimeScore|int|主隊延長賽比分|No|—|
|awayOverTimeScore|int|客队延长赛比分|No|—|
|baseHasRunner|bool[]|垒上是否有跑者<br>第一笔项目为一垒是否有跑者，二、三垒以此类推|No|—|
|currentInning|int|目前局数|No|—|
|currentBattingTeam|int|目前打击队伍<br>1=主队，2=客队|No|—|
|currentOuts|int|目前出局数|No|—|
#### **VolleyballInfo**
```
{
	"homeGameScore": int[],
	"awayGameScore": int[],
	"homePointScore":int,
	"awayPointScore":int,
	"currentServe":int, 
	"homeCurrentPoint":int,
	"awayCurrentPoint":int,
	"playerInjury":int,
        "lastestLivePeriod":int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|主队每盘获得局数|No|—|
|awayGameScore|int[]|客队每盘获得局数|No|—|
|homePointScore|int|主队目前总比分|No|—|
|awayPointScore|int|客队目前总比分|No|—|
|currentServe|int|目前发球方<br/>0=无发球方 1=主队 2=客队|No|—|
|homeCurrentPoint|int|主队目前比分|No|—|
|awayCurrentPoint|int|客队目前比分|No|—|
|playerInjury|int|哪支队伍有人受伤<br>0=no one(无), 1=home(主队), 2=away(客队), 3=both(两队) |No|—|
|latestLivePeriod|int|目前进行的节数|No|—|
#### **FootballInfo**
```
{
    "homeGameScore": int[],
    "awayGameScore": int[],
    "homeCurrentPoint":int,
    "awayCurrentPoint":int,
    "homeOverTimeScore":int, 
    "awayOverTimeScore":int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|主队每盘获得局数|No|—|
|awayGameScore|int[]|客队每盘获得局数|No|—|
|homeCurrentPoint|int|主队目前比分|No|—|
|awayCurrentPoint|int|客队目前比分|No|—|
|homeOverTimeScore|int|主隊延長賽比分|No|—|
|awayOverTimeScore|int|客隊延長賽比分|No|—|
#### **TableTennisInfo**
```
{
	"homeGameScore": int[],
	"awayGameScore": int[],
        "homeCurrentPoint":int,
	"awayCurrentPoint":int,
	"homeSetScore":int,
	"awaySetScore":int,
        "isRain":bool,
        "playerInjury":int,
        "CurrentSet":int,
	"currentServe":int 
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|主队每盘获得局数|No|—|
|awayGameScore|int[]|客队每盘获得局数|No|—|
|homeCurrentPoint|int|主队目前比分|No|—|
|awayCurrentPoint|int|客队目前比分|No|—|
|homeSetScore|int|主队获得盘数|No|—|
|awaySetScore|int|客队获得盘数|No|—|
|isRain|bool|是否为雨天|No|—|
|playerInjury|int|哪支队伍有人受伤<br>0=no one(无), 1=home(主队), 2=away(客队), 3=both(两队) |No|—|
|CurrentSet|int|目前盘数|No|—|
|currentServe|int|目前发球方<br/>0=无发球方 1=主队 2=客队|No|—|
#### **BadmintonInfo**
```
{
	"homeGameScore": int[],
	"awayGameScore": int[],
        "homeCurrentPoint":int,
	"awayCurrentPoint":int,
	"homeSetScore":int,
	"awaySetScore":int,
        "playerInjury":int,
        "currentSet":int,
	"currentServe":int 
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|homeGameScore|int[]|主队每盘获得局数|No|—|
|awayGameScore|int[]|客队每盘获得局数|No|—|
|homeCurrentPoint|int|主队目前比分|No|—|
|awayCurrentPoint|int|客队目前比分|No|—|
|homeSetScore|int|主队获得盘数|No|—|
|awaySetScore|int|客队获得盘数|No|—|
|playerInjury|int|哪支队伍有人受伤<br>0=no one(无), 1=home(主队), 2=away(客队), 3=both(两队) |No|—|
|currentSet|int|目前盘数|No|—|
|currentServe|int|目前发球方<br/>0=无发球方 1=主队 2=客队|No|—|
#### ~~**KabaddiInfo**~~ （已移除）
此对象已移除。
```
{
	"homePoint": int,
	"awayPoint": int,
	"homeFirstHalfPoint": int,
	"homeSecondHalfPoint": int,
	"homeFirstHalfOverTimePoint": int,
	"homeSecondHalfOverTimePoint": int,
	"homeGoldenRaidPoint": int,
	"awayFirstHalfPoint": int,
	"awaySecondHalfPoint": int,
	"awayFirstHalfOverTimePoint": int,
	"awaySecondHalfOverTimePoint": int,
	"awayGoldenRaidPoint": int,
	"turn": int,
	"interrupted": int,
	"latestLivePeriod": int,
	"hideLiveScore": int
}
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|~~homePoint~~|~~int~~|~~主队当前比赛得分~~|~~No~~|—|
|~~awayPoint~~|~~int~~|~~客队当前比赛得分~~|~~No~~|—|
|~~homeFirstHalfPoint~~|~~int~~|~~主队上半场得分~~|~~No~~|—|
|~~homeSecondHalfPoint~~|~~int~~|~~主队下半场得分~~|~~No~~|—|
|~~homeFirstHalfOverTimePoint~~|~~int~~|~~主队加时赛第1节得分~~|~~No~~|—|
|~~homeSecondHalfOverTimePoint~~|~~int~~|~~主队加时赛第2节得分~~|~~No~~|—|
|~~homeGoldenRaidPoint~~|~~int~~|~~主队黄金突袭得分~~|~~No~~|—|
|~~awayFirstHalfPoint~~|~~int~~|~~客队上半场得分~~|~~No~~|—|
|~~awaySecondHalfPoint~~|~~int~~|~~客队下半场得分~~|~~No~~|—|
|~~awayFirstHalfOverTimePoint~~|~~int~~|~~客队加时赛第1节得分~~|~~No~~|—|
|~~awaySecondHalfOverTimePoint~~|~~int~~|~~客队加时赛第2节得分~~|~~No~~|—|
|~~awayGoldenRaidPoint~~|~~int~~|~~客队黄金突袭得分~~|~~No~~|—|
|~~turn~~|~~int~~|~~回合<br/>0=无发球方 1=主队 2=客队~~|~~No~~|—|
|~~interrupted~~|~~int~~|~~比赛中断~~|~~No~~|—|
|~~latestLivePeriod~~|~~int~~|~~目前进行的节数~~|~~No~~|—|
|~~hideLiveScore~~|~~int~~|~~隐藏实时比分<br/>0=显示 1=隐藏~~|~~No~~|—|

#### ~~**CricketInfo**~~ （已移除）
此对象已移除。
```
{
  "latestLivePeriod": int,
  "hideLiveScore": int,
  "battingGroupNumber": int,
  "turn": int,
  "firstInnsHomeRuns": int,
  "secondInnsHomeRuns": int,
  "firstInnsHomeWicket": int,
  "secondInnsHomeWicket": int,
  "superOverHomeRuns": int,
  "superOverHomeWicket": int,
  "firstInnsAwayRuns": int,
  "secondInnsAwayRuns": int,
  "firstInnsAwayWicket": int,
  "secondInnsAwayWicket": int,
  "superOverAwayRuns": int,
  "superOverAwayWicket": int,
  "currentOver": int,
  "currentBall": int,
  "lastBall1": string,
  "lastBall2": string,
  "lastBall3": string,
  "lastBall4": string,
  "lastBall5": string,
  "lastBall6": string,
  "lastWicketRuns": int,
  "firstInnsHome4s": int,
  "firstInnsAway4s": int,
  "firstInnsHome6s": int,
  "firstInnsAway6s": int,
  "secondInnsHome4s": int,
  "secondInnsAway4s": int,
  "secondInnsHome6s": int,
  "secondInnsAway6s": int,
  "match4s": int,
  "match6s": int,
  "batsman1Runs": int,
  "batsman2Runs": int,
  "batsmanTurn": int,
  "batsman1Balls": int,
  "batsman1StrikeRate": int,
  "batsman1Fours": int,
  "batsman1Sixes": int,
  "batsman2Balls": int,
  "batsman2StrikeRate": int,
  "batsman2Fours": int,
  "batsman2Sixes": int,
  "firstInnsHomeExtra": int,
  "firstInnsAwayExtra": int,
  "secondInnsHomeExtra": int,
  "secondInnsAwayExtra": int,
  "bowlerTeamId": int,
  "bowlerOver": int,
  "bowlerMaidens": int,
  "bowlerRuns": int,
  "bowlerWickets": int,
  "bowlerEconomyRate": int,
  "hideBowlerInfo": int,
  "hidePhase2Info": int
}
```
| Name                   | Format | Description | Queryable | Query Example | Notes |
|------------------------|--------|-------------|-----------|----------------|-------|
| ~~latestliveperiod~~       | ~~int~~    | ~~当前进行的节数~~ | ~~No~~ | — | — |
| ~~hidelivescore~~          | ~~int~~    | ~~隐藏实时比分<br/>0=显示 1=隐藏 <br/>2=隐藏over/ball，只显示runs/wicket<br/>3=隐藏ball，只显示runs/wicket/over~~ | ~~No~~ | — | ~~0=显示<br>1=隐藏（cricketInfo = null，不会返回任何字段）<br>2=隐藏over/ball，仅显示得分/出局数（隐藏currentOver、currentBall、lastBall1、lastBall2、lastBall3、lastBall4、lastBall5、lastBall6、batsman1Balls、batsman2Balls、bowlerOver）<br>3=隐藏ball，仅显示得分/出局数/局数（隐藏currentBall、lastBall1、lastBall2、lastBall3、lastBall4、lastBall5、lastBall6、batsman1Balls、batsman2Balls）~~ |
| ~~battinggroupnumber~~     | ~~int~~    | ~~谁先攻<br/>1=主队 2=客队~~ | ~~No~~ | — | ~~1=主队；2=客队~~ |
| ~~turn~~                   | ~~int~~    | ~~回合<br/>0=无发球方 1=主队 2=客队~~ | ~~No~~ | — | ~~0=无发球方；1=主队；2=客队~~ |
| ~~firstinnshomeruns~~      | ~~int~~    | ~~第一局主队得分~~ | ~~No~~ | — | — |
| ~~secondinnshomeruns~~     | ~~int~~    | ~~第二局主队得分~~ | ~~No~~ | — | — |
| ~~firstinnshomewicket~~    | ~~int~~    | ~~第一局主队出局数~~ | ~~No~~ | — | — |
| ~~secondinnshomewicket~~   | ~~int~~    | ~~第二局主队出局数~~ | ~~No~~ | — | — |
| ~~superoverhomeruns~~      | ~~int~~    | ~~超级轮（加赛）主队得分~~ | ~~No~~ | — | — |
| ~~superoverhomewicket~~    | ~~int~~    | ~~超级轮（加赛）主队出局数~~ | ~~No~~ | — | — |
| ~~firstinnsawayruns~~      | ~~int~~    | ~~第一局客队得分~~ | ~~No~~ | — | — |
| ~~secondinnsawayruns~~     | ~~int~~    | ~~第二局客队得分~~ | ~~No~~ | — | — |
| ~~firstinnsawaywicket~~    | ~~int~~    | ~~第一局客队出局数~~ | ~~No~~ | — | — |
| ~~secondinnsawaywicket~~   | ~~int~~    | ~~第二局客队出局数~~ | ~~No~~ | — | — |
| ~~superoverawayruns~~      | ~~int~~    | ~~超级轮（加赛）客队得分~~ | ~~No~~ | — | — |
| ~~superoverawaywicket~~    | ~~int~~    | ~~超级轮（加赛）客队出局数~~ | ~~No~~ | — | — |
| ~~currentover~~            | ~~int?~~   | ~~当前局数~~ | ~~No~~ | — | — |
| ~~currentball~~            | ~~int?~~   | ~~当前球数~~ | ~~No~~ | — | — |
| ~~lastball1~~              | ~~string?~~| ~~最近第 1 球的得分或状态~~ | ~~No~~ | — | — |
| ~~lastball2~~              | ~~string?~~| ~~最近第 2 球的得分或状态~~ | ~~No~~ | — | — |
| ~~lastball3~~              | ~~string?~~| ~~最近第 3 球的得分或状态~~ | ~~No~~ | — | — |
| ~~lastball4~~              | ~~string?~~| ~~最近第 4 球的得分或状态~~ | ~~No~~ | — | — |
| ~~lastball5~~              | ~~string?~~| ~~最近第 5 球的得分或状态~~ | ~~No~~ | — | — |
| ~~lastball6~~              | ~~string?~~| ~~最近第 6 球的得分或状态~~ | ~~No~~ | — | — |
| ~~lastwicketruns~~         | ~~int~~    | ~~最近一次出局得分~~ | ~~No~~ | — | — |
| ~~firstinnshome4s~~        | ~~int~~    | ~~第一局主队四分打数~~ | ~~No~~ | — | — |
| ~~firstinnsaway4s~~        | ~~int~~    | ~~第一局客队四分打数~~ | ~~No~~ | — | — |
| ~~firstinnshome6s~~        | ~~int~~    | ~~第一局主队六分打数~~ | ~~No~~ | — | — |
| ~~firstinnsaway6s~~        | ~~int~~    | ~~第一局客队六分打数~~ | ~~No~~ | — | — |
| ~~secondinnshome4s~~       | ~~int~~    | ~~第二局主队四分打数~~ | ~~No~~ | — | — |
| ~~secondinnsaway4s~~       | ~~int~~    | ~~第二局客队四分打数~~ | ~~No~~ | — | — |
| ~~secondinnshome6s~~       | ~~int~~    | ~~第二局主队六分打数~~ | ~~No~~ | — | — |
| ~~secondinnsaway6s~~       | ~~int~~    | ~~第二局客队六分打数~~ | ~~No~~ | — | — |
| ~~match4s~~                | ~~int~~    | ~~全场四分打总数~~ | ~~No~~ | — | — |
| ~~match6s~~                | ~~int~~    | ~~全场六分打总数~~ | ~~No~~ | — | — |
| ~~batsman1runs~~           | ~~int?~~   | ~~第一击球手得分~~ | ~~No~~ | — | — |
| ~~batsman2runs~~           | ~~int?~~   | ~~第二击球手得分~~ | ~~No~~ | — | — |
| ~~batsmanturn~~            | ~~int?~~   | ~~当前击球手<br/>0=隐藏 1=第一击球手 2=第二击球手~~ | ~~No~~ | — | ~~0=隐藏（如果为0，不显示字段：batsman1Runs、batsman2Runs、batsmanturn、batsman1Balls、batsman1StrikeRate、batsman1Fours、batsman1Sixes、batsman2Balls、batsman2StrikeRate、batsman2Fours、batsman2Sixes）<br>1=第一击球手；2=第二击球手~~ |
| ~~batsman1balls~~          | ~~int?~~   | ~~第一击球手击球数~~ | ~~No~~ | — | — |
| ~~batsman1strikerate~~     | ~~int?~~   | ~~第一击球手击球成功率~~ | ~~No~~ | — | — |
| ~~batsman1fours~~          | ~~int?~~   | ~~第一击球手四分打数~~ | ~~No~~ | — | — |
| ~~batsman1sixes~~          | ~~int?~~   | ~~第一击球手六分打数~~ | ~~No~~ | — | — |
| ~~batsman2balls~~          | ~~int?~~   | ~~第二击球手击球数~~ | ~~No~~ | — | — |
| ~~batsman2strikerate~~     | ~~int?~~   | ~~第二击球手击球成功率~~ | ~~No~~ | — | — |
| ~~batsman2fours~~          | ~~int?~~   | ~~第二击球手四分打数~~ | ~~No~~ | — | — |
| ~~batsman2sixes~~          | ~~int?~~   | ~~第二击球手六分打数~~ | ~~No~~ | — | — |
| ~~firstinnshomeextra~~     | ~~int~~    | ~~第一局主队额外得分~~ | ~~No~~ | — | — |
| ~~firstinnsawayextra~~     | ~~int~~    | ~~第一局客队额外得分~~ | ~~No~~ | — | — |
| ~~secondinnshomeextra~~    | ~~int~~    | ~~第二局主队额外得分~~ | ~~No~~ | — | — |
| ~~secondinnsawayextra~~    | ~~int~~    | ~~第二局客队额外得分~~ | ~~No~~ | — | — |
| ~~bowlerteamid~~           | ~~int?~~   | ~~当前投球队 ID~~ | ~~No~~ | — | — |
| ~~bowlerover~~             | ~~int?~~   | ~~投球手已投局数~~ | ~~No~~ | — | — |
| ~~bowlermaidens~~          | ~~int?~~   | ~~无失分局数~~ | ~~No~~ | — | — |
| ~~bowlerruns~~             | ~~int?~~   | ~~投球手失分~~ | ~~No~~ | — | — |
| ~~bowlerwickets~~          | ~~int?~~   | ~~投球手取得的出局数~~ | ~~No~~ | — | — |
| ~~bowlereconomyrate~~      | ~~int?~~   | ~~投球手节分率~~ | ~~No~~ | — | — |
| ~~hidebowlerinfo~~         | ~~int~~    | ~~是否隐藏投球手信息<br/>1=隐藏 0=显示~~ | ~~No~~ | — | ~~0=显示；1=隐藏（隐藏字段：bowlerTeamId、bowlerOver、bowlerMaidens、bowlerRuns、bowlerWickets、bowlerEconomyRate）~~ |
| ~~hidephase2info~~         | ~~int~~    | ~~是否隐藏第二阶段信息<br/>1=隐藏 0=显示<br/>目前未使用~~ | ~~No~~ | — | ~~目前未使用~~ |

### **Market**
盘口相关信息请参阅[GetMarkets]( /Saba-sports/OddsDirectAPI_CN/wiki/GetMarkets)
