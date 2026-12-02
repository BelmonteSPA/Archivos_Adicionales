FROM eclipse-temurin:21-jdk-alpine
WORKDIR /app
COPY . .
RUN if [ -f "mvnw" ]; then chmod +x mvnw && ./mvnw clean package -DskipTests; \
    elif [ -f "gradlew" ]; then chmod +x gradlew && ./gradlew bootJar --no-daemon; \
    else apk add --no-cache maven && mvn clean package -DskipTests; fi
RUN cp target/*.jar app.jar 2>/dev/null || cp build/libs/*.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
