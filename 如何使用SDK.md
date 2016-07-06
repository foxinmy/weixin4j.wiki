# 在weixin4j中有4个核心微信接口实现类

## WeixinPayProxy
微信支付接口实现类

```java
WeixinPayProxy weixinPayProxy = new WeixinPayProxy(); // 创建实例
WeixinPayProxy weixinPayProxy = new WeixinPayProxy(Weixin4jSettings); // 或者自定义传入Weixin4jSettings对象
weixinPayProxy.createPayRequest(MchPayPackage); // 调用具体API,如创建支付请求对象
```

## WeixinProxy
微信公众平台&企业号接口实现类

```java
WeixinProxy weixinProxy = new WeixinProxy(); // 创建实例
WeixinProxy weixinProxy = new WeixinProxy(Weixin4jSettings); // 或者自定义传入Weixin4jSettings对象
weixinProxy.getUser(openid); // 调用具体API,如获取用户信息
```

## WeixinComponentProxy
微信公众号第三方组件接口实现类

```java
WeixinComponentProxy weixinComponentProxy = new WeixinComponentProxy(); // 创建实例
WeixinComponentProxy weixinComponentProxy = new WeixinComponentProxy(Weixin4jSettings); // 或者自定义传入Weixin4jSettings对象
weixinSuiteProxy.component().getComponentAuthInfo(); // 调用具体API(单个组件),如获取公众号的授权信息
weixinSuiteProxy.component(componentId).getOAuthInfo(authAppId); // 调用具体API(多个组件),如获取公众号的授权信息
```

## WeixinSuiteProxy
微信企业号第三方套件接口实现类

```java
WeixinSuiteProxy weixinSuiteProxy = new WeixinSuiteProxy(); // 创建实例
WeixinSuiteProxy weixinSuiteProxy = new WeixinSuiteProxy(Weixin4jSettings); // 或者自定义传入Weixin4jSettings对象
weixinSuiteProxy.suite().getOAuthInfo(authCorpId); // 调用具体API(单个套件),如获取企业号的授权信息
weixinSuiteProxy.suite(suiteId).getOAuthInfo(authCorpId); // 调用具体API(多个套件),如获取企业号的授权信息
```

### [Weixin4jSettings说明](https://github.com/foxinmy/weixin4j/wiki/Weixin4jSettings)

