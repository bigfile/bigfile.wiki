# 令牌修改

PATCH /tokens

|字段|类型|必填|注释|
|:---|:---|:---|---|
|appId|string|是|应用ID|
|request_time|timestamp|是|请求时间戳，精确到秒。五分钟内有效。|
|sign|string|是|请求签名|	
|token|string|是|Access Token|
|expired_at|timestamp|否|指定过期时间戳，默认5分钟有效期， -1 表示永久有效|
|remaining_times|integer|否|为token设置有效次数 默认为-1，-1表示永久有效|

**成功：**
```
 {
    "request_id": 1000000,
    "success": true,
    "result": {
      "token": "5a5812df5bce3189368396",
      "path": "/",
      "expired_at": '1234567890 '  
    }
  }
```

**返回参数说明：**

|字段|类型|说明|
|:---|:---|---|
|appId|string|App ID|
|token|string|生成的Token值（十分钟内有效）|
|path|string|该token的有效路径|
|expired_at|timestamp|该token过期时间|
