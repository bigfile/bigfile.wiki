# 任务创建

POST /tasks


**有些任务无法即时处理，所以 bigfile采取异步处理，回调通知的方案。客户系统创建任务之后，有相应的worker会拉取任务、执行，并把结果通过回调通知客户系统。目前支持以下几种任务：** 

* 	index: 文档内容索引（pdf, txt, doc, docx, ppt, pptx, xls, xlsx, html），提取文档内的文字，在ES中建立索引，以通过关键词进行搜索
* 	doc2img: 对象转图片（pdf, excel, word, ppt, html, htm），将对象转换成图片，保存在指定的路径下
* 	doc2pdf: 对象转pdf（excel, word, ppt），将对象转换成图片，保存在指定的路径下

**需要注意的是，异步任务有失败的可能性，请各个客户端做好容错处理！！**

每个任务都有其需要的参数，但是也有一些参数用于是共同的，公共参数和特定类型参数都参与签名，如下：
***
**通用参数：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
| clientId |是  |string | 客户端id    |
| callbackUrl |是  |string | 回调URL |
| type | 否|string | 任务类型，可选： index, doc2img, doc2pdf |
| sign |否  |string | 参数签名   |
| requestTime | 否 |int | 请求时间，当 secret创建时必选 |
| notice | 否 |string | 额外说明 |
 
**返回通用示例**

``` 
{  
    "request_id": 67827,  
    "success": true,  
    "result": {  
        "taskId": 486,  
        "taskSecret": "B0iNDljBmjREcN0h",  
        "taskStep": null,  
        "taskStatus": 0,  
        "taskStatusMsg": "等待运行",  
        "taskType": "index",  
        "taskNotice": null,  
        "taskResult": [],  
        "callbackUrl": "http://callback.com",  
        "callbackCount": 0,  
        "callbackStatus": 0,  
        "callbackStatusMsg": "等待回调",  
        "callbackHistory": []
    }  
}  

```

 **返回通用示例说明** 

|参数名|类型|说明|
|:-----  |:-----|-----|
|taskId	        |int|任务id，每个任务都有唯一的id，用于查询任务，更新任务；|
|taskSecret	|int|	任务密钥，每个任务都有自己的密钥，用于查询任务，更新任务时计算签名；|
|taskStep	|string|	任务处理阶段，通常为null|
|taskStatus	|int|	任务状态，1：运行中，0：未运行，2：处理成功，3：处理失败|
|taskNotice	|string|	任务备注|
|taskResult	|object|	详见下文描述，任务处理结果|
|callbackUrl    |string|	对调URL|
|callbackCount	|int|	对调次数|
|callbackStatus	|int|	回调状态|
|callbackHistory|array|	记录每次回调的请求和响应情况|
