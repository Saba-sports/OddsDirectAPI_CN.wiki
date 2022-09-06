此API用于获取优胜冠军赛事信息。
* 通过此API在一个请求中订阅更新和检索数据。

## Request
```http request
GET  /sports/stream/{version}/GetOutrights?language=cs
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
id: string\r\n
data: {
    "status": int,
    "message":string,
    "payload": {
        "outrights":{
            "add": Outright[],
            "change":OutrightChange[],
            "remove":[leagueId1,leagueId2...]
        }   
    }
}\r\n\r\n
```
| Name| Format | Description |
| ------ | ------ | ------ |
|id|string|Server Sent Event的序列号码| 
|data|json||

### Data object
| Name| Format | Description |
| ------ | ------ | ------ |
|status|int|回应的状态代码|
|message|string|回应的状态信息|
|payload|object| |

#### Payload object
| Name| Format | Description |
| ------ | ------ | ------ |
|outrights|object|优胜冠军信息列表|

##### Outrights object
| Name| Format | Description |
| ------ | ------ | ------ |
|add|Outright array|新添加的优胜冠军信息<br>- Outright 请参阅[GetOutrights](/Saba-sports/OddsDirectAPI_CN/wiki/GetOutrights) |
|change|OutrightChange array|更新的优胜冠军信息<br>- OutrightChange 请参阅[OutrightChange](/Saba-sports/OddsDirectAPI_CN/wiki/SSE-OutrightChange-Information).|
|remove|int array|删除的优胜冠军联赛ID列表|
