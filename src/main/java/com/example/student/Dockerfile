FROM maven:3.10.2-eclipse-temurin-17 AS maven_upstream
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package
CMD ["java", "-jar", "/target/student-app-1.0.jar"]


