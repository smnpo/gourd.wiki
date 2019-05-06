![](https://note.youdao.com/yws/public/resource/538d2242bcce3308d54eaa7e04785d04/xmlnote/BE051892490C4C89A20136DA19545705/5743)

## Sm-gourd-facade 门面微服务
* 门面微服务,本质上是对外提供功能一致，但可以扩展为不同技术方案的服务接口（如RestAPI、webservice、Feign 等）
* 对内将请求转换为事件投递给第一段MQ（gourd 采用RocketMQ）
* 另外代理请求方进行发送记录的创建，用于跟踪后续消息处理链路的状态和结果
* 还可以扩展一些规则，用于触发checker的观察者模式服务，对消息处理过程和结果进行“观察”，以及基于结论和规则，触发后续处理。

## Sm-gourd-console 控制台微服务
* 主事件 子事件配置
* 过滤脚本管理和应用配置
* 补偿组件管理和应用配置
* 转换脚本管理和应用配置
* 重试脚本管理和应用配置

## Sm-gourd-broker 委托派遣

