# 文件上传

POST /files

**参数：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|token |是  |string | Access Token    |
|requestTime | 否 | timestamp | 请求时间，当token设置了secret时为必填 |
|sign | 否 |string | 签名，当token设置了secret时为必填 |
|path |是  |string | 对象路径，最大1000字符|
|file | 否 |file | 上传文件，最大1MB。大文件请分片追加模式上传。若不传则为创建目录 |
|hash | 否 |string |上传内容hash值，sha512算法，128位字符。服务器用来校验上传是否完整|
|size | 否 |int | 上传内容大小，单位是Byte，最大1048576（1MB）。服务器用来校验上传是否完整|
|overwrite |否  |boolean | 若路径文件已存在，是否覆盖。默认：否   |
|rename |否  |boolean | 若路径文件已存在，是否自动重命名。默认：否   |
|append |否  |boolean | 若路径文件已存在，是否追加上传内容。默认：否   |
|hidden |否  |boolean | 隐藏文件将不会被搜索到。当文件分片上传，未全部上传完成时，建议设置为隐藏状态。默认：否   |
|tags|否|string|多个tag使用英文逗号分隔，总共最大1000字符|

- overwrite、rename、append 只能同时使用一个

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
|size |int   |上传内容大小  |
|hash |sha512   |上传内容hash  |
|isDir |bool   |是否为目录|
|hidden |boolean | 文件是否隐藏  |
|tags |string   |文件Tags|