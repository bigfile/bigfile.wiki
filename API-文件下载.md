# 文件下载

GET /download

**URL参数：** 

|参数名| 必选| 类型| 说明|
|:----    |:---|:----- |-----   |
|fileId |否  |string | 文件Id|
|filePath |否  |string | 文件路径，最大1000字符|
|token |是  |string | 创建令牌生成的Token值    |
|requestTime | 否 | timestamp | 请求时间，当token设置了secret时为必填 |
|sign | 否 |string | 签名，当token设置了secret时为必填 |
|attachment |否  |string |（不填，浏览器默认会在线打开）填了就是下载请求 header头增加 Content-Disposition=attachment  |


 **返回示例**

``` 
  文件内容
```


 **备注** 

- 支持HTTP协议标准range定义，通过指定range的取值可以实现断点下载功能。 例如：如果在request消息中指定“Range: bytes=0-99”，那么响应消息中会返回该文件的前100个字节的内容；继续指定“Range: bytes=100-199”，那么响应消息中会返回该文件的第二个100字节内容。
- 参数优先从url 中拿，没有则从header 里面拿
- requestTime 在 header 传入的时候参数名为 request-time
- fileId 在 header 传入的时候参数名为 file-id
- filePath 在 header 传入的时候参数名为 file-path
- sign 参与计算是： (requestTime ,token ,  get param / post param)


