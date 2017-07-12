由于Spring Boot的自动配置特性以及一些约定俗称的默认规则，在使用Spring Boot的时候如果能够遵循的话将会达到事半功倍的效果。

### 依赖管理

Spring Boot所依赖的jar包版本已经在parent中的dependency-management中替你管理好了，当更新Spring Boot时，那些依赖也会一起更新，因此除非确实有必要，一般不需要在构建配置里指定这些依赖的版本。


### 如何在不使用parent POM的情况下使用Spring Boot

如果因为一些原因你不想继承spring-boot-starter-parent，那么通过以下方式依然可以使用Spring Boot。
```xml
<dependencyManagement>
	<dependencies>
		<dependency>
		<!-- Import dependency management from Spring Boot -->
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-dependencies</artifactId>
		<version>1.4.1.BUILD-SNAPSHOT</version>
		<type>pom</type>
		<scope>import</scope>
		</dependency>
	</dependencies>
</dependencyManagement>
```

这里的`spring-boot-dependencies`其实就是`spring-boot-starter-parent`的parent，其中维护了一个非常全的dependencyManagement。

在`spring-boot-starter-parent`的POM中可以看到以下设置，它选择了相当保守的Java兼容策略，依然使用的java1.6，如果想换为最新的1.8版本，只需要在工程的POM添加一个属性即可。

![](http://7xry05.com1.z0.glb.clouddn.com/201707122206_37.png)

```xml
<properties>
	<java.version>1.8</java.version>
</properties>
```


### 代码的组织结构

Spring Boot并没用强制的代码结构要求，但是如果按照一些默认规则可以节省很多代码。

一般root package使用一个反转的域名（com.jverson.demo e.g.），然后将main类（主配置文件及程序入口）放在这个root package中，并将`@EnableAutoConfiguration`注解到你的main类上，这样就隐式的定义了一个包搜索路径以搜索特定的注解实体（从main根目录出发搜索所有的子目录），这时`@ComponentScan`注解便不需要指定basePackage属性了，当使用`@SpringBootApplication`注解时一切保持默认即可。典型的结构如下所示：

![](http://7xry05.com1.z0.glb.clouddn.com/201707122221_463.png)