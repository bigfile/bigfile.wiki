# 文件修改

PATCH /files

**参数：**


|参数名|必选|类型|说明|
|:----|:---|:-----|-----|
|token |是  |string | Access Token    |
|path |是  |string | 要修改的对象路径，最大1000字符|
|new_path |否  |string | 新对象路径，最大1000字符|
|request_time | 否 |int | 请求时间，当 secret创建时必选 |
|sign | 否 |string | 签名，当 secret 创建时必选 |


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
	  "download_link": "http://www.xxx.com/api/download/xxxxx",
	  "slug" : "M39TU0Mg=="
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
|types |string-array   |对象类型数组 |
|download_link |url   |下载链接，当上传了文件的时候有效 |
|slug |string   |文件标识 |