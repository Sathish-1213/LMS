FROM eclipse-temurin:17-jre
ARG JAR=target/gateway-service-1.0.0-SNAPSHOT.jar
WORKDIR /app
COPY ${JAR} app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app/app.jar","--spring.profiles.active=docker"]
