# 令牌创建

POST /tokens
**参数：**

|字段|类型|必填|注释|
|:---|:---|:---|---|
|appId|string|是|应用ID|
|requestTime|timestamp|是|请求时间戳，精确到秒。五分钟内有效。|
|sign|string|是|请求签名|	
|path|string|否|有效路径。默认为“／”|
|ip|string|否|ip白名单。默认为空，不做限制|	
|expiredAt|timestamp|否|指定过期时间戳，不设置为永久有效|
|secret|string|否|32 位的字符串 为token设置密钥|
|availableTimes|integer|否|为token设置可用次数，不设置为不限次数|
|readOnly|bool|否|是否仅用于下载文件，0 表示否，1 表示是|

**成功：**
```
 {
    "requestId": "xxxxxxxxx",
    "success": true,
    "result": {
        "token": "xxxxxxxxxxxxxxxxxx",
        "path": "/",
        "ip": null,
        "expiredAt": null,
        "readOnly": false
    }
  }
```

**错误：**
```
{
    "requestId": "xxxxxxxxx",
    "success": false,
    "errorCode": ""
    "errorMsg": ""
}
```

**返回参数说明：**

|字段|类型|说明|
|:---|:---|---|
|token|string|生成的Token值（十分钟内有效）|
|path|string|该token的有效路径|
|ip|string|该token IP白名单|
|expiredAt|timestamp|该token过期时间|
|readOnly|bool|是否仅用于下载文件|
|availableTimes|integer|token可用次数|


