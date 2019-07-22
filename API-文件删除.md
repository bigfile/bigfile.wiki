# 文件删除

DELETE /files

**参数：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|token |是  |string | Access Token    |
|path |是  |string | 对象路径，最大1000字符|
|force | 否 |bool | 如果对象是非空目录。1为强制删除。默认：0|
| request_time | 否 |int | 请求时间，当 secret创建时必选 |
| sign | 否 |string | 签名，当 secret 创建时必选 |
 
**返回示例**

``` 
  {
    "request_id": 1000000,
    "success": true,
    "result": {
      "path": "/test/test.doc"
    }
  }
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----|
|request_id |string   |请求id  |
|path |string   |上传路径  |
