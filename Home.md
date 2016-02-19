## 1. weixin4j是什么
weixin4j是一个用java编写针对微信开发的工具包集合,包含微信公众平台和企业号的API接口封装,另weixin4j-server是针对微信被动消息处理的服务器.

## 2. weixin4j的特性
### 2.1 依赖包少
API接口包只依赖[fastjson](https://github.com/alibaba/fastjson)来解析或生成JSON数据,server包只依赖[netty](https://github.com/netty/netty)来构建消息服务器.
### 2.2 功能完备
weixin4j实现了微信官方已知开放的90%API接口.
### 2.3 功能稳定
weixin4j几乎每个接口都有相应的单元测试案例,并已投入生产环境.
### 2.4 使用简单
只需实例化其中一个核心类即可调用API.

## 3. 获取weixin4j
### 3.1. maven依赖
微信公众平台API
```xml
	<dependency>
	    <groupId>com.foxinmy</groupId>
	    <artifactId>weixin4j-mp</artifactId>
	    <version>VERSION_NUM</version>
	</dependency>
```
微信企业号API
```xml
	<dependency>
	    <groupId>com.foxinmy</groupId>
	    <artifactId>weixin4j-qy</artifactId>
	    <version>VERSION_NUM</version>
	</dependency>
```
微信回调消息服务器
```xml
	<dependency>
	    <groupId>com.foxinmy</groupId>
	    <artifactId>weixin4j-server</artifactId>
	    <version>VERSION_NUM</version>
	</dependency>
```
或者通过 Gradle:
```groovy
compile 'com.foxinmy:weixin4j-xx:VERSION_NUM'
```
其中`VERSION_NUM`为最新已发布的版本号,例如`1.6.7`,请点击[这里](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.foxinmy%22)查看。

### 3.2. 直接下载jar包
  * [weixin4j-mp-xx-full.jar](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.foxinmy%22%20AND%20a%3A%22weixin4j-mp%22)&nbsp;[weixin4j-qy-xx-full.jar](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.foxinmy%22%20AND%20a%3A%22weixin4j-qy%22)&nbsp;[weixin4j-server-xx.jar](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.foxinmy%22%20AND%20a%3A%22weixin4j-server%22)

  * weixin4j-mp & weixin4j-qy 所需的依赖包: [fastjson1.2+](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.alibaba%22%20AND%20a%3A%22fastjson%22)&nbsp;[jedis2.6+(可选)](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22redis.clients%22%20AND%20a%3A%22jedis%22)
  
  * weixin4j-server 所需的依赖包: [netty4.x](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22io.netty%22%20AND%20a%3A%22netty-all%22)

### 3.3. 从源码打包
`git clone`&`mvn package`

## 4. 使用weixin4j
### [使用接口API](https://github.com/foxinmy/weixin4j/wiki/如何使用SDK)
### [使用消息Server](https://github.com/foxinmy/weixin4j/wiki/如何使用Server)