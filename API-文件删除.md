# 文件删除

DELETE /files

**参数：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|token |是  |string | Access Token    |
|requestTime | 否 | timestamp | 请求时间，当token设置了secret时为必填 |
|sign | 否 |string | 签名，当token设置了secret时为必填 |
|fileId |否  |string | 文件Id|
|filePath |否  |string | 文件路径，最大1000字符|
|force | 否 |bool | 如果对象是非空目录，是否强制删除。默认：否|

- fileId、filePath 必须设置一个

**返回示例**

``` 
 {
  "requestId": xxxxxxxxx,
  "success": true,
  "result": {
    "fileId" : "xxxxxxxxxxxxx",
    "path": "/test/test.doc"
  }
}
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----|
|requestId|string|请求id|
|fileId |string   |文件id |
|path |string   |文件路径  |

