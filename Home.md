**Saba体育**提供领先行业的体育博彩，提供超过60多种体育活动，每月提供数千种赛事和盘口信息。我们关注每一项体育赛事，并采取迅速而良好的行动，以帮助我们的运营商维持优质的产品和可观的利润。

该文件在提供有关SportsBook Client API细节的信息。运营商和开发人员可以了解如何使用此API来客制自己的前端页面，完成最终用户的体育应用程序。更具体地说，我们将专注于：
* 如何设置和认证以开始开发和运行应用程序。
* 如何建立查询。
* 如何读取回应信息。


## 版本信息
SportsBook Client API 当前为**beta**版本。**Server-Side Event**将在未来释出

### 版本 beta.1 
* 添加 `isLive`查询选项在`/GetEvents`中。
* 添加 `placeOutrightBet`API来下注优胜冠军。
* 添加 `/GetMarkets`参数`category`的说明信息。
* 修改 `/GetMarket`中OddsPriceInfo class 参数修改为decimal格式。

