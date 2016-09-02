大家好，先安利一下自己，本人男，35岁，已婚。目前就职于小资生活(北京)，职位是开发总监。 姓名DaneBrown 好了。我保证本文绝不会太监！转载时请附上以上安利信息。THXALOT。

OK，开始。 因为我没有在rocketmq团队中工作过，只好以一个使用者的角度去思考rocketmq的源码。我使用的是3.2.6版本，其他版本可能略有不同。

# CLIENT
之前讲过tools里面有大量调用client的东西。为了从源码层面了解rocket，决定啃下client这块骨头。
## pom
先看pom，看看CLIENT依赖谁。看完后原来是依赖common的。common又依赖remoting的
翻开remoting看了看，都是一些接口定义。明白了，remoting应该是通信协议，公共接口。看来如果讲框架的时候，应该从remoting开始讲。
而common，看名字就知道是个公共包，里面提供了各种公用的东西。先不讲了，用到再看吧。

好的，开始分析源码。。。。。。
.
.
.
.
.

十分钟过后，撞墙了。这特么是个类库啊从哪里下手呢？
没办法已经答应你们要讲client了。硬着头皮讲吧，因为是盲人摸象，所以讲的乱大家不要拍我（画外音：好像你丫其他的就讲得好似的）

好吧，没办法，硬着头皮讲吧。
下面，我按照包的名称讲
先讲com.alibaba.rocketmq.client包下面的
### com.alibaba.rocketmq.client
1. ClientConfig
就是一个配置类，里面需要配置nameserveraddress，clientip，实例名称，可以用于做callback的线程。
有几个默认的值比较重要

      * pollNameServerInteval  默认是30000毫秒，看名称意思是从nameserver进行访问的间隔时间。被用在com.alibaba.rocketmq.client.impl.factory.MQClientInstance 这个类中，用于生产实例！

      * heartbeatBrokerInterval 默认也是30000毫秒，从名称上推敲，应该是保证到broker心跳的时间间隔。30秒一次。

      * persistConsumerOffsetInterval 看用法貌似是消费者重新计算offset的时间间隔，默认是5秒。翻看相关代码的时候，发现pull/push 的consumer都使用了这个。也就是说，这两种consumer对会对offset进行记录。
而记录的方式分为记录到本地文件，和远程地址两种。等讲到的时候再讲，要是忘了，你们提醒我哦。

这里顺便讲一下clientid的规律，就是client的ip+@+实例名称。
看看他们的源码
***

       ` StringBuilder sb = new StringBuilder();
        sb.append(this.getClientIP());
        sb.append("@");`
        sb.append(this.getInstanceName());
        return sb.toString();`

呵呵，原来阿里的员工也写sb，记得在海关总署的时候，当时带我的高架，在codereview的时候，说，在代码中别骂人，这是道义。哎，现在的人啊。

剩下的方法就是重置配置啊，克隆啊这些什么的。对，这个类还重写了toString 方法，想看config信息的，直接tostring就ok了。

2. MQAdmin
就是个接口，之前在讲tools的时候讲过了。主要是创建话题，查找offset，以及查找消息的一类东西。

3. MQHelper 
工具类
resetOffsetByTimestamp

4. 其余不重要的代码略过
比如QueryResult,Validators,VirtualEnvUtil


### com.alibaba.rocketmq.client.admin
里面只有一个接口，MQAdminExtInner 这个只有在client中用过的。应该是一个标记型接口。

### consumer
重点来了，最重要的两个两个包之一。

先看看有几个包，有listener，rebalance，store。还好不是很多。我就顺着往下看了
* consumer包内部
  1. AllocateMessageQueueStrategy是用来平衡consumer收到消息的算法接口，典型的strategy模式。具体算法后面会讲到
  
  2. DefaultMQPullConsumer 最重要的类，默认消费者。里面封装了DefaultMQPullConsumerImpl 这个对象。注意类默认的消息策略是AllocateMessageQueueAveragely。
  
  3. DefaultMQPushConsumer 是推送消息的消费者，注意，默认的消息策略也是AllocateMessageQueueAveragely

  4. MessageQueueListener 消息队列发生变化的时候的listener。

  5. MQConsumer 是消费者的接口，主要是延时消费和获取订阅消息的功能。

  6. MQPullConsumerScheduleService 是拉消息的后台线程service，从start方法开始看。其中
`this.defaultMQPullConsumer.setMessageQueueListener(this.messageQueueListener);`
很重要，




*  com.alibaba.rocketmq.client.consumer.listener
这个包里面主要是MessageListner相关的东西，分为并发消费和顺序消费两种。
MessageListener是基础接口，MessageListenerConcurrently和MessageListenerOrderly是他的两个继承接口
剩下的东西，都是这个接口中需要的一些辅助类，比如context，status等。

* com.alibaba.rocketmq.client.consumer.rebalance
这下面是四个类，都实现了AllocateMessageQueueStrategy 这个接口，看了看典型的strategy模式
这个包里面的几个类是具体的算法实现。



