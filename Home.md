# rocketmq源码解析笔记
大家好，先安利一下自己，本人男，35岁，已婚。目前就职于小资生活(北京)，职位是开发总监。 姓名DaneBrown
好了。我保证本文绝不会太监！转载时请附上以上安利信息。THXALOT。

OK，开始。
因为我没有在rocketmq团队中工作过，只好以一个使用者的角度去思考rocketmq的源码。我使用的是3.2.6版本，其他版本可能略有不同。


我先讲rocketmq-tools
## rocketmq-tools
rocketmq-tools是个独立的jar包，所以应该是可以独立执行的。
com.alibaba.rocketmq.tools.admin这个包里面的MQAdminExt是个接口？但是他却是继承自client项目中的MQAdmin？
不管了，往下看。MQAdminExt是整个系统的管理接口。
### DefaultMQAdminExt
看文档，这是所有运维方法的汇总，应该是用了faced模式。
看里面最重要的DefaultMQAdminExtImpl类，这个类是实际干活的苦逼。