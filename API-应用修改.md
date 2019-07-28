**请求：**
- PATCH /apps/{id}
- application/x-www-form-urlencode

**参数：**

|字段|类型|必填|唯一|注释|
|:---|:---|:---|:---|---|
|name|string|是|是|应用名称，2-100字符|
|note|string|否|否|备注信息，0-1000字符|

**成功：**
```
{
    "requestId": "xxxxxxxxx",
    "success": true,
    "result": {
        "appId": "xxxxxxxxxxxxxxxx",
        "appSecret": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
        "appName": "app name,
        "appNote": "app note",
        "createdAt": 1234567890  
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

**字段：**

|字段|类型|说明|
|:---|:---|---|
|requestId|string|请求id|
|success|boolean|运行是否成功|
|appId|string|App ID|
|appSecret|string|App Secret|
|appName|string|App Name|
|appNote|string|App Note|
|createdAt|timestamp|创建时间戳，单位：秒|
|errorCode|int|错误编码|
|errorMsg|string|错误信息|


