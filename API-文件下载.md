# 文件下载

GET /download

**URL参数：** 

|参数名| 必选| 类型| 说明|
|:----    |:---|:----- |-----   |
|slug |是  |string | 文件标识 (固定从url 中获取)  |
|token |是  |string | 创建令牌生成的Token值    |
|request_time |否  |timestamp  | 请求时间戳，五分钟内有效。当 secret创建时必选  |
|sign |否  |string  | 签名，当 secret 创建时必选  |
|attachment |否  |string |（不填默认在线打开）填了就是下载请求 header头增加 Content-Disposition=attachment  |


 **返回示例**

``` 
  文件内容
```


 **备注** 

- 支持HTTP协议标准range定义，通过指定range的取值可以实现断点下载功能。 例如：如果在request消息中指定“Range: bytes=0-99”，那么响应消息中会返回该文件的前100个字节的内容；继续指定“Range: bytes=100-199”，那么响应消息中会返回该文件的第二个100字节内容。
- 参数优先从url 中拿，没有则从header 里面拿
- request_time 在 header 传入的时候参数名为 request-time
- sign 参与计算是： (request_time ,token ,  get param / post param)

**带密钥 token 签名示例**

```php
<?php

$token = '98c6c14acce440c6ab3058d2970d5a0f';
$tokenSecret = '9621e34c0d16b218fa5314663b2e88de';
$requestTime = 1552886452;
$slug = 'NzAxMTIyMzMzNA==';

$waitSignStr = 'request_time=1552886452&slug=NzAxMTIyMzMzNA==&token=98c6c14acce440c6ab3058d2970d5a0f9621e34c0d16b218fa5314663b2e88de';
$sign = md5($waitSignStr);  // 227231b1d61507f9df2507f12a2a1166

$url = 'https://box-filestorage-uat.niohome.com/api/objects/download?request_time=1552886452&slug=NzAxMTIyMzMzNA==&token=98c6c14acce440c6ab3058d2970d5a0f&sign=227231b1d61507f9df2507f12a2a1166';


http_get($url);
```