FROM maven:3.9-eclipse-temurin-25 AS build
WORKDIR /build
COPY pom.xml .
RUN mvn -B dependency:go-offline
COPY src ./src
RUN mvn -B package -DskipTests

FROM eclipse-temurin:25-jre
WORKDIR /app
COPY --from=build /build/target/worker-jar-with-dependencies.jar worker.jar
RUN useradd --system --no-create-home appuser
USER appuser
EXPOSE 80
CMD ["java", "-jar", "worker.jar"]
