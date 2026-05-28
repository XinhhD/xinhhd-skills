# **Quartz介绍**

Quartz是一个功能丰富的的开源时间调度框架，可用于创建简单或复杂的计划，以执行数十个、数百个甚至数万个作业，且可以集成在应用中，比较轻量，且目前spring的生态就是深度集成了quartz的；而且Quartz是免费使用的，依托于Apache 2.0 license。重要的是，Quartz有一个比较好的特性，调度任务是可以持久化的，比较适合企业生产使用。所以对于定时刻执行的任务，或者一些重复性的维护作业，Quartz都是一个比较好的选择。

目前，DMS数据管理服务的工单调度、任务流调度、敏感数据任务调度等等都使用到了quartz的能力。

在调度能力上，quartz将概念抽象为了scheduler、trigger和job。其中scheduler 是实际执行调度的控制器，由scheduler去触发trigger。而trigger则是和job关联的，一个trigger只能触发一个job，但是job有可能被多个trigger绑定。

在本文中，默认所有的job都是无状态的（即quartz只负责定时触发，不负责job状态维护）

trigger的类型在Quartz中其中比较常用的有两种：SimpleTrigger和CronTrigger。其中SimpleTrigger为那种需要在特定的日期/时间启动，且以一个可能的间隔时间重复执行 n 次的 Job 所设计，比如明天2点执行，或者每天2点执行；而CronTrigger则是基于类UnixCron的表达式，来实现比较复杂的时间配置。比如周二和星周五的上午 8:00-9:00 间每五分钟执行一次。

第一次接触Quartz的小伙伴可以参考下官方的[quickStart](https://github.com/quartz-scheduler/quartz/blob/master/docs/quick-start-guide.adoc)。

# **DMS任务流调度背景**

数据管理DMS[任务编排](https://help.aliyun.com/document_detail/286337.html)主要用于编排各类任务并进行调度执行。通过创建一个或多个任务节点组成的任务流，实现复杂的任务调度，提高数据开发效率。

而任务编排底下的任务流的调度，就是依托于Quartz的。

下图是任务编排的架构图。

![img](https://oss-ata.alibaba.com/article/2023/11/81b9532d-4ddf-41af-91b7-d3fc9a2db170.png)

图中可以看到，负责定时调度的定时调度层，便是通过Quartz的能力，来实现定时触发。



当Quartz的任务触发后，OneScheduler把具体的任务提交到ZhulongMaster，即我们的任务编排任务执行层中负责流控和分发的模块。在这里，我们的任务提交是异步的。所以，这里我们的Quartz面临的场景将是：**高并发非cpu消耗性短任务下发**。后面在集群版介绍的时候将会细说。

而这一次性能优化主要的目的则是：在【**高并发非cpu消耗性短任务下发**】的场景下，优化一个Group中的Quartz的性能。

因为我们任务编排在公有云上有着非常多的任务流，而这些任务流的调度，往往都是在一些固定时间点的，比如每天的0点。

所以当0点这一时刻，若有大量的任务流需要同时调度，任务流的延迟将会变得比较敏感。

在这里给到一个没有优化的时候的quartz性能截图，图中可以看到，当有2000个任务同时在12:00的时刻定时调度，quartz需要处理它们一分钟。

在这里，我们任务编排用的是quartz集群版（3台），jobStore为数据库（4c8g）。



![img](https://oss-ata.alibaba.com/article/2023/11/85d786e8-7555-4560-8e16-a680e06cec60.png)





# **所谓的集群版**

在官网中，对集群版的简单介绍是这样的

Clustering

- Fail-over.
- Load balancing.
- Quartz’s built-in clustering features rely upon database persistence via JDBCJobStore (described above).

所以也就主要提供三个功能：

1. 故障转移：当一台机器出问题时，这台机器上的任务可以被其他机器捞起。
2. 负载均衡：让任务相对均匀的负载到不同的集群机器上
3. 依赖于数据库的持久化

![img](https://oss-ata.alibaba.com/article/2023/11/e8be787e-a816-4d40-941c-0c93f2b17e40.png)

但与我们惯常理解的集群不一样，quartz的集群版的**主要目的**是为了解决一台机器无法承载过多任务线程（比如一台4核的机器最多也就能5000条线程左右），那么当有6000个任务有需要同时运行的需求的时候，集群版便能发生作用，通过抢锁的方式（innodb行锁, select * from quartz_locks where lock_name = 'TRIGGER_ACCESS' for update)，让任务相对比较均衡的分配给各个集群。

这里我们看quartz文档中提到的一句话

The clustering feature works best for scaling out long-running and/or cpu-intensive jobs (distributing the work-load over multiple nodes). If you need to scale out to support thousands of short-running (e.g 1 second) jobs, consider partitioning the set of jobs by using multiple distinct schedulers (including multiple clustered schedulers for HA). The scheduler makes use of a cluster-wide lock, a pattern that degrades performance as you add more nodes (when going beyond about three nodes - depending upon your database’s capabilities, etc.).

可以看到，这和我们提到的原理是一致的，因为集群版之间的机器需要去抢同一个锁，所以集群的节点越多，quartz触发trigger的速率反倒会变慢。

第一句话也提到了，集群版的特点适用于长时间且cpu消耗性的任务，这里意思包含两个方面：

1. 长时间的任务会占用quartz的线程池，而当线程池没有可用线程时，会阻塞trigger的触发
2. 因为一台机器的cpu资源是有限的，当一个任务非常吃cpu资源的时候，其他任务会因为cpu资源不足而变慢。

那么这个时候，集群版就能发挥作用，本质上就是用scling out 的方式，让cpu资源实现扩展。

但是，需要注意的是，集群版的扩容，没有办法支撑大并发的短任务，原理便是因为抢锁的问题，如果cpu资源足够，我们需要尽可能地控制集群的机器数量。

用计算机的术语去说就是，**集群版支持的是任务parallel而并非concurrent。**

也就是说，集群版其实对于dms任务编排的场景，是帮助不大的，这里我也进行了验证。

![img](https://oss-ata.alibaba.com/article/2023/11/0612167a-2f56-4ed6-9a5f-183cdf0cd282.png)



![img](https://oss-ata.alibaba.com/article/2023/11/1ab540da-0554-4d25-ad8e-7c98ddaebec7.png)

这里可以发现，无论集群版是一台、两台还是三台，quartz任务的触发速率都是类似的，具体的数字大概是说，一秒钟能拉起25个任务，一分钟2500个。

那么，要提高并发量，有什么办法呢，接下来我们重点解析quartz中能提高并发的一些优化。

# **并发优化**

那么要提高并发有什么途径呢，这里我们重点关注三个参数

\#线程池的线程数

org.quartz.threadPool.threadCount = 5

\#一次性获取trigeer的个数 org.quartz.scheduler.batchTriggerAcquisitionMaxCount = 1

\#提前获取trigger的时间 org.quartz.scheduler.batchTriggerAcquisitionFireAheadTimeWindow= 0

在这里我们可以通过提高**threadCount**和**batchTriggerAcquisitionMaxCount**的数量达到提高并发的效果

官方配置解释如下

![img](https://oss-ata.alibaba.com/article/2023/11/d32153e3-8d2e-4315-be54-c5e9bfba26f7.png)



可见，当不设置batchTriggerAcquisitionMaxCount时，quartz去触发trigger永远是一个一个触发的，当变成批之后，可以提高性能。

这里给到一个具体的运行数据，当我把batchTriggerAcquisitionMaxCount设置为25时（默认值为1），触发速率提高了。也是同一个场景，当同一时刻有大量任务里需要触发时，quartz每分钟处理调度任务的速率从每分钟1500提高到了2500。![img](https://oss-ata.alibaba.com/article/2023/11/89aeabe3-dda2-486a-959f-0f4ad6e6e6d1.png)

不过需要注意的是，这里的batchSize不是越大越好，也不是越大就会越有用，至于原因，接下来让我详细解释一下这三个参数。



这三个参数，用源码中的一段代码可以比较清晰地表达

![img](https://oss-ata.alibaba.com/article/2023/11/99d8bc89-c1e1-4d3f-949e-d572f9bda40a.png)



trigger触发的大致步骤分为

1. 阻塞等待有可用线程（blockForAvailableThreads）
2. 一次性捞取数量为n的trigger
3. 将Trigger分配各个个线程。

（想要深入了解的可以看看[ata](https://ata.alibaba-inc.com/articles/105682?spm=ata.23639746.0.0.44b5179eSij2pB)上另外一篇文章，有比较通俗易懂的解释）

那么这个数量n是怎么计算的呢？

就是这行代码了

```
qsRsrcs.getJobStore().acquireNextTriggers(now + idleWaitTime, Math.min(availThreadCount, qsRsrcs.getMaxBatchSize()), qsRsrcs.getBatchTimeWindow());
```

它是根据两个时间段idleWaitTime和batchTimeWindow和一个值即availThreadCount和getMaxBatchSize的最小值

它会运行一条类似如下的sql

```
SELECT * FROM TRIGGERS WHERE NEXT_FIRE_TIME <= now + idleWaitTime + qsRsrcs.getBatchTimeWindow() LIMIT Math.min(availThreadCount, qsRsrcs.getMaxBatchSize())
```



这里我们把batchSize理解为任务，把threadCount理解为员工，一个员工只能处理1个任务，那么500个员工一次也就只能处理500个任务，再拿多了也没有意义。所以，batchTriggerAcquisitionMaxCount设置得比threadCount大时没有任何意义的。

这里给一个实际运行的截图，这里batchTriggerAcquisitionMaxCount和threadCount都设置为了5，可以看到，任务是一批一批触发的。每一批平均分给每个worker。而且这个批次越大，平均分给worker 所需要的耗时也会越大，批与批之间的耗时也会越长。（在高并发测试条件下，1000个线程平均分配trigger 的耗时达到了15秒）

![img](https://oss-ata.alibaba.com/article/2023/11/454247dc-a031-4c29-adee-2b36c9c49d84.png)

然后，*NEXT_FIRE_TIME <= now + idleWaitTime + qsRsrcs.getBatchTimeWindow()* 代表了，Quartz总是提前*NEXT_FIRE_TIME <= now + idleWaitTime + qsRsrcs.getBatchTimeWindow()* 毫秒获取触发器，并在对应时间将它触发。

Quartz的默认配置中idleWaitTime为30000毫秒，而batchTriggerAcquisitionFireAheadTimeWindow默认为0.

因为任务编排的场景都是在同一个时刻的，而不是均匀分布的，所以我们改变这两个参数不会有多大作用。

这里需要注意，quartz的设计中，thread和trigger是一一对应的，一条线程就处理一个任务。所以在实际场景中，我们将threadCount和batchTriggerAcquisitionMaxCount设置成相同就好了。

同时，如果你的threadPool的实现方式为org.quartz.simpl.SimpleThreadPool，则需要非常谨慎设置threadCount的数量，因为SimpleThreadPool是定长的，在你的程序启动的时候，就会把所有的线程都进行初始化。经过生产实践，一台4c的机器能承载的线程数在5000左右。

但是这个一定是长任务特别多才需要调整到这么大，比如我们dms集团版的任务调度，峰值有2w个任务在同时运行，按照一条线程一个任务的对应关系，我们至少需要5台机器，每台的最大线程数量在4500。

这里给一个我们公有云的配置

```
org.quartz.threadPool.class = com.alibaba.datafactory.worker.task.QuartzTaskExecutorThreadPool
org.quartz.threadPool.corePoolSize = 20
org.quartz.threadPool.maxPoolSize = 4500
org.quartz.threadPool.threadNamePrefix = QuartzScheduler-
org.quartz.threadPool.queueCapacity = 0
org.quartz.threadPool.keepAliveSeconds = 600

org.quartz.jobStore.misfireThreshold = 300000
org.quartz.scheduler.batchTriggerAcquisitionMaxCount = 20
org.quartz.scheduler.skipUpdateCheck = true
org.quartz.scheduler.batchTriggerAcquisitionFireAheadTimeWindow= 0
```

在这里，我们自己实现了一个非定长自动伸缩的线程池，根据maxPoolSize去限制最大的数量，corePoolSize来保证核心线程的数量。

同时，生产实践下，线程池越大，批与批之间的耗时就越长，一个批平均分配的耗时也越长。

所以，线程池的数量，需要根据自己业务的特点，进行量身定制。



# **集群版与数据库行锁**

在dms的生产实践下，还发现了一个集群版有可能会碰到的问题。

Failure obtaining db row lock: Lock wait timeout exceeded; try restarting transaction

这个是集群版机器比较多时，容易碰到的问题。

首先先简单阐述一下集群版之间是如何通过数据库锁协同的

![img](https://oss-ata.alibaba.com/article/2023/11/e8be787e-a816-4d40-941c-0c93f2b17e40.png)

就如上图所示，数据库是各节点上调度器的枢纽，各个节点并不感知其他节点的存在,只是通过数据库来进行间接的沟通。

而它们沟通的方式，就是数据库的锁。集群间用到的锁一共有两种，分别是：TRIGGER_ACCESS，STATE_ACCESS。

```
select * from quartz_locks where lock_name = 'TRIGGER_ACCESS' for update;
select * from quartz_locks where lock_name = 'STATE_ACCESS' for update
```

而dms碰到的问题就是集群中某一台机器等待在TRIGGER_ACCESS的过程中超时了。

在quartz中，Scheduler调度线程主要有两个：QuartzSchedulerThread（执行常规调度）和QuartzMisfireSchedulerThread（执行misfire的任务）。其中QuartzSchedulerThread轮询Trigger，如果有将要触发的Trigger，则从任务线程池中获取一个空闲线程，然后执行与改Trigger关联的job；QuartzMisfireSchedulerThread则是扫描所有的trigger，查看是否有misfire的，如果有的话，根据一定的策略进行处理。

![img](https://oss-ata.alibaba.com/article/2023/11/cdf6b282-5ea7-4ed5-937c-eca95e366640.png)



下面这些原因可能造成 misfire:

1. 系统因为某些原因被重启。在系统关闭到重新启动之间的一段时间里，可能有些任务会被 misfire；
2. Trigger 被暂停（suspend）的一段时间里，有些任务可能会被 misfire；
3. 线程池中所有线程都被占用，导致任务无法被触发执行，造成 misfire；
4. 有状态任务在下次触发时间到达时，上次执行还没有结束；为了处理 misfired job，Quartz 中为 trigger 定义了处理策略，主要有下面两种：
   - MISFIRE_INSTRUCTION_FIRE_ONCE_NOW：针对 misfired job 马上执行一次；
   - MISFIRE_INSTRUCTION_DO_NOTHING：忽略 misfired job，等待下次触发；默认是MISFIRE_INSTRUCTION_SMART_POLICY，该策略在CronTrigger中=MISFIRE_INSTRUCTION_FIRE_ONCE_NOW线程默认1分钟执行一次；



在这里，我们引用[quartz集群调度机制调研及源码分析](https://blog.csdn.net/gklifg/article/details/27090179)中的一张图片来阐述QuartzSchedulerThread是如何触发trigger的



![img](https://oss-ata.alibaba.com/article/2023/11/8150f126-c823-4d52-8060-a53e74820121.png)



上图有部分错误，在acquireNextTriggers、triggersFired、releaseAcquiredTrigger时，都是会获取TRIGGER_ACCESS锁。

总的来说，在获取triger时，会占有TRIGGER_ACCESS行锁，以保证集群中的其他机器不会出现获取到同一个trigger 的情况。

而触发trigger时，则会占用TRIGGER_ACCESS行锁，以保证trigger的状态更新不会出现脏写。

而STATE_ACCESS锁的作用主要是集群版用来failure over。

![img](https://oss-ata.alibaba.com/article/2023/11/aec82136-a81e-44c1-bb4a-5d7733a383ac.png)

*quartz_locks表详情示意*





而对于QuartzMisfireSchedulerThread，它的执行逻辑也是类似：![img](https://oss-ata.alibaba.com/article/2023/11/18da8ccf-5e11-4674-aa37-2c58423e709a.png)

同样也是在需要获取trigger之前，先获取TRIGGER_ACCESS行锁，然后在更新trigger 的状态。

然后一次默认最多捞取20个misfire的trigger，并将它们的next_fireTime更新在数据库中（根据不同的misfireStrategy），这样它们就会被QuartzSchedulerThread重新触发。

需要注意的是，QuartzMisfireSchedulerThread不负责触发trigger，所以它其实只会获取TRIGGER_ACCESS锁。并不会获取STATE_ACCESS;

同时，在quartz的配置介绍里，它提到，不建议将maxMisfiresTohandleAtATime配置超过20，因为这会导致数据库被锁的太久而影响到其他待触发的trigger（默认为20）。

![img](https://oss-ata.alibaba.com/article/2023/11/6e21a2b5-ef8e-4bca-8386-56b339323fa3.png)

其原因我们也能发现，因为在获取misfire的trigger之前，TRIGGER_ACCESS锁将会被占用，直到把每个trigger的nextFireTime都根据misfire的策略到trigger表中，才会commit Connction释放锁。所以根据实践，如果一次性更新的批次数量超过20，则会让数据库锁的时间太久影响，影响到其他trigger的触发，甚至导致其他集群在等待锁的时候超时，报出“Failure obtaining db row lock: Lock wait timeout exceeded; try restarting transaction”的错误。

所以，对于dms碰到的这个错误（等待TRIGGER_ACCESS锁超时），我们只需要分析什么时候TRIGGER_ACCESS会被占用：

1. QuartzSchedulerThread在获取trigger准备触发时与触发trigger时。（acquireNextTriggers、triggersFired）（release比较少）
2. QuartzMisfireSchedulerThread在获取misfire trigger更新nextfireTime时。

原因1是由于dms集团版的quartz集群版一共部署了5台机器，因为触发任务比较多，所以是有一定概率最后几台机器等待超时的。从原因1杜绝只能尽可能的将机器数量减少，但是根据上面的分析我们也知道，当峰值任务达到2万时，那么至少需要5台机器。

原因2则是因为有太多misfire的任务导致，这里我们可以适当调整misfre的threshold以减少misfire的任务数量

org.quartz.jobStore.misfireThreshold = 60000 默认值为1分钟

同时，在quartz源码的github仓库里也有与这个问题相关的一个[issue](https://github.com/quartz-scheduler/quartz/issues/268)

这里提供了两个参数来调整超时的时间

org.quartz.jobStore.lockHandler.class=org.quartz.impl.jdbcjobstore.StdRowLockSemaphore org.quartz.jobStore.lockHandler.maxRetry=7    #默认值为3 org.quartz.jobStore.lockHandler.retryPeriod=3000    #默认值为1000

通过调整这些参数，可以将原本的超时时间（3秒）调整到更高一点，以防止类似问题的出现。



# **最佳实践**

说了这么多，给大家总结一下如何优化自己的quartz集群。

1. 确认自己使用quartz的业务类型，是长任务cpu消耗性为主，还是短任务高并发为主。
2. 确认业务的任务峰值为多少，根据任务峰值去计算一个**最小**的quartz集群机器数量。
3. 对于长任务cpu消耗型，适当提高misfireThreshold与等锁的超时时间，最好能自定义自动伸缩的线程池。
4. 对于高并发短任务类型，提高batchTriggerAcquisitionMaxCount的数量到20-50（太高也没用），并且根据业务需要定义batchTriggerAcquisitionFireAheadTimeWindow（提前加载trigger）的值，并适当调大misfireThreshold的值，因为misfire会导致整体触发变慢1倍（占用了TRIGGER_ACCESS锁）。
5. 调整org.quartz.scheduler.skipUpdateCheck = true（Quartz包含一个“更新检查”功能，可连接到服务器以检查是否有可供下载的Quartz新版本。此检查以异步方式运行，不会影响Quartz的启动/初始化时间，不过建议禁用生产部署的更新检查。）



最后，给上我们任务编排（高并发非cpu消耗性）Quartz的一个完整配置，通过这些配置，原本未经优化的quarz在高并发场景下的1500个每分钟的任务流处理速度提高到了3500个，提升了约2.3倍的性能。

供大家参考

```
#默认或是自己改名字都行
org.quartz.scheduler.instanceName = datafactory-scheduler

#如果使用集群，instanceId必须唯一，设置成AUTO
org.quartz.scheduler.instanceId = AUTO
org.quartz.scheduler.rmi.export = false
org.quartz.scheduler.rmi.proxy = false
org.quartz.scheduler.wrapJobExecutionInUserTransaction = false

org.quartz.threadPool.class = com.alibaba.datafactory.worker.task.QuartzTaskExecutorThreadPool
org.quartz.threadPool.corePoolSize = 20
org.quartz.threadPool.maxPoolSize = 4500
org.quartz.threadPool.threadNamePrefix = QuartzScheduler-
org.quartz.threadPool.queueCapacity = 0
org.quartz.threadPool.keepAliveSeconds = 600

org.quartz.jobStore.misfireThreshold = 300000
org.quartz.scheduler.batchTriggerAcquisitionMaxCount = 20
org.quartz.scheduler.skipUpdateCheck = true
# SELECT * FROM TRIGGERS WHERE NEXT_FIRE_TIME <= now + idleWaitTime + qsRsrcs.getBatchTimeWindow() LIMIT Math.min(availThreadCount, qsRsrcs.getMaxBatchSize())
org.quartz.scheduler.batchTriggerAcquisitionFireAheadTimeWindow= 0

#============================================================================
# Configure JobStore
#============================================================================

#org.quartz.jobStore.class: org.quartz.simpl.RAMJobStore
#存储方式使用JobStoreTX，也就是数据库
org.quartz.jobStore.class = org.quartz.impl.jdbcjobstore.JobStoreTX
org.quartz.jobStore.driverDelegateClass = org.quartz.impl.jdbcjobstore.StdJDBCDelegate
org.quartz.jobStore.lockHandler.class=org.quartz.impl.jdbcjobstore.StdRowLockSemaphore
org.quartz.jobStore.lockHandler.maxRetry=7
org.quartz.jobStore.lockHandler.retryPeriod=3000

#使用自己的配置文件1
# org.quartz.jobStore.useProperties = true
#数据库中quartz表的表名前缀
org.quartz.jobStore.tablePrefix = QRTZ_
org.quartz.jobStore.dataSource = qzDS
# 防止任务重复，lock
org.quartz.jobStore.acquireTriggersWithinLock = true
#是否使用集群（如果项目只部署到 一台服务器，就不用了）
org.quartz.jobStore.isClustered = true

#============================================================================
# Configure Datasources
#============================================================================
#配置数据源
org.quartz.dataSource.qzDS.driver = com.mysql.jdbc.Driver
org.quartz.dataSource.qzDS.URL = SYSTEM@jdbc_url
org.quartz.dataSource.qzDS.user = SYSTEM@DATAFACTORY_DB_USER
org.quartz.dataSource.qzDS.password = SYSTEM@DATAFACTORY_DB_PASSWORD
org.quartz.dataSource.qzDS.validationQuery = select 0 from dual
org.quartz.dataSource.qzDS.maxConnections = 5000
```

# **引用**

quartz简介https://github.com/quartz-scheduler/quartz/blob/master/docs/introduction.adoc

quartz配置文档https://github.com/quartz-scheduler/quartz/blob/master/docs/configuration.adoc

quartz最佳实践https://github.com/quartz-scheduler/quartz/blob/master/docs/best-practices.adoc

quartz核心解释https://ata.alibaba-inc.com/articles/105682?spm=ata.23639746.0.0.44b5179eSij2pB

quartz集群调度机制调研及源码分析https://blog.csdn.net/gklifg/article/details/27090179

quartz原理解密https://www.cnblogs.com/Dorae/p/9357180.html