# 任务创建

POST /tasks

**通用参数：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
| clientId |是  |string | 客户端id    |
| callbackUrl |是  |string | 回调URL |
| type | 否|string | 任务类型，可选：vin, index, doc2img, driver |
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
