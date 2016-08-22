# 在weixin4j中有4个核心微信接口实现类

## WeixinPayProxy
微信支付接口实现类

```java
WeixinPayProxy weixinPayProxy = new WeixinPayProxy(); // 创建实例
// WeixinPayProxy weixinPayProxy = new WeixinPayProxy(WeixinPayAccount);
weixinPayProxy.createPayRequest(MchPayPackage); // 调用具体API,如创建支付请求对象
```

## WeixinProxy
微信公众平台&企业号接口实现类

```java
WeixinProxy weixinProxy = new WeixinProxy(); // 创建实例
// WeixinProxy weixinProxy = new WeixinProxy(CacheStorager);
// WeixinProxy weixinProxy = new WeixinProxy(WeixinAccount,CacheStorager);
weixinProxy.getUser(openid); // 调用具体API,如获取用户信息
```

## WeixinComponentProxy
微信公众号第三方组件接口实现类

```java
WeixinComponentProxy weixinComponentProxy = new WeixinComponentProxy(); // 创建实例
// WeixinComponentProxy weixinComponentProxy = new WeixinComponentProxy(CacheStorager);
// WeixinComponentProxy weixinComponentProxy = new WeixinComponentProxy(WeixinMpAccount,CacheStorager);
weixinSuiteProxy.component().getAuthInfo(); // 调用具体API(单个组件),如获取公众号的授权信息
weixinSuiteProxy.component(componentId).getAuthInfo(authAppId); // 调用具体API(多个组件),如获取公众号的授权信息
```

## WeixinSuiteProxy
微信企业号第三方套件接口实现类

```java
WeixinSuiteProxy weixinSuiteProxy = new WeixinSuiteProxy(); // 创建实例
// WeixinSuiteProxy weixinSuiteProxy = new WeixinSuiteProxy(CacheStorager);
// WeixinSuiteProxy weixinSuiteProxy = new WeixinSuiteProxy(WeixinQyAccount,CacheStorager);
weixinSuiteProxy.suite().getAuthInfo(authCorpId); // 调用具体API(单个套件),如获取企业号的授权信息
weixinSuiteProxy.suite(suiteId).getAuthInfo(authCorpId); // 调用具体API(多个套件),如获取企业号的授权信息
```

### weixin4j.properties
`weixin4j.properties`是weixin4j中非必须的配置文件，默认获取{classpath根目录}/weixin4j.properties，包括微信账号等信息。

[公众号配置](https://github.com/foxinmy/weixin4j/blob/master/weixin4j-mp/src/main/resources/weixin4j.properties)

[企业号配置](https://github.com/foxinmy/weixin4j/blob/master/weixin4j-qy/src/main/resources/weixin4j.properties)

