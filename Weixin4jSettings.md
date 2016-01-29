简介
----
Weixin4jSettings类包含对微信接口调用所需的信息，在实例化WeixinProxy对象时可以自定义传入。

### WeixinAccount属性
包含appid/corpid和secret字段，如不传入则获取classpath根路径下的weixin4j.properties文件中的weixin4j.account属性值。