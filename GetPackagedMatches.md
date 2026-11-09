此API用于获取組合賽事清單

## Request
```http request
GET  /sports/{version}/GetPackagedMatches?matchid=&language=
Accept: application/json
Accept-Encoding: br, gzip, deflate
X-Forwarded-For: client ip (如果通过代理使用API需要额外带入)
Authorization: Bearer {JWT token}
```

| Parameter | Description |
| ------ | ------ |
| matchid | 指定赛事id |
| language | 指定欲回应的数据语系，请参阅[Language Table](/Saba-sports/OddsDirectAPI_CN/wiki/Language-Table) |

## Response
```
[
    {
        "matchId": 133008834,
        "homeId": 15228,
        "awayId": 43911,
        "gameDate": "2026-08-31T22:00:00",
        "homeTeamName": "Defensa y Justicia",
        "awayTeamName": "CA Platense"
    },
    ...
]
 
```

### **Packaged Matches**

| Name| Format | Description | 
| ------ | ------ | ------ | 
| matchId | int | 赛事ID | 
| homeId | int | 主队ID | 
| awayId | int | 客队ID |
| gameDate | int | 赛事时间 | 
| homeTeamName | string | 主队名称 | 
| awayTeamName | string | 客队名称 | 

