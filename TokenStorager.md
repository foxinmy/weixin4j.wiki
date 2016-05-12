weixin4j的token存储有如下三种方式:

# MemoryTokenStorager
内存方式,不推荐使用

# FileTokenStorager
文件方式,默认的token存储方式

# RedisTokenStorager
redis方式,推荐使用(需自行添加[jedis](https://github.com/xetorthio/jedis))

# MemcacheTokenStorager
memcache方式,推荐使用(需自行添加[Memcached-Java-Client](https://github.com/gwhalin/Memcached-Java-Client))