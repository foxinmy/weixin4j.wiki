weixin4j对缓存对象处理有如下四种方式:

# MemoryTokenStorager
内存方式,不推荐使用

# MemoryCacheStorager
文件方式,默认的token存储方式

# RedisCacheStorager(RedisClusterCacheStorager)
redis方式,推荐使用(需自行添加[jedis](https://github.com/xetorthio/jedis))
```xml
<dependency>
  <groupId>redis.clients</groupId>
  <artifactId>jedis</artifactId>
  <version>${version}</version>
</dependency>
```

# MemcacheCacheStorager
memcache方式,推荐使用(需自行添加[Memcached-Java-Client](https://github.com/gwhalin/Memcached-Java-Client))
```xml
<dependency>
  <groupId>com.whalin</groupId>
  <artifactId>Memcached-Java-Client</artifactId>
  <version>3.0.2</version>
</dependency>
```