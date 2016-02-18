weixin4j的token实现,有如下三种方式:

# MemoryTokenStorager
内存方式,不推荐使用

# FileTokenStorager
文件方式,默认的token存储方式

# RedisTokenStorager
redis方式,推荐使用(需要自己添加jedis包)