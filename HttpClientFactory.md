weixin4j本身不依赖http工具包,会根据当前的环境检测确定使用哪个HttpClient,具体顺序是:

NettyHttpClient -> ApacheHttpClient -> SimpleHttpClient(HttpURLConnection)


### NettyHttpClient
基于`netty`实现的http客户端

### ApacheHttpClient
适配`apache`的http客户端工具包,支持`commons-httpclient3.x`和`httpclient4.x`

### SimpleHttpClient
基于jdk提供的`HttpURLConnection`实现的http客户端

### 设置默认的HttpClient
```java
HttpClientFactory.setDefaultFactory(HttpClientFactory);
```