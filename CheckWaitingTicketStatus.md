利用注单编号获取该注单状态信息。 

## Request
```http request
GET  /betting/{version}/CheckWaitingTicketStatus?transId=123456
Accept: application/json
Authorization: Bearer {JWT token}
```
| Parameter | Format | Mandatory | Description |
| ------ | ------ | ------ | ------ |
| transId | long | Yes | 沙巴注单号码 |

## Response
```
{    
    "transId": long,
    "ticketStatus": string
} 
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
| transId | long | 沙巴注单号码 |
| ticketStatus | string | 注单状态<br>waiting / running /reject |
