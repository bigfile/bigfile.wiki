# 文件上传

POST /files

**参数：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|token |是  |string | Access Token    |
|requestTime | 否 | timestamp | 请求时间，当token设置了secret时为必填 |
|sign | 否 |string | 签名，当token设置了secret时为必填 |
|path |是  |string | 对象路径，最大1000字符|
|file | 是|file | 上传文件，最大1MB。大文件请分片追加模式上传 |
|hash | 否 |string |上传内容hash值，sha512算法，128位字符。服务器用来校验上传是否完整|
|size | 否 |int | 上传内容大小，单位是Byte，最大1048576（1MB）。服务器用来校验上传是否完整|
|overwrite |否  |boolean | 若路径文件已存在，是否覆盖。默认：否   |
|rename |否  |boolean | 若路径文件已存在，是否自动重命名。默认：否   |
|append |否  |boolean | 若路径文件已存在，是否追加上传内容。默认：否   |
|hidden |否  |boolean | 隐藏文件将不会被搜索到。当文件分片上传，未全部上传完成时，建议设置为隐藏状态。默认：否   |
|tags|否|string|多个tag使用英文逗号分隔，总共最大1000字符|
 
**返回示例**

``` 
  {
    "request_id": 1000000,
	"success": true,
    "result": {
      "path": "/test/test.doc",
      "size": 9999999,
      "crc32": "a39b7221",
      "md5": "b36e0beb90db682003c5c41456daa0a5" ,
      "sha1": "ff4d91031eccb22d3b04d9e90a124d790abe198a",
	  "types": ["file", "office", "doc", ... ],
	  "slug" : "M39TU0Mg==",
	  "tags": ["color:red","owner:son"]
    }
  }
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----|
|request_id |string   |请求id  |
|path |string   |上传路径  |
|size |int   |上传文件大小  |
|crc32 |string   |上传文件的crc32  |
|md5 |string   |上传文件的md5|
|sha1 |string   |上传文件的sha1  |
|tags |string-array   |tag数组|
|types |string-array   |对象类型数组 |
|slug |string   |文件标识 |