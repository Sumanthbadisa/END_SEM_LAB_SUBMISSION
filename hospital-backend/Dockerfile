# ---------- Build stage ----------
# Uses Maven with Eclipse Temurin JDK 21 for compilation
# Note: cache mounts require Docker BuildKit (see build command below)
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app

# Copy only pom first to populate dependency cache
COPY pom.xml ./

# Cache local Maven repository to speed rebuilds
# Requires BuildKit enabled (DOCKER_BUILDKIT=1)
RUN --mount=type=cache,target=/root/.m2 mvn -B -DskipTests dependency:go-offline

# Copy sources and build
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 mvn -B -DskipTests clean package

# ---------- Run stage ----------
# Smaller runtime image (JRE)
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

# Create non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# Copy fat/uber jar from build stage
# If your build produces a uniquely named jar, the wildcard picks it up
COPY --from=build /app/target/*.jar app.jar

# Allow overriding Java options at runtime
ENV JAVA_OPTS=""

EXPOSE 8081

# Use exec form so signals are forwarded correctly
ENTRYPOINT ["sh","-c","exec java $JAVA_OPTS -jar /app/app.jar"]
