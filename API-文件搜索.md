# 文件搜索

GET /files

**参数：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|token |是  |string | Access Token    |
|path |是  |string | 要搜索的路径，最大1000字符|
|types |否 |string-array   |对象类型数组 |
|page |否 |int   |第几页。默认1 |
|size |否 |int   |每页获取数量，默认20，最大100|
|sort |否 |string-list   |排序方式。size 按大小顺序；-size 按大小倒叙；ctime  创建时间顺序；-ctime 创建时间倒叙；utime 更新时间顺序；-utime 更新时间倒叙|
| request_time | 否 |int | 请求时间，当 secret创建时必选 |
| sign | 否 |string | 签名，当 secret 创建时必选 |
| is_complete | 否 |int | 是否已全部上传（ 0 表示未上传完，1表示上传完成） 默认为 1 |
|tags|否|string|文件属性|

**返回示例**

``` 
  {
    "request_id": 1000000,
	"success": true,
	"result": {
		"total": 999,
		"page": 1,
		"size": 20,
		"data": [
			{
			  "path": "/test/test/",
			  "size": 9999999,
			  "count": 0,
			  "types": ["directory"],
			  "created_at": 1234567890,
			  "updated_at": 1234567890		  
			},
			{
			  "path": "/test/test.doc",
			  "size": 9999999,
			  "crc32": "a39b7221",
			  "md5": "b36e0beb90db682003c5c41456daa0a5" ,
			  "sha1": "ff4d91031eccb22d3b04d9e90a124d790abe198a"
			  "types": ["file", "office", "doc", ... ], 
			   "slug" => "M39TU0Mg==",
			  "created_at": 1234567890,
			  "updated_at": 1234567890,
			},
		]	
	}
  }
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----|
|request_id |string   |请求id  |
|total |int   |搜索结果总数  |
|page |int   |搜索结果第几页 |
|size |int   |搜索结果每页数量 |
|data.path |string   |上传路径  |
|data.size |int   |文件或目录占用大小  |
|data.dir_count |int   |子目录数量  |
|data.file_count |int   |子文件数量  |
|data.crc32 |string   |上传文件的crc32  |
|data.md5 |string   |上传文件的md5|
|data.sha1 |string   |上传文件的sha1  |
|data.types |string-array   |对象类型数组 |
|data.slug |string   |文件标识 |
|data.created_at |timestamp  |创建时间 |
|data.updated_at |timestamp   |修改时间|

