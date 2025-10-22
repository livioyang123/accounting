# Stage 1: build
FROM maven:3.9.2-eclipse-temurin-17 AS build

WORKDIR /app

# Copio pom.xml e scarico dipendenze per caching
COPY pom.xml .
RUN mvn dependency:go-offline

# Copio tutto il codice
COPY src ./src

# Compilo e package
RUN mvn clean package -DskipTests

# Stage 2: runtime
FROM eclipse-temurin:17-jdk

WORKDIR /app

# Copio jar dal build stage
COPY --from=build /app/target/moneytracker-backend-*.jar app.jar

# Espongo porta
EXPOSE 8080

# Variabili d'ambiente
ENV SPRING_PROFILES_ACTIVE=prod

# Avvio applicazione
ENTRYPOINT ["java","-jar","app.jar"]