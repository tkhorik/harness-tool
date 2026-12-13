# Harness Tool

Coding-агент на Java 25, Spring Boot 4 и Spring AI 2 с локальной моделью (Ollama): от базовых запросов к модели до инструментов, управления контекстом, разрешений и автономного выполнения задач.

## Сборка и запуск

```bash
./mvnw test
./mvnw -DskipTests package
java -Dstdout.encoding=UTF-8 -jar target/harness-0.1.0-SNAPSHOT.jar
```
