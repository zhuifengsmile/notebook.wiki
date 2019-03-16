# heap，noheap
# JVM新生代、老年代、永久代
![jvm内存模型](https://github.com/zhuifengsmile/notebook/blob/master/Java-Memory-Model.png)
在 Java 中，堆被划分成两个不同的区域：新生代 ( Young )、老年代 ( Old)。新生代 ( Young ) 又被划分为三个区域：Eden、S0、S1。 这样划分的目的是为了使 JVM 能够更好的管理堆内存中的对象，包括内存的分配以及回收。  
[永久代参考](https://www.cnblogs.com/paddix/p/5309550.html)  
[直接内存参考](http://lovestblog.cn/blog/2015/05/12/direct-buffer/)
[Java Memory Management for Java Virtual Machine (JVM)](https://betsol.com/2017/06/java-memory-management-for-java-virtual-machine-jvm/#Java_Memory_Models)
