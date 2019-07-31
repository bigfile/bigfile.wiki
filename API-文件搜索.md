# 文件搜索

GET /files

**参数：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|token |是  |string | Access Token    |
|requestTime | 否 | timestamp | 请求时间，当token设置了secret时为必填 |
|sign | 否 |string | 签名，当token设置了secret时为必填 |
|path |是  |string | 要搜索的路径，最大1000字符|
|page |否 |int   |第几页。默认1 |
|size |否 |int   |每页获取数量，默认20，最大100|
|sort |否 |string|排序方式。name 文件名顺序；-name 文件名倒叙；size 按大小顺序；-size 按大小倒叙；ctime  创建时间顺序；-ctime 创建时间倒叙；utime 更新时间顺序；-utime 更新时间倒叙|
|hidden | 否 |bool | 是否搜索隐藏文件，默认：否 |

**返回示例**

``` 
{
	"requestId": "xxxxxxxxx",
	"success": true,
	"result": {
		"total": 999,
		"page": 1,
		"size": 20,
		"data": [
			{
				"fileId" => "xxxxxxxxxxxx",
				"path": "/test/test/",
				"size": 9999999,
				"count": 0,
				"createdAt": 1234567890,
				"updatedAt": 1234567890
			},
			{
				"fileId" => "xxxxxxxxxxxx",
				"path": "/test/test.doc",
				"hash": "xxxxxxxxxxxxxxxxxxxxxxxxxxxx"				
				"createdAt": 1234567890,
				"updatedAt": 1234567890,
			}
		]
	}
}
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----|
|requestId |string   |请求id  |
|total |int   |搜索结果总数  |
|page |int   |搜索结果第几页 |
|size |int   |搜索结果每页数量 |
|data.path |string   |上传路径  |
|data.size |int   |文件或目录占用大小  |
|data.dirCount |int   |子目录数量  |
|data.fileCount |int   |子文件数量  |
|data.crc32 |string   |上传文件的crc32  |
|data.md5 |string   |上传文件的md5|
|data.sha1 |string   |上传文件的sha1  |
|data.types |string-array   |对象类型数组 |
|data.slug |string   |文件标识 |
|data.createdAt |timestamp  |创建时间 |
|data.updatedAt |timestamp   |修改时间|

