This API is to get the parlay transaction information by vendor transaction ID and transaction ID.

## **Request**
```http request
POST /betting/{version}/CheckParlayBet?VendorTransId=yes_0106&transId=476959837670866948
Content-Type: application/json
Authorization: Bearer {JWT token}
```
| Parameter | Format | Length | Mandatory | Description |
| ------ | ------ | ------ | ------ | ------ |
|VendorTransId|string|50|Yes|Specifies the transaction number of the vendor.|
|transId|long|50|Yes|Specifies the transaction number of saba system.|

## **Response**
```
{
    "transId": long,
    "sysTransId": long,
    "luckyTransId": long,
    "totalStake": decimal,
    "betStatus": short,
    "parlayTicketsInfo": [
        {
            "parlayId": long,
            "ticketStatus": string,
            "betPrice": decimal,
            "currentPrice": decimal
        }
    ],
    "singleTicketsInfo": [
        {
            "transId": long,
            "ticketStatus": string,
            "betPrice": decimal,
            "currentPrice": decimal
        }
    ]
}
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
|transId|long|Specifies the transaction number of saba system.|
|sysTransId|long|Specifies the transaction number of system parlay.|
|luckyTransId|decimal|Specifies the transaction number of lucky parlay.|
|totalStake|decimal|Specifies the total amount of stake.|
|betStatus|short|Specifies the status of betting.<br>0 ：success ；1 ：fail ；2 ：unknown (need to call **/CheckPlaceBet** to confirm the status)|
|parlayTicketsInfo|ParlayTicketInfo Array|Specifies an array of parlay ticket information.|
|singleTicketsInfo|SingleTicketInfo Array|Specifies an array of single ticket information.|

#### **ParlayTicketInfo**
| Parameter | Format | Description |
| ------ | ------ | ------ |
|parlayId|long|Specifies the parlay ticket id.|
|ticketStatus|string|Specifies the ticket status won/lose/void/running/draw/reject/refund/waiting/null|
|betPrice|decimal|Specifies the odds price of betting.|
|currentPrice|decimal|Specifies the current price of betting.|

#### **SingleTicketInfo**
| Parameter | Format | Description |
| ------ | ------ | ------ |
|parlayId|long|Specifies the parlay ticket id.|
|ticketStatus|string|Specifies the ticket status won/lose/void/running/draw/reject/refund/waiting/null|
|betPrice|decimal|Specifies the odds price of betting.|
|currentPrice|decimal|Specifies the current price of betting.|