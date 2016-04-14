[assembly](http://maven.apache.org/plugins/maven-assembly-plugin/assembly.html)是maven的一个打包插件,它可以构建一个包含脚本、配置文件以及所有运行时所依赖的元素的完整发布包.

1.复制[assembly.xml](https://github.com/foxinmy/weixin4j/assembly.xml)和[startup.sh](https://github.com/foxinmy/weixin4j/startup.sh)到自己工程的src/main目录下.

2.在项目pom.xml中的/bulid/plugins节点新增如下配置

	<plugin>
		<groupId>org.apache.maven.plugins</groupId>
		<artifactId>maven-assembly-plugin</artifactId>
		<version>2.5.1</version>
		<configuration>
			<descriptors>
				<descriptor>src/main/assembly.xml</descriptor>
			</descriptors>
			<finalName>weixin4j-server</finalName>
		</configuration>
		<executions>
			<execution>
				<id>make-assembly</id>
				<phase>package</phase>
				<goals>
					<goal>single</goal>
				</goals>
			</execution>
		</executions>
	</plugin>
`descriptor`表示[assembly](./src/main/assembly.xml)文件的位置.

`finalName`表示打包(zip)后的文件名,需配合[startup.sh](./src/main/startup.sh)中`APP_HOME`的值使用.

3.[startup.sh](./src/main/startup.sh)中`JAVA_HOME`为java运行环境(jre|jdk)的安装根目录,如果与脚本中的值不一致,可使用软连接命令:`ln -s /usr/local/java 实际的目录`.

4.[startup.sh](./src/main/startup.sh)中`APP_HOME`为服务的启动目录,相当于运行服务时的classpath目录.

5.修改[startup.sh](./src/main/startup.sh)中`APP_MAINCLASS`为上述编写的带main方法的服务启动类的全限定名.

6.执行`mvn package`命令后在target目录下得到一个zip的压缩包,在7或者8中选择一种方式启动服务.

7.[上传zip包到服务器],解压包到启动目录(`APP_HOME`)的`上一级目录`后运行startup.sh脚本.
    
    sh startup.sh start
    
8.ant远程部署

 > 复制[`deploy.xml`](./deploy.xml)到自己工程的根目录下.
 
 > Ant远程部署[`deploy.xml`](./deploy.xml)的正确执行需要[`jsch`](http://www.jcraft.com/jsch/)包的支持,下载jar包将其引入执行Ant命令时的`classpath`中.
 
 > 正确填写`zip.name`、`host`、`pwd`、`main.dir`、`sub.dir`五个属性值.
 
 > 右键 Run as -> Ant Build