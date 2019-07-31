# 文件修改

PATCH /files

**参数：**


|参数名|必选|类型|说明|
|:----|:---|:-----|-----|
|token |是  |string | Access Token    |
|requestTime | 否 | timestamp | 请求时间，当token设置了secret时为必填 |
|sign | 否 |string | 签名，当token设置了secret时为必填 |
|fileId |否  |string | 要修改的文件Id|
|filePath |否  |string | 要修改的文件path|
|path |否  |string | 新文件路径，最大1000字符|
|hidden |否  |boolean | 隐藏文件将不会被搜索到。当文件分片上传，未全部上传完成时，建议设置为隐藏状态。默认：否   |
|tags|否|string|多个tag使用英文逗号分隔，总共最大1000字符|

- fileId、filePath 必须设置一个

**返回示例**

``` 
 {
  "requestId": xxxxxxxxx,
  "success": true,
  "result": {
    "fileId" : "xxxxxxxxxxxxx",
    "path": "/test/test.doc",
    "size": 9999999,
    "hash": "xxxxxxxxx",
    "isDir": false,
    "hidden": false,
    "tags": "tag1,tag2,tag3"
  }
}
```


 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----|
|requestId|string|请求id|
|fileId |string   |文件id |
|path |string   |文件路径  |
|size |int   |文件大小  |
|hash |sha512   |文件hash  |
|isDir |bool   |是否为目录|
|hidden |boolean | 文件是否隐藏  |
|tags |string   |文件Tags|