此API用于取得体育视频连结

## Request
```http request
GET  /sports/{version}/GetStreaming?sportType=xx&streamingOption=xx&channelCode=xx
Accept: application/json
Accept-Encoding: br, gzip, deflate
Authorization: Bearer {JWT token}
```
| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
|sportType|int|Yes|体育项目ID|
|streamingOption|int|Yes|视频ID (从`/GetEvents`API 取得)|
|channelCode|string|Yes|视频代码 (从`/GetEvents`API 取得)|

## Response
```
{    
    "StreamingUrlH5": string,
    "StreamingUrlCN": string,
    "StreamingUrlNonCN": string, 
} 
```
| Name| Format | Description | Queryable | Query Example |
| ------ | ------ | ------ | ------ | ------ |
|streamingUrlH5|string|H5 视频链结|No|—|
|streamingUrlCN|string|.m3u8 格式视频链结(用于中国观看者)|No|—|
|streamingUrlNonCN|string|.m3u8 格式视频链结(用于非中国观看者)|No|—|

