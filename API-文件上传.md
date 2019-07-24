# 文件上传

POST /files

**参数：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|token |是  |string | Access Token    |
|path |是  |string | 对象路径，最大1000字符|
|file | 否|file | 上传文件，最大10MB。 |
|operation |否  |int | 若路径对象已存在：0报错；1覆盖；2追加；3创建新名字 。默认：0报错   |
|md5 | 否 |string | 文件的md5值，长度32字符|
|crc32 | 否 |int | 文件的 crc32 多项式，十进制正整数|
|sha1 | 否 |string | 文件的sh1值，长度为40 字符十六进制数|
|size | 否 |int | 文件的大小，最大10MB|
|content | 否 |string | 格式化的字符串数据，将作为文件存储，最大10MB。|
| request_time | 否 |int | 请求时间，当 secret创建时必选 |
| sign | 否 |string | 签名，当 secret 创建时必选 |
| is_complete | 否 |int | 是否已全部上传（ 0 表示未上传完，1表示上传完成） 默认为 1 |
|tags|否|string|新文件属性(将覆盖上次的文件属性)，属性和值以英文:隔开，多个属性值使用英文逗号,分隔，属性名和属性值区分大小写,属性不能重复，属性不能为空,属性和值不能包含英文冒号和英文逗号，建议将英文逗号和冒号 转义成中文逗号和冒号,tags最大1000字符；例如：tags=color:red,owner:son|
| extends_tags | 否 | string |  同tags，该属性会对它和它所在目录及祖目录，递归插入tags 属性，如果与tags属性重复则覆盖|
|task|否|string|基于该文件，创建任务，json字符串，例如：`{"type": "index","action":"create","start_time":"2019-01-01", end_time:"2019-05-04"}`，必要参数：`type`, `callback_url`, 其他的遵循任务类型提交，详见创建任务|
 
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