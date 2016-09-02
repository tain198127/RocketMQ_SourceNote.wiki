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

1. 这个苦逼的第一个方法是start()。
启动时如果是CREATE_JUST
那么会检查系统变量 rocketmq.client.name 如果这个系统变量名称是DEFAULT，代码就会生成一个PID给instancename。
然后把自己作为一个client注册到MQClientManager中去。可能是为了方便管理吧。也对tools也是一种特殊的客户端。
然后是调用client的start()？看到这里我了然了。原来tools是client的一种实例。

2. 那不用说了shutdown()也是调用的client的shudown。
后面的自己看吧，简直就是client的花式吊打经典案例。

## com.alibaba.rocketmq.tools.admin.api
没啥可说的，就是一个bean和一个枚举。拜了个拜
## 说说com.alibaba.rocketmq.tools.command
这个项目的启动类是MQAdminStartup 
### MQAdminStartup
注意！rocketmq启动的时候，会检测fastjson的版本！
注意！rocketmq启动的时候，会检测fastjson的版本！
注意！rocketmq启动的时候，会检测fastjson的版本！
重要的事情重复三遍

然后是初始化各种命令，参考initCommand 方法。
典型的command模式！done！
### SubCommand
就是个接口。定义了命令的名称、描述、构造Options（这个是build模式），execute方法（典型的cmd模式）
这些subcommand中使用的，都是之前咱们提到的DefaultMQAdminExt中的方法。

总结：这个项目比较简单。
最重要的几个类：
1. DefaultMQAdminExtImpl
2. MQAdminStartup
3. SubCommand 接口
4. 各个具体SubCommand的实现（太多了，自己看吧，简直就是对mq的花式吊打） 
