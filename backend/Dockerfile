# jar 在 docker build 之前就先打包好，image 只負責執行，所以用 JRE 就夠
FROM eclipse-temurin:21.0.13.1_2-jre-noble
WORKDIR /app
COPY target/*.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]