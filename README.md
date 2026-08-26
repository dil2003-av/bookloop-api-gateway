# 🚪 BookLoop - API Gateway

## 👤 Student Information

- **Student Name:** Amarathunga Veedagamage Dilmi Kaushalya
- **Student Number:** [YOUR_STUDENT_NUMBER]
- **Slack Handle:** [YOUR_SLACK_HANDLE]
- **GCP Project ID:** project-fb5ef45c-cd3d-4991-92d

------------------------------------------------------------------------

## 📌 Project Overview

This repository contains the **API Gateway** component for the **BookLoop** microservices platform. Built using Spring Cloud Gateway, it serves as the single entry point for all client traffic, routing incoming HTTP requests to their respective backend services (Catalog Service, User Service, Media Service) after dynamic discovery via Eureka Server.

------------------------------------------------------------------------

## 🎯 Objectives

- Provide a single entry point for all frontend client requests.
- Integrate with Eureka Service Registry for dynamic load balancing and routing.
- Expose essential Actuator endpoints for GCP Load Balancer health checks.
- Handle global cross-origin resource sharing (CORS) configurations for web client integration.

------------------------------------------------------------------------

## 📊 Key Features

- **Dynamic Routing:** Automatically routes `/api/**` traffic to underlying microservices.
- **Load Balancing:** Integrates with Spring Cloud LoadBalancer to distribute traffic across active instances.
- **Health Monitoring:** Actuator endpoints exposed to support GCP Managed Instance Group (MIG) health probes.
- **Fault Tolerance:** Native compatibility with GCP High Availability infrastructure.

------------------------------------------------------------------------

## 📁 Project Structure

```text
bookloop-api-gateway/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/bookloop/apigateway/
│   │   │       └── ApiGatewayApplication.java
│   │   └── resources/
│   │       └── application.yml
│   └── test/
│
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md

```

---

## 🛠 Technologies Used

* **Java 25**

* **Spring Boot (3.x)**

* **Spring Cloud Gateway**

* **Spring Cloud Netflix Eureka Client**

* **Spring Boot Actuator**

* **Maven**
* **GCP Compute Engine & MIG (IaaS Deployment)**

* **PM2 (Process Manager)**


---

## 🚀 Setup & Getting Started Instructions

### Prerequisites

* Java 25 JDK installed


* Maven installed
* Eureka Server running on `http://localhost:8761`


### Local Execution

1. **Clone the repository:**
```bash
git clone [https://github.com/dil2003-av/bookloop-api-gateway.git](https://github.com/dil2003-av/bookloop-api-gateway.git)
cd bookloop-api-gateway

```


2. **Build the application:**
```bash
./mvnw clean package -DskipTests

```


3. **Run the gateway service:**
```bash
java -jar target/api-gateway-0.0.1-SNAPSHOT.jar

```


4. **Verify Gateway Routing:**
Access backend services via Gateway port: `http://localhost:8080/api/books`

---

## 📈 Platform Integration

* **Port:** `8080`

* **Service Registry:** Registers with Eureka Server as `API-GATEWAY`

* **Managed via:** PM2 Process Manager on GCP Virtual Machines



---

## 📌 Conclusion

The API Gateway acts as the central traffic manager for the BookLoop ecosystem, abstracting microservice routing complexity, enforcing platform health standards, and providing a secure entry point for cloud deployments.


