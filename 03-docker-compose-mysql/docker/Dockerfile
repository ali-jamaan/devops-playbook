# Building stage 

FROM maven:3.9-eclipse-temurin-25 AS builder

WORKDIR /build

COPY pom.xml . 
RUN mvn dependency:go-offline

COPY src ./src

RUN mvn package -DskipTests

# Production stage 
FROM eclipse-temurin:25-jre-noble AS production
WORKDIR /app
COPY --from=builder /build/target/*.jar app.jar
USER 1001
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
