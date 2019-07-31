# 文件修改

PATCH /files

**参数：**


|参数名|必选|类型|说明|
|:----|:---|:-----|-----|
|token |是  |string | Access Token    |
|requestTime | 否 |int | 请求时间，当 secret创建时必选 |
|sign | 否 |string | 签名，当 secret 创建时必选 |
|path |是  |string | 要修改的对象路径，最大1000字符|
|newPath |否  |string | 新对象路径，最大1000字符|
|hidden |否  |boolean | 隐藏文件将不会被搜索到。当文件分片上传，未全部上传完成时，建议设置为隐藏状态。默认：否   |
|tags|否|string|多个tag使用英文逗号分隔，总共最大1000字符|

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
|size |int   |上传内容大小  |
|hash |sha512   |上传内容hash  |
|hidden |boolean | 文件是否隐藏  |
|tags |string   |文件Tags|