Spring Boot 简化了基于 Spring 的应用开发，内嵌服务器，只需要很少的Spring配置便可以创建一个独立的、产品级别的 Spring 应用。

### Spring Boot 的主要目标

- 为所有 Spring 应用开发提供一个更快并且随处可得的入门体验
- 提供了很多开箱即用的特性
- 提供了一些大型项目常用的非功能性特征，例如内嵌服务器、安全、健康监测、外部化配置等
- 绝对没有代码生成，也不需要 xml 配置



### Spring Boot 的核心功能

- 可以以 jar 的形式构建独立运行的 Spring 项目，`java -jar xx.jar`
- 内嵌 servlet 容器，包括 Tomcat、Jetty 以及 Undertow
- 提供 starter 简化 Maven 配置
- 自动配置。Spring Boot 会根据类路径中 jar 包，为 jar 包中的类自动配置Bean。
- 准生产的应用监控。提供基于 http、ssh 及 Telnet 的方式对运行的项目进行监控。

### Spring Boot 的优点

- 快速构建项目
- 对主流开发框架的无配置集成
- 项目可独立运行，无需依赖外部容器
- 提供运行时的应用监控
- 极大的提高了开发、部署效率
- 与云计算天然集成