## Benchmark

测试机器：  
Provider端和Consumer端配置相同，位于同一台实体机上，虚拟化出的虚拟机，CPU核心采用共享方式。配置如下  

> Intel(R) Xeon(R) CPU E5-4627 v4 @ 2.60GHz  
cores:16 core  
memory:16G  

测试demo代码[benchmark demo](https://github.com/zhuyiren/zrpc/tree/master/zrpc-demo/src/main/java/com/github/zhuyiren/benchmark)

测试用例不带具体业务代码，只测试ZRPC框架的性能  

Provider端配置，IO线程池大小和业务线程池大小都为默认，为cpu核心数两倍，既为32.

        Server server = DefaultServer.newBuilder()
                .port(3324)
                .addEngine(new JsonEngine())
                .addEngine(new ProtostuffEngine())
                .zip(false)
                .host(host).build();


Consumer端参数配置说明：  
**channelCount**:决定Provider端并发数，当该数值小于Server的IOThreadSize,则表示有x个线程执行。当该数值大于IOThreadCount,则表示有**IOThreadSize**个线程并发执行  
**serialSize**:决定数据包的大小，数值与数据包大小正相关，注意，此数值并不表示实际数据包大小  
**executeThreadCount**:该数值表示有多少个线程并发调用RPC，因为调用RPC的时候是阻塞模式，所以调用线程在结果前返回会阻塞，那么该线程不应该太小。  

1. #### 测试方案一：  
channelCount设置为1，serialSize为0，递增executeThreadCount,TPS和CPU占有率如下(包括user time和sys time)  


![](https://github.com/zhuyiren/zrpc/blob/master/docs/png/1.PNG)


说明：channelCount设置为1表示有1个IO线程和1个业务线程  

通过该图可以看出随着ExecuteThreadCount的递增，TPS也在增加，直到10W不再增加。大致看出Provider单个线程的TPS瓶颈在10W左右。


2. #### 测试方案二：

executeThreadCount设置为1000，serialSize设置为0，观察channelCount和TPS的关系  


![](https://github.com/zhuyiren/zrpc/blob/master/docs/png/2.PNG)

说明：TPS和CPU占有率随着channelCount的增加而显著提高，当channelCount在16，32的时候，TPS达到最高，大致为45W左右，此时Provider端所有IO线程池和业务线程池都被使用。之后，随着channelCount的增加，TPS不再增加，稍微有所下降，而CPU却在逐渐提高。因为随着channelCount的增加，系统在IO操作中会耗费些时间。同时，Provider的CPU占有率并没有满，是因为Consumer压力不够，因为Consumer采用阻塞模式，在一个RPC调用返回前将一直阻塞。


3. #### 测试方案三： 

executeThreadCount设置为1000，channelCount设置为32，观察serialSize和TPS的关系：


![](https://github.com/zhuyiren/zrpc/blob/master/docs/png/3.PNG)


可以看到随着serialSize的增加，TPS大幅度下降，而IO端口在达到280MB/S之后就不再变化，说明性能瓶颈存在于网络IO端口。  


以上测试方案，Provider端CPU都没有达到高负载，因为Consumer端施加的压力并不够，若采用多台Consumer端进行压力测试，Provider端的TPS应该会更高。