# Maven Starter

一个使用 Java 8、Maven 和 Spring Boot 2.7.18 的命令行示例项目。

## 构建和运行

需要 JDK 8 或更高版本，以及 Maven 3.5 或更高版本。

```sh
mvn clean verify
java -jar target/maven-starter-1.0.0-SNAPSHOT.jar
```

应用启动后会输出 `Hello, Maven!`，随后退出。开发时也可以运行 `mvn spring-boot:run`。
