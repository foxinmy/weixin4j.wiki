有四个接口实现核心类
------------------
WeixinProxy
-----------
微信公众号接口实现类,包含底部菜单创建、发送消息等接口。

使用示例：
```java
	// 默认使用classpath目录下的weixin4j.properties配置的账号信息,也可以用spring注入
	WeixinProxy weixinProxy = new WeixinProxy();
	// 手动传入账号信息
	weixinProxy = new WeixinProxy(new WeixinAccount("appid", "appsecret"),
				new FileCacheStorager<Token>());
	// 调用具体的API接口
	User user = weixinProxy.getUser(openId);
```

WeixinPayProxy
--------------
微信支付接口实现类,包含JSAPI、刷卡等接口。

使用示例：
```java
// 默认使用classpath目录下的weixin4j.properties配置的账号信息,也可以用spring注入
	WeixinPayProxy weixinPayProxy = new WeixinPayProxy();
	// 手动传入账号信息
	weixinPayProxy = new WeixinPayProxy(new WeixinPayAccount("appid", "paySignKey", "mchId"));
	// 调用具体的API接口
	Order order = weixinPayProxy.queryOrder(idQuery);
```

[weixin4j配置文件](https://github.com/foxinmy/weixin4j/wiki/weixin4j.properties)

[weixin4j缓存方案](https://github.com/foxinmy/weixin4j/wiki/Cache%E7%BC%93%E5%AD%98%E5%AE%9E%E7%8E%B0)