# 后端 Dockerfile
# 构建上下文为仓库 backend 目录：docker build -f Dockerfile.backend -t inpatient-backend ./backend
# 多阶段构建：先用 Maven 打包，再运行

FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /build
COPY pom.xml .
RUN mvn -B dependency:go-offline
COPY src ./src
RUN mvn -B clean package -DskipTests

FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /build/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app.jar"]
