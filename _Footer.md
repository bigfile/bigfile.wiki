**参数：**
|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|token |是  |string | Access Token    |
|path |是  |string | 要修改的对象路径，最大1000字符|
|new_path |否  |string | 新对象路径，最大1000字符|
|request_time | 否 |int | 请求时间，当 secret创建时必选 |
|sign | 否 |string | 签名，当 secret 创建时必选 |
|tags|否|string|新文件属性(将覆盖上次的文件属性)，属性和值以英文:隔开，多个属性值使用英文逗号,分隔，属性名和属性值区分大小写,属性不能重复，属性不能为空,属性和值不能包含英文冒号和英文逗号，建议将英文逗号和冒号 转义成中文逗号和冒号,tags最大1000字符；例如：tags=color:red,owner:son|
| extends_tags | 否 | string |  同tags，该属性会对它和它所在目录及祖目录，递归插入tags 属性，如果与tags属性重复则覆盖|
|task|否|string|基于该文件，创建任务，json字符串，例如：`{"type": "index","action":"create","start_time":"2019-01-01", end_time:"2019-05-04"}`|