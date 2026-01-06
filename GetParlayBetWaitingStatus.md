This API is to get the parlay waiting status information by vendor transaction ID.

## **Request**
```http request
GET /betting/{version}/GetParlayBetWaitingStatus?vendorTransId=yes_0106
Content-Type: application/json
Authorization: Bearer {JWT token}

```
| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|VendorTransId|string|50|Yes|指定厂商的交易编号。|

## **Response**
```
{
    "transId": long,
    "sysTransId": long,
    "luckyTransId": long,
    "betStatus": short,
    "parlayInfo": [
        {
            "parlayId": long,
            "ticketStatus": string
        }
    ],
    "singleTicketInfo": [
        {
            "transId": long,
            "ticketStatus": string
        }
    ]
}

```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|transId|long|指定 SABA 系统的交易编号。|
|sysTransId|long|指定系统串关的交易编号。|
|luckyTransId|long|指定 Lucky 串关的交易编号。|
|betStatus|short|指定投注状态。0：成功；1：失败；2：未知|
|parlayInfo|ParlayInfo Array|指定串关票据等待状态信息数组。|
|singleTicketInfo|SingleTicketInfo Array|指定单注票据等待状态信息数组。|

#### **ParlayInfo**
| Parameter | Format | Description |
| ------ | ------ | ------ |
|parlayId|long|指定串关票据 ID。|
|ticketStatus|string|指定票据状态：won/lose/void/running/draw/reject/refund/waiting/null|

#### **SingleTicketInfo**
| Parameter | Format | Description |
| ------ | ------ | ------ |
|parlayId|long|指定串关票据 ID。|
|ticketStatus|string|指定票据状态：won/lose/void/running/draw/reject/refund/waiting/null|