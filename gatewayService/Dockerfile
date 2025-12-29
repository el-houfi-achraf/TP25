# ===============================
# STAGE 1 : Build (Compilation)
# ===============================
FROM maven:3.8.4-openjdk-17 AS builder

WORKDIR /app

# Copier les fichiers du projet
COPY ./src ./src
COPY ./pom.xml .

# Compiler le projet (skip tests pour accélérer)
RUN mvn clean package -DskipTests

# ===============================
# STAGE 2 : Runtime (Exécution)
# ===============================
FROM openjdk:17-jdk-alpine

# Volume pour les fichiers temporaires
VOLUME /tmp

# Copier le JAR depuis le stage builder
COPY --from=builder /app/target/*.jar gateway-service.jar

# Exposer le port du service
EXPOSE 8888

# Point d'entrée pour démarrer l'application
ENTRYPOINT ["java", "-jar", "/gateway-service.jar"]
