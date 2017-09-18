## Benchmark

测试机器：  
Provider端和Consumer端配置相同，位于同一台实体机上，虚拟化出的虚拟机，CPU核心采用共享方式。配置如下  

> Intel(R) Xeon(R) CPU E5-4627 v4 @ 2.60GHz  
cores:16 core  
memory:16G  

测试demo代码[benchmark demo](https://github.com/zhuyiren/zrpc/tree/master/zrpc-demo/src/main/java/com/github/zhuyiren/benchmark)

**channelCount**:决定Provider端并发数，当该数值小于Server的IOThreadSize,则表示有x个线程执行。当该数值大于IOThreadCount,则表示有**IOThreadSize**个线程并发执行  
**serialSize**:决定数据包的大小，数值与数据包大小正相关  
**executeThreadCount**:该数值表示有多少个线程并发调用RPC，因为调用RPC的时候是阻塞模式，所以调用线程在结果前返回会阻塞，那么该线程不应该太小。  

1. #### 测试方案一：  
channelCount设置为1，serialSize为0，递增executeThreadCount,TPS和CPU占有率如下(包括user time和sys time)  


![](https://github.com/zhuyiren/zrpc/blob/master/docs/png/1.PNG)




![](https://github.com/zhuyiren/zrpc/blob/master/docs/png/2.PNG)



![](https://github.com/zhuyiren/zrpc/blob/master/docs/png/3.PNG)