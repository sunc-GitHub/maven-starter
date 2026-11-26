# maven-starter 开发规范

本文件适用于整个项目。项目是一个使用 Java 8、Maven 和 Spring Boot 2.7.18 的命令行示例。

## 项目结构

- `src/main/java/io/github/suncgithub/App.java` 是应用入口。正常运行时，应用输出 `Hello, Maven!` 后退出。
- `pom.xml` 定义依赖和构建配置。新增测试放在 `src/test/java`，并沿用对应的 Java 包结构。
- `README.md` 记录构建和运行方式。修改运行命令、环境要求或示例输出时，同步更新 README。

## 修改约定

- 保持 Java 8 源码和 API 兼容。Java 代码沿用现有的四空格缩进和包命名。
- 依赖优先沿用 Spring Boot 父 POM 管理的版本。仅在任务需要时新增依赖或升级构建配置。
- 保持修改聚焦于当前任务。构建产物 `target/` 和本地 IDE 配置按 `.gitignore` 排除。

## 构建与验证

在项目根目录执行。项目要求 JDK 8 或更高版本、Maven 3.5 或更高版本。

- 修改 Java 代码或 POM 后，运行 `mvn clean verify`。
- 涉及启动流程或打包时，构建后运行 `java -jar target/maven-starter-1.0.0-SNAPSHOT.jar`，检查预期输出及进程是否正常退出。开发时可用 `mvn spring-boot:run`。
