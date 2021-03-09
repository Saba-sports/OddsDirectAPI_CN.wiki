
### Request
```http request
POST /refreshToken
```
#### **使用form body方式将参数带入请求**

```json
{
    "VendorID":"XXXXX",
    "MemberID":"XXXXX"
}
```
| Parameter | Format | Description |
| ------ | ------ | ------ |
| VendorID | string | 厂商编号 |
| MemberID | string | 会员编号 |

### Response
```json
{
    "access_token": "{JWT token}",
    "token_type": "Bearer"
}
```