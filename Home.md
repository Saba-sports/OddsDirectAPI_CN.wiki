**Saba体育**提供领先行业的体育博彩，提供超过60多种体育活动，每月提供数千种赛事和盘口信息。我们关注每一项体育赛事，并采取迅速而良好的行动，以帮助我们的运营商维持优质的产品和可观的利润。

该文件在提供有关极速数据源(Odds Direct API)细节的信息。运营商和开发人员可以了解如何使用此API来客制自己的前端页面，完成最终用户的体育应用程序。更具体地说，我们将专注于：
* 如何设置和认证以开始开发和运行应用程序。
* 如何建立查询。
* 如何读取回应信息。


## 版本信息
极速数据源(Odds Direct API)当前为**v1**版本。

<details open><summary>v1 版本</summary>

### v1.33
* `GetSingleTicket`、`GetParlayTickets`、`PlaceParlayBet`、`GetSystemParlayDetails`、`GetBetDetails` 及 `B045` 错误：比分字段仅 sportType 1（足球）、49（室内足球）、51（沙滩足球）、44（泰拳）、161（百练赛）回传值，其他运动回传 null（44 的值是回合数，161 的值是球数，不是比分）；`liveHomeScore`、`liveAwayScore`、`homeScore`、`awayScore` 由 `int` 改为 `int?`
* 以上 API 及 `GetGameDetails` 移除 v1.32 添加的 `hideLiveScore`

### v1.32
* `GetSingleTicket`、`GetParlayTickets`、`PlaceParlayBet`、`GetSystemParlayDetails`、`GetGameDetails`、`GetBetDetails` 添加 `hideLiveScore`；隐藏实时比分时，比分字段回传 0

### v1.31
* 新增 API：GetHotComboRecommendTickets 和 GetSoldOutTickets。
* PlaceParlayBet 新增支持 HotCombo 功能。

### v1.30
* `GetEvents` 移除 `cricketInfo` 及 `kabaddiInfo`，添加 `hideLiveScore` 及 `hideTimer`

### v1.29
* `GetEvents` 的 'gameStatus' 添加新的 status HPEN (主隊點球) 和 APEN (客隊點球)

### v1.28
* `GetEventResults` 添加 `baseballHits`

### v1.27
* `GetEvents` & `GetMarkets` 添加 `supportBetBuilderPlus`

### v1.26
* 支持篮球球员投注类型 653～688 & `GetEventResults` 添加 `playerDetails`

### v1.25
* 修改 priceOption = 1 (better odds) & priceOption = 2 (any odds) 至 `PlaceParlayBet`

### v1.24
* 添加 isVirtual 可选参数至 `GetSports`, `GetSports Push`, `GetLeagues`, `GetLeagues Push`

### v1.23
* GetPromotion 添加 Odata 额外可选参数 `currency`

### v1.22
* 添加 Betby betTypes `13000` ~ `13011`

### v1.21
* Reference 添加 `Main Bet Type`

### v1.20
* 添加 `kabaddiInfo` & `leagueGrouping` 资料至 `/sports/v1/GetEvents`

### v1.19
* 添加 `/betting/v1/DoBatchPlaceBet`

### v1.18
* 添加 `eventId` 及 `betType` 至 `GetMarkets Push Change Data`

### v1.17
* 添加 `/sports/v1/GetHotEvents` 及 `/sports/v1/GetHotBetting`

### v1.16
* `CheckUserBalance` 添加 **B041** 错误作为不支持单一钱包之提示

### v1.15
* `GetSports` & `GetSports Push` 添加 `liveParlayGame`，修改 `ParlayGame` 計算規則

### v1.14
* `GetMarkets` & `GetMarkets Push` 添加 `showCategory` 支援 `3-1 Corners` & `3-2 Bookings`

### v1.13
* 开放電競新玩法 BetType `9089` ~ `9142`

### v1.12
* 新增支援印尼文

### v1.11
* 开放排球新玩法 BetType `3900` ~ `3918`

### v1.10
* `GetEvents` 添加 `basketBallInfo`, `baseBallInfo`, `volleyBallInfo`

### v1.9
* `GetEvents` 添加 `leagueIconUrl`

### v1.8
* `/GetOutrights`的`eventStatus`改為`outrightStatus`

### v1.7
* 添加 `eventId`在`/GetEventResult`的`soccerDetail.specialData`
* 添加 `deathSuddenPenaltySequence`、`isPenaltyHandicap`、`isPenaltyOverUnder`在`/GetEventResult`的`soccerDetail`

### v1.6
* 添加 **B036** 错误作为`/GetParlayTickets` API 当输入无效组合时返回。

### v1.5
* 添加 `resourceId`参数作为`/GetBetDetails` API 的返回参数。

### v1.4
* 添加 `/GetStreaming` 新增 `StreamingUrlStreamer` 显示主播串流链结。

### v1.3
* 添加 `/GetParlayTickets` 输入参数 `language` 且新增 `comboTypeName` 显示串关组合名称含注单张数。
* 添加 `/GetBetDetails` 新增 `globalShowTime` 显示开赛时间。

### v1.2
* 添加 3个用于实时兑现的API`/GetCashoutPrice`、`/SellBack` & `/CheckSellingStatus`。
* 添加 3个用于的获取赛果信息的API`/GetSportResults`、`/GetEventResults` & `/GetOutrightResults`。 
* 修改 `/GetBetDetails` API，支援实时兑现显示，添加 2个参数`alreadyCashout` & `cashoutPrice`，移除 1个参`cashouts`。

### v1.1
* 发布版本 v1。
* 修改 `PlaceParlayBet`流程，针对原**B006,B007,B008,B009,B010,B011,B012**错误，调整成回复`betStatus=1`(下注失败)且返回最新`priceInfo`。
</details>

<details><summary>beta 版本</summary>

### beta.13
* 添加 [Event and Market Status Information(赛事盘口状态对照表)](/Saba-sports/OddsDirectAPI/wiki/Event-Market-Status-Description) 。
* 修改 `/GetMarket` 参数`category`投注类型分类说明。
* 修改 所有的API输入参数为驼峰式命名。
* 添加 `/GetEvents` 参数`livePeriod`说明。

### beta.12
* 添加 `/CheckUserBalance` 获取会员余额信息。
* 添加 `/GetMaintenanceTime` 获取系统维护时间。
* 修改 `/GetGameDetails` 支援多语系查询。

### beta.11 
* 修改 `/GetSingleTicket` & `/GetParlayTickets` 如果球头无意义 point 回传null

### beta.10
* 添加 Betting Flow
* 添加 `/CheckWaitingTicketStatus` 获取该注单状态信息。
* 添加 `/GetSystemParlayDetails` 获取System Parlay 中的下注详细资料。
* 添加 `/GetGameDetails` 获取赛事结果等相关信息。

### beta.9
* 添加 `Language`参数作为`PlaceBet`、`PlaceParlayBet`、`PlaceOutrightBet` API 的请求参数。
* 添加 `StreamingUrl`参数作为`/GetStreaming` API 的返回参数。
* 添加 `/GetOutrightTicket` API 用于获取 maxbet 和 minbet。 

### beta.8
* 添加 匿名登入功能。
* 添加 `/GetAnnouncement`API, 透过指定时间区间获取区间内之平台公告。
* 支持`GetSports`,`GetLeagues`,`GetEvents`,`GetMarkets` 和 `GetOutrights`**Server-Sent Event**訂閱推送数据。

### beta.7
* 添加 `clockDirection`&`seconds`参数在`/GetEvents`API中, 以支援更详细的赛事时间细节。
* 添加 `beachVolleyBallInfo`参数在`/GetEvents`API中, 以支援沙滩排球的赛事相关信息。
* 添加 API所需的壓縮協議(Accept-Encoding)。
* 修改 GetCashoutInfo API, 以支援多筆票券查詢实时兑现相关信息。

### beta.6
* 添加 `isCashout`参数在`/GetEvents`API中。
* 添加 `outrightGame`参数在`/GetSports`API中。 
* 添加 `/GetStraming`API来获取体育视频连结。
* 添加 4个用于Cashout的API`/GetCashoutInfo`,`/GetCashouInfoByCustomer`,`/SellBack`,`/CheckSellingStatus`。
* 添加 `cashoutEnabled`&`cashouts` 参数在`/GetBetDetails`API中。
* 添加 `streamingOption` & `channelCode`参数在`/GetEvents`API中,並刪除了`virtualgameinfo`參數。

### beta.5
* 修改 `/login`和`/refreshToken`输入参数。

### beta.4
* 添加 `marketCount`和`marketCategories`参数在`/GetEvents`API中。
* 修改 队伍名称的空格字符。
* 修改 GetEvents API的回應，默认情况下仅返回主要盘口信息。

### beta.3
* 添加 `liveGameCount`参数在`/GetSports`和`/GetLeagues`API中，以获取所有的滚球赛事数量。
* 修改`/GetMarkets`API，将无意义的球头返回为空（参数`point`格式修改为decimal?)。
* 修改 `/GetMarkets`API，将在查询单个event时返回所有盘口信息。

### beta.2
* 添加 新的staging 环境`apistaging.wx7777.com`，旧的环境将在不久后失效。 
* 添加 `kickOffTime` & `homeIconUrl` & `awayIconUrl`在`/GetEvents`中。
* 添加 `GetPromotions`API来获取热门推荐赛事相关信息包含部分盘口信息

### beta.1 
* 添加 `isLive`查询选项在`/GetEvents`中。
* 添加 `placeOutrightBet`API来下注优胜冠军。
* 修改 `/GetMarkets`中OddsPriceInfo class 参数修改为decimal格式。

</details>