ThreadPoolTaskExecutor is a java bean that allows for configuring a ThreadPoolExecutor in a bean style by setting up the values for the instance variables like corePoolSize, maxPoolSize, keepAliveSeconds, queueCapacity and exposing it as a Spring TaskExecutor.

The default configuration of core pool size is 1, max pool size and queue capacity as 2147483647.


ThreadPoolTaskExecutor contains following concepts;

Core Pool Size 75: Is the minimum number of threads that remain active at any given point of time, This will create specified no of threads at the time of initialization.  In our sample, CORE_POOL_SIZE = 75 and this mean, our application can increase paralel running threads up to 75. If our application need more thread over than 75, new threads will be added into queue.

Queue Capacity 75: Queue is using when all core pool are filled. Threads will be scalable to maximum pool size when queue is full. In our application, let’s imagine 75 threads running at same time and also 75 threads more in queue. Totally we have 150 threads. Pool size will be increased until maximum pool size for each thread over 150.

Maximum Pool Size 100: If queue is full it will create 76th thread and will go till 100. Maximum pool size defines maximum parallel threads can run at same time. In our sample MAX_POOL_SIZE = 100 and this mean, our application can be increase to 100 parallel running threads when queue is full.

