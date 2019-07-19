应用创建

**请求：**
- `/apps`
- `POST`

**参数：**

|字段|类型|必填|唯一|注释|
|:---|:---|:---|:---|---|
|name|string|是|是|应用名称。2-100字符|
|note|string|否|否|备注信息。0-1000字符|

**返回：**
```
{
    "request_id": 1000000,
    "success": true,
    "result": {
        "appId": "5d09c87be6bb1485162089t1zf",
        "secret": "5d09c87be6bb1485162089t1zf",
        "appName": "app-name,
        "appNote": "app-note",
        "createdAt": 1234567890  
    }
}
```
