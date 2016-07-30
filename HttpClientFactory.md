weixin4j本身不依赖http工具包,会根据当前的环境检测确定使用哪个HttpClient,具体顺序是:

NettyHttpClient -> ApacheHttpClient -> OkHttpClient -> SimpleHttpClient(HttpURLConnection)


### NettyHttpClient
基于`netty`实现的http客户端

### ApacheHttpClient
基于`apache`的http工具包,支持`commons-httpclient3.x`和`httpclient4.x`

### OkHttpClient
基于`square`的OKHttp工具包,支持`OkHttp2`和`OkHttp3`

### SimpleHttpClient
基于jdk提供的`HttpURLConnection`实现的http客户端

### 设置默认的HttpClient
```java
HttpClientFactory.setDefaultFactory(HttpClientFactory);
```

### 设置默认的HttpParams
```java
HttpClientFactory.resolveHttpParams(HttpParams);
```