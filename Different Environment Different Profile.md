
### 如何实现不同环境读取不同profile？

开发过程中需要针对不同的环境配置不同的参数，之前都是通过maven提供的Profile功能在打包的时候不同环境打不同的包，现在springboot提供了运行时加载不同Profile的功能，具体的用法如下。

假设需要区分开发环境和线上环境，则创建以下三个配置文件，其中`application-dev.properties`和`application-prod.properties`中分别配置了不同环境下的一些参数，而`application.properties`则是springboot的默认配置文件，其中可以配置使用哪个环境的Profile。

![](http://7xry05.com1.z0.glb.clouddn.com/201707182114_190.png)

其中，

application-dev.properties内容：

> car.brand = ford    
car.color = ${car.brand} red    
car.price = 30.8    

application-prod.properties内容：

> car.brand = bmw    
car.color = ${car.brand} yellow    
car.price = 55.3      

而application.properties中指定Profile：

> spring.profiles.active = prod

这时候运行便会发现car类被prod配置中的属性实例化。


### 结论

- 各个环境公共的配置写在application.properties中（也可以写一些默认的配置，如果在指定的Profile读不到可以当做默认值使用）
- 各个模块独有的配置配置在自己的application-{xxx}.properties文件中
- 程序读取的时候优先读取application.properties中选中的profile的配置，若读不到才会从application.properties去读