**请求：**
- `POST /apps`
- `Content-Type: multipart/form-data`

**参数：**

|字段|类型|必填|唯一|注释|
|:---|:---|:---|:---|---|
|name|string|是|是|应用名称。2-100字符|
|note|string|否|否|备注信息。0-1000字符|

**成功返回：**
```
{
    "request_id": 1000000,
    "success": true,
    "result": {
        "appId": "10000",
        "appSecret": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
        "appName": "app-name,
        "appNote": "app-note",
        "createdAt": 1234567890  
    }
}
```

**错误返回：**
```
{
    "request_id": 1000000,
    "success": false,
    "error": ""
}
```

**返回参数：**

|字段|类型|说明|
|:---|:---|---|
|request_id|string|请求id|
|success|boolean|运行是否成功|
|appId|string|App ID|
|appSecret|string|App Secret|
|appName|string|App Name|
|appNote|string|App Note|
|createdAt|timestamp|创建时间戳,单位：秒|
|error|string|错误信息|


