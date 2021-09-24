此API用于获取赛事相关信息包含部分盘口信息
* 通过此API在一个请求中订阅更新和检索数据。

## Request
```http request
GET  /sports/stream/{version}/GetEvents?query=$filter=sporttype eq 1&includeMarkets=$filter=bettype eq 128&language=cs
Accept: text/event-stream
Accept-Encoding: br, gzip, deflate(如果可以使用Header)
```

| Parameter | Description |
| ------ | ------ |
| query | 使用Odata指定特定格式的查询 |
| from | 指定赛事开始日期，可以单独输入 |
| until | 指定赛事结束日期，可以单独输入 |
| language | 指定欲回应的数据语系，请参阅[Language Table](/Saba-sports/OddsDirectAPI_CN/wiki/Language-Table) |
| includeMarkets | 此参数仅在 **/GetEvents** 中使用，指定是否有必要回传market讯息。<br>**如果includeMarkets未指定，则默认回传。** <br /> **includeMarkets = $filter=bettype eq 128;** 仅筛选指定条件Market信息。<br> **includeMarkets = none;** 将不回传Market信息。|
| token | 透过 /login或/refreshToken 获得JWT token |
## Response
```
"id": long,
"data": {
    "status": int,
    "message":string,
    "payload": {
        "events":{
            "add": Event[],
            "change":EventChange[],
            "remove":[eventId1,eventId2...]
        },
        "markets": {
            "add": Market[],
            "change":MarketChange[],
            "remove":[marketId1,marketId2...]
        }   
    }
}
```
| Name| Format | Description |
| ------ | ------ | ------ |
|id|long|Server Sent Event的序列号码| 
|data|object||

### Data object
| Name| Format | Description |
| ------ | ------ | ------ |
|status|int|回应的状态代码|
|message|string|回应的状态信息|
|payload|object| |

#### Payload object
| Name| Format | Description |
| ------ | ------ | ------ |
|events|object|赛事信息列表|
|markets|object|盘口信息列表|

##### Events object
| Name| Format | Description |
| ------ | ------ | ------ |
|add|Event array|新添加的赛事信息<br>- Event 请参阅[GetEvents](/Saba-sports/OddsDirectAPI_CN/wiki/GetEvents)|
|change|EventChange array|更新的赛事信息<br>- EventChange 请参阅[EventChange](/Saba-sports/OddsDirectAPI_CN/wiki/SSE-EventChange-Information). |
|remove|int array|删除的赛事ID列表|

##### Markets object
| Name| Format | Description |
| ------ | ------ | ------ |
|add|Market array|新添加的盘口信息<br>- Market 请参阅[GetMarkets](/Saba-sports/OddsDirectAPI_CN/wiki/GetMarkets) |
|change|MarketChange array|更新的盘口信息<br>- MarketChange 请参阅[MarketChange](/Saba-sports/OddsDirectAPI_CN/wiki/SSE-MarketChange-Information).|
|remove|int array|删除的盘口ID列表|

## Status Enumeration
| status状态代码 | message显示讯息 | 说明描述 | 
| ------ | ------ | ------ |
|0|Success|成功|
|1|InitialData|初始數據|
|3|Reset|重新连接|
|97|Invalid Accept-Encoding|无效的編碼压缩格式|
|98|Invalid OData query attributes|Odata查询属性无效或不支援|
|99|System under maintenance|系统正在维护中|
|100|Internal Server Error|服务器发生非预期错误|