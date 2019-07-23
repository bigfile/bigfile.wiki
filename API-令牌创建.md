# 令牌创建

POST /tokens
**参数：**

|字段|类型|必填|注释|
|:---|:---|:---|---|
|appId|string|是|应用ID|
|request_time|timestamp|是|请求时间戳，精确到秒。五分钟内有效。|
|sign|string|是|请求签名|	
|path|string|否|有效路径。默认为“／”|
|ip|string|否|ip白名单。默认为空，不做限制|	
|expired_at|timestamp|否|指定过期时间戳，默认5分钟有效期， -1 表示永久有效|
|secret|string|否|32 位的字符串 为token设置密钥|	
|remaining_times|integer|否|为token设置有效次数 默认为-1，-1表示永久有效|
|is_only_read|bool|否|是否仅用于下载文件，0 表示否，1 表示是|	
|extra|json|否|json 字符串，用于存储额外的信息，例如：{"watermark":{"text":"qi.lin 林奇"}}|

**extra参数说明**

|字段|类型|必填|注释|
|:---|:---|:---|---|
|extra.watermark.text|string|是|水印内容|
|extra.watermark.density|integer|否|PDF打水印时，用于设置图片的像素密度，min: 100，max: 300，默认：200|
|extra.watermark.fontSize|integer|否|字体大小，默认：Math.floor(（density / 100）* 32)|
|extra.watermark.rotate|integer|否|默认：-45，水印倾斜°。|
|extra.watermark.fontColor|string|否|默认：#ececec，字体颜色。|

**成功：**
```
 {
    "request_id": 1000000,
    "success": true,
    "result": {
        "appId":"app12345",
        "token": "5d09c87be6bb1485162089t1zf",
        "path": "/",
        "ip": null,
        "expired_at": null,
        "is_only_read": false,
        "remaining_times": "1"
    }
  }
```

**错误：**
```
{
    "request_id": 1000000,
    "success": false,
    "errorCode": ""
    "errorMsg": ""
}
```

**返回参数说明：**

|字段|类型|说明|
|:---|:---|---|
|appId|string|App ID|
|token|string|生成的Token值（十分钟内有效）|
|path|string|该token的有效路径|
|ip|string|该token IP白名单|
|expired_at|timestamp|该token过期时间|
|is_only_read|bool|是否仅用于下载文件|
|remaining_times|timestamp|该token剩余使用次数|


