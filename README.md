# Spring Boot Application

Projet Spring Boot 3.5.10 avec Gradle.

## Structure

```
.
├── build.gradle              # Configuration Gradle avec Spring Boot 3.5.10
├── settings.gradle           # Configuration racine du projet
├── .gitignore
├── src/
│   ├── main/
│   │   ├── java/com/example/
│   │   │   ├── Application.java
│   │   │   └── controller/
│   │   │       └── HelloController.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/com/example/
│           └── ApplicationTests.java
└── gradle/wrapper/           # Gradle Wrapper
```

## Utilisation

### Build
```bash
./gradlew build
```

### Lancer l'application
```bash
./gradlew bootRun
```

### Tests
```bash
./gradlew test
```

### Dépendances incluses
- Spring Boot Web Starter
- Spring Data JPA
- H2 Database (pour tests/développement)
- Spring Boot Test Starter

## Java Version
Java 21

## Spring Boot Version
3.5.10
