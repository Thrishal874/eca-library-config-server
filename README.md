# ECA Library - Config Server

Centralized external configuration service for the **Educational Campus Academy (ECA) Library Management System**.

---

## 📌 Student & Project Mandatory Information
- **Student Name:** Thrishal Weerasooriya
- **Student Number:** [Your Student ID / e.g. GDSE-XX-XXXX]
- **Slack Handle:** [Your Slack Handle / e.g. @thrishal] *(Optional)*
- **GCP Project ID:** eca-library-management-system *(Replace with your exact GCP Project ID)*

---

## 📖 Project Description
The **Config Server** is an integral microservice platform component built on **Spring Cloud Config Server**. It acts as the single source of truth for external application properties across all microservices (`customer-service`, `book-service`, `record-service`, and `api-gateway`).

### Key Features
- Centralizes application properties (`application.yaml`) per environment.
- Supports native filesystem configurations (`classpath:/configurations/`).
- Allows dynamic configuration changes without redeploying microservices.
- First service to start in the system initialization lifecycle.

---

## 🛠️ Technology Stack
- **Language:** Java 25 / 17
- **Framework:** Spring Boot 3.x
- **Platform Technology:** Spring Cloud Config Server (`spring-cloud-config-server`)
- **Build Tool:** Apache Maven
- **Default Port:** `9000`

---

## ⚙️ Configuration Details
- **Port:** `9000`
- **Application Name:** `config-server`
- **Search Path:** Native classpath `/configurations/`

---

## 🚀 Setup & Getting Started Instructions

### Prerequisites
- JDK 17 or JDK 25 installed
- Apache Maven 3.8+ installed

### Build the Artifact
```bash
mvn clean package -DskipTests
```

### Run Locally (Maven)
```bash
mvn spring-boot:run
```

### Run Executable JAR
```bash
java -jar target/config-server-1.0.0.jar
```

### Run with PM2 (GCP VM Deployment)
```bash
pm2 start target/config-server-1.0.0.jar --name "config-server"
```

### Verification
Access the configuration endpoint via browser or curl:
```bash
curl http://localhost:9000/customer-service/default
curl http://localhost:9000/book-service/default
curl http://localhost:9000/record-service/default
```
