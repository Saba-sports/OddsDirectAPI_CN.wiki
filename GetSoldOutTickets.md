
此 API 用于根据指定的卡片 ID 和热门串关类型获取已售罄的注单信息。

## Request
```http request
POST /sports/{version}/GetSoldOutTickets
Accept: application/json
Authorization: Bearer {JWT token}
```
| Name | Format | Description |
| ------ | ------ | ------ |
|cardIds|string|指定需要检查是否售罄的卡片 ID。不能为空、null 或仅包含空白字符。|
|hotCombosType|HotCombosTypeEnum|指定热门串关类型。<br>0: HotCombo<br>1: BetBuilderPlus<br>支持使用枚举名称（不区分大小写）或对应的数值。|

## Response
```
{
    "soldOutTickets": [
        "1102722765-1102737961-1103286932"
    ]
}
```

| Name | Format | Description |
| ------ | ------ | ------ |
|soldOutTickets|string[]|返回已售罄的注单卡片 ID 列表。<br>如果没有已售罄的注单，则返回空数组。|
