weixin4j的token存储有如下四种方式:

# MemoryTokenStorager
内存方式,不推荐使用

# FileTokenStorager
文件方式,默认的token存储方式

# RedisTokenStorager
redis方式,推荐使用(需自行添加[jedis](https://github.com/xetorthio/jedis))
```xml
<dependency>
  <groupId>redis.clients</groupId>
  <artifactId>jedis</artifactId>
  <version>${version}</version>
</dependency>
```

# MemcacheTokenStorager
memcache方式,推荐使用(需自行添加[Memcached-Java-Client](https://github.com/gwhalin/Memcached-Java-Client))
```xml
<dependency>
  <groupId>com.whalin</groupId>
  <artifactId>Memcached-Java-Client</artifactId>
  <version>3.0.2</version>
</dependency>
```