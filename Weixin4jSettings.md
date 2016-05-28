Weixin4jSettings类包含对微信接口调用所需的信息,在实例化API实现对象时可以自定义传入.

## weixinAccount/weixinPayAccount属性
包含appid/corpid和secret字段,如不设置则获取classpath根路径下的weixin4j.properties文件中的weixin4j.account属性值.

## httpParams属性
设置Http Client访问URL时的参数值(如超时时间等),如不设置则获取[默认值](https://github.com/foxinmy/weixin4j/wiki/%E9%BB%98%E8%AE%A4HttpParams).

## cacheStorager属性
微信接口调用凭证[缓存方式](https://github.com/foxinmy/weixin4j/wiki/Cache%E7%BC%93%E5%AD%98%E5%AE%9E%E7%8E%B0),如不设置则使用文件方式(FileCacheStorager)保存凭证.

## tmpdir属性
weixin4j使用的临时目录,比如使用文件方式保存token的目录,如不设置则获取`java.io.tmpdir`目录.

## certificateFile属性
使用微信支付某些接口(退款接口等)时需要的证书文件,如不设置则获取classpath根目录下的`ca.p12`文件.