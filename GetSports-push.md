此API用于获取每个运动项目的赛事数量及串关赛事数量 
* 通过此API在一个请求中订阅更新和检索数据。

## Request
```http request
GET  /sports/stream/{version}/GetSports?until=2021-02-28&language=cs
Accept: text/event-stream
Accept-Encoding: br, gzip, deflate(如果可以使用Header)
```


| Parameter | Description |
| ------ | ------ |
| query | 使用Odata指定特定格式的查询 |
| from | 指定赛事开始日期，可以单独输入 |
| until | 指定赛事结束日期，可以单独输入 |
| language | 指定欲回应的数据语系，请参阅[Language Table](/Saba-sports/OddsDirectAPI_CN/wiki/Language-Table) |
| token | 透过 /login或/refreshToken 获得JWT token |

## Response
```
"id": long,
"data": {
    "status": int,
    "message":string,
    "payload": {
        "events":{
            "add": Sport[],
            "change":SportChange[],
            "remove":[sporttype1,sporttype2...]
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
|sports|object|体育项目信息列表|

##### Sports object
| Name| Format | Description |
| ------ | ------ | ------ |
|add|Sport array|新添加的体育项目信息<br>- Sport 请参阅[GetSports](/Saba-sports/OddsDirectAPI_CN/wiki/GetSports) |
|change|SportChange array|更新的体育项目信息<br>- 请参考以下内容。|
|remove|int array|删除的体育项目ID列表|

###### SportChange information
| Name| Format | Description |
| ------ | ------ | ------ |
|sportType|int|体育项目ID| 
|liveGameCount|int|该体育项目的滚球赛事数量|
|gameCount|int|该体育项目的非滚球赛事数量|
|parlayGame|int|该体育项目的串关赛事数量|
|outrightGame|int|该体育项目的优胜冠军赛事数量|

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