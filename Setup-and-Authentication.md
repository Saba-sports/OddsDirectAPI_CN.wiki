为了使用SportsBook Client API，您需要取得授权方法。

首先，您需要透过 **/ login API** 获得JWT token，然后每次客户端发送请求时，都需要在请求中携带该token。
如果token已过期，则可以透过 **/ refreshToken** 以获取新的JWT token。更准确的说，不能直接从终端用户直接访问/ login和/ refreshToken。需要通过您的后端服务进行询问。

#### 如何使用JWT token
JWT token 必须包含在对API的每个请求的HTTP header中：

```
Authorization: Bearer JWT_Token
```

（将 "JWT_Token" 替换为您从[Login API](/nextfortune-evo/SportsbookClientAPI_CN/wiki/Login-API)或 [RefreshToken API](/nextfortune-evo/SportsbookClientAPI_CN/wiki/RefreshToken-API)收到的token。）
