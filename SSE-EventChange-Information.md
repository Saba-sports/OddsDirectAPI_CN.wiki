```
[
   {
      eventId, 
      eventStatus,
      globalShowTime,
      hasLiveMarket,
      marketCount,
      marketCategories,
      gameInfo: {
          livePeriod,
          seconds,
          isNeutral,
          isHt,
          isBreak,
          isClosed,
          inJuryTime,
          gameStatus,
          inPlayTime,
          delayLive,
          liveHomeScore,
          liveAwayScore
      },
      soccerInfo: {
           homeRedCard,
           awayRedCard,
           homeYellowCard,
           awayYellowCard
       },
      tennisInfo: {
           homeGameScore,
           awayGameScore,
           homePointScore,
           awayPointScore,
           currentSet,
           currentServe
       },
       BeachVolleyBallInfo:{
           homeGameScore,
           awayGameScore,
           currentSet,
           currentServe,
           playerInjury,
           isRain,
       },
       ESportInfo:{
           isStartingSoon
       }
   }
]
```

| Name| Format | Description |
| ------ | ------ | ------ |
|eventId|int|赛事ID|
|eventStatus|string|赛事状态<br>running/ closed/ postponed/ deleted|
|globalShowTime|DateTime|开赛时间 (时区**GMT+0**)|
|hasLiveMarket|bool|是否有滚球盘口|
|marketCount|int|该赛事的所有盘口数量|
|marketCategories|int[]|该赛事的所有盘口投注类型<br>0: None (主要) <br>1: FullTime (全场) <br>2: Half (半场) <br>3: Corners (角球)/Bookings (罚牌) <br>4: Intervals (区间) <br>5: Specials (特别产品) <br>6: Players (选手) <br>7: FastMarket (快速盘口) <br>8: Quarter (节) <br>9: ExtraTime (加时) <br>10: Penalty (点球) <br>11-19: E-Sports Map 1-9 (电子竞技适用 – 地图 1~9)|
|gameInfo|GameInfo|球赛相关信息|
|soccerInfo|SoccerInfo|足球相关信息|
|tennisInfo|TennisInfo|网球相关信息|
|BeachVolleyBallInfo|BeachVolleyBallInfo|沙滩排球相关信息|
|ESportInfo|ESportInfo|电子竞技相关信息|

#### GameInfo

| Name| Format | Description |
| ------ | ------ | ------ |
|livePeriod|byte|目前进行到第几节<br>如果值为 0，则前端不显示时间。这意味着比赛正处于特殊时期。|
|seconds|int|当前赛事时间以秒为单位|
|isNeutral|bool|是否为中立场|
|isHt|bool|是否为中场休息|
|isBreak|bool|赛事是否中断(休息时间)|
|isClosed|bool|赛事是否关闭|
|inJuryTime|byte|伤停时间|
|delayLive|bool|赛事是否延迟|
|gameStatus|byte|球赛状态<br>1=PRC(有可能被判红牌) <br>2=PPen(有可能被判点球) <br>3=VAR(视频助理裁判) <br>4=Penalty(点球) <br>5=Injury(球员受伤) <br>6=Sudden Death(骤死赛)|
|inPlayTime|string|目前赛事时间|
|liveHomeScore|int|主队滚球分数|
|liveAwayScore|int|客队滚球分数|

#### SoccerInfo

| Name| Format | Description |
| ------ | ------ | ------ |
|homeRedCard|byte|主场红牌数|
|awayRedCard|byte|客场红牌数|
|homeYellowCard|byte|主场黄牌数|
|awayYellowCard|byte|客场黄牌数|

#### TennisInfo

| Name| Format | Description |
| ------ | ------ | ------ |
|homeGameScore|int[]|主队每盘获得局数|
|awayGameScore|int[]|客队每盘获得局数|
|homePointScore|string|主队目前局数比分|
|awayPointScore|string|客队目前局数比分|
|currentSet|int|目前盘数|
|currentServe|int|目前发球方|

#### BeachVolleyBallInfo

| Name| Format | Description |
| ------ | ------ | ------ |
|homeGameScore|int[]|主队每盘获得局数|
|awayGameScore|int[]|客队每盘获得局数|
|currentSet|int|目前盘数|
|currentServe|int|目前发球方|
|playerInjury|int|哪支队伍有人受伤<br>0=no one(无), 1=home(主队), 2=away(客队), 3=both(两队) |
|isRain|bool|是否为雨天|

#### ESportInfo

| Name| Format | Description |
| ------ | ------ | ------ |
|isStartingSoon|bool|是否即将开赛|
