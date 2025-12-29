# 🏗️ TP20 - Architecture Microservices avec Spring Cloud et Eureka

<div align="center">

![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2.0-6DB33F?style=for-the-badge&logo=spring-boot)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-2023.0.0-6DB33F?style=for-the-badge&logo=spring)
![Eureka](https://img.shields.io/badge/Netflix_Eureka-Discovery-E50914?style=for-the-badge&logo=netflix)
![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

**Réalisé par : Karzouz Saad**

*Mise en place d'une architecture microservices avec Service Discovery et API Gateway*

</div>

---

## 📋 Table des Matières

- [🎯 Objectif](#-objectif)
- [🏗️ Architecture](#️-architecture)
- [📦 Services](#-services)
- [🚀 Démarrage](#-démarrage)
- [📸 Démonstration](#-démonstration)
- [🔧 Configuration](#-configuration)
- [📁 Structure du Projet](#-structure-du-projet)

---

## 🎯 Objectif

L'objectif de ce TP est de concevoir et exécuter une architecture microservices complète utilisant **Spring Boot** et **Spring Cloud** :

1. **Service Registry (Eureka)** - Découverte dynamique des services
2. **Client Microservice** - Gestion des données clients (CRUD)
3. **Car Microservice** - Gestion des données voitures (CRUD)
4. **API Gateway** - Point d'entrée unique pour le routage des requêtes
5. **Communication inter-services** via RestTemplate et Eureka

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              ARCHITECTURE MICROSERVICES                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│    ┌─────────────────┐                                                       │
│    │   API Gateway   │  ← Port 8888                                          │
│    │  (Spring Cloud) │     Point d'entrée unique                             │
│    └────────┬────────┘                                                       │
│             │                                                                 │
│             │ Routes dynamiques via Eureka                                    │
│             │                                                                 │
│    ┌────────┴────────┐                                                       │
│    │                 │                                                        │
│    ▼                 ▼                                                        │
│ ┌──────────────┐  ┌──────────────┐                                           │
│ │  SERVICE     │  │  SERVICE     │                                           │
│ │  CLIENT      │  │  CAR         │                                           │
│ │  Port: 8081  │  │  Port: 8082  │                                           │
│ └──────┬───────┘  └──────┬───────┘                                           │
│        │                 │                                                    │
│        │                 │  Enregistrement                                    │
│        │                 │                                                    │
│        └────────┬────────┘                                                    │
│                 │                                                             │
│                 ▼                                                             │
│    ┌─────────────────────┐                                                   │
│    │   EUREKA SERVER     │  ← Port 8761                                      │
│    │  (Service Registry) │     Service Discovery                             │
│    └─────────────────────┘                                                   │
│                 │                                                             │
│                 ▼                                                             │
│    ┌─────────────────────┐                                                   │
│    │      MySQL DB       │  ← Port 3306                                      │
│    │  - clientservicedb  │                                                   │
│    │  - carservicedb     │                                                   │
│    └─────────────────────┘                                                   │
│                                                                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 📦 Services

### 1. Eureka Server (Service Discovery)
| Propriété | Valeur |
|-----------|--------|
| **Port** | 8761 |
| **Rôle** | Registre central des microservices |
| **Dashboard** | http://localhost:8761 |

### 2. Service Client
| Propriété | Valeur |
|-----------|--------|
| **Port** | 8081 |
| **Nom Eureka** | SERVICE-CLIENT |
| **Base de données** | clientservicedb |
| **Endpoints** | `/clients` (CRUD) |

### 3. Service Car (Voiture)
| Propriété | Valeur |
|-----------|--------|
| **Port** | 8082 |
| **Nom Eureka** | SERVICE-CAR |
| **Base de données** | carservicedb |
| **Endpoints** | `/cars` (CRUD) |

### 4. API Gateway
| Propriété | Valeur |
|-----------|--------|
| **Port** | 8888 |
| **Nom Eureka** | GATEWAY |
| **Rôle** | Routage dynamique vers les services |

---

## 🚀 Démarrage

### Prérequis
- Java 17+
- Maven 3.8+
- MySQL 8.0 (ou Docker)

### 1. Démarrer MySQL (Docker)
```bash
docker run -d --name mysql-tp20 \
  -e MYSQL_ALLOW_EMPTY_PASSWORD=yes \
  -p 3306:3306 \
  mysql:8.0
```

### 2. Ordre de démarrage des services

**Important** : Respecter cet ordre !

```bash
# 1. Eureka Server (en premier)
cd eureka-server
mvn spring-boot:run

# 2. Client Service
cd client-service
mvn spring-boot:run

# 3. Car Service
cd car-service
mvn spring-boot:run

# 4. Gateway (en dernier)
cd gateway
mvn spring-boot:run
```

### 3. Vérification
- **Eureka Dashboard** : http://localhost:8761
- **Service Client** : http://localhost:8081/clients
- **Service Car** : http://localhost:8082/cars
- **Gateway** : http://localhost:8888

---

## 📸 Démonstration

### Eureka Dashboard - Services Enregistrés

![Eureka Services Registered](Screenshots/eureka_services_registered.png)

**Services enregistrés avec succès :**
- ✅ **GATEWAY** - Port 8888 - Status UP
- ✅ **SERVICE-CAR** - Port 8082 - Status UP
- ✅ **SERVICE-CLIENT** - Port 8081 - Status UP

---

## 🔧 Configuration

### Eureka Server (`application.yml`)
```yaml
server:
  port: 8761

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
```

### Client/Car Service (`application.yml`)
```yaml
server:
  port: 8081  # ou 8082 pour car-service

spring:
  application:
    name: SERVICE-CLIENT  # ou SERVICE-CAR
  datasource:
    url: jdbc:mysql://localhost:3306/clientservicedb
    username: root
    password: ""

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

### Gateway (`application.yml`)
```yaml
server:
  port: 8888

spring:
  application:
    name: GATEWAY
  cloud:
    gateway:
      discovery:
        locator:
          enabled: true
          lower-case-service-id: true

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

---

## 📁 Structure du Projet

```
tp20/
├── 📄 README.md
├── 📁 Screenshots/
│   └── eureka_services_registered.png
│
├── 📁 eureka-server/           # Service Discovery
│   ├── pom.xml
│   └── src/main/
│       ├── java/.../EurekaServerApplication.java
│       └── resources/application.yml
│
├── 📁 client-service/          # Microservice Client
│   ├── pom.xml
│   └── src/main/
│       ├── java/.../
│       │   ├── ClientServiceApplication.java
│       │   ├── entity/Client.java
│       │   ├── repository/ClientRepository.java
│       │   ├── service/ClientService.java
│       │   └── controller/ClientController.java
│       └── resources/application.yml
│
├── 📁 car-service/             # Microservice Voiture
│   ├── pom.xml
│   └── src/main/
│       ├── java/.../
│       │   ├── CarServiceApplication.java
│       │   ├── entity/Car.java
│       │   ├── repository/CarRepository.java
│       │   ├── service/CarService.java
│       │   └── controller/CarController.java
│       └── resources/application.yml
│
└── 📁 gateway/                 # API Gateway
    ├── pom.xml
    └── src/main/
        ├── java/.../GatewayApplication.java
        └── resources/application.yml
```

---

## 📚 Technologies Utilisées

| Technologie | Version | Description |
|-------------|---------|-------------|
| Spring Boot | 3.2.0 | Framework Java |
| Spring Cloud | 2023.0.0 | Microservices |
| Netflix Eureka | - | Service Discovery |
| Spring Cloud Gateway | - | API Gateway |
| MySQL | 8.0 | Base de données |
| Lombok | - | Réduction du boilerplate |
| Maven | 3.8+ | Build tool |

---

## 🔗 Endpoints API

### Via Gateway (Port 8888)
```
GET  http://localhost:8888/service-client/clients
GET  http://localhost:8888/service-car/cars
```

### Accès Direct
```
# Client Service
GET  http://localhost:8081/clients
POST http://localhost:8081/clients
GET  http://localhost:8081/clients/{id}
PUT  http://localhost:8081/clients/{id}
DELETE http://localhost:8081/clients/{id}

# Car Service
GET  http://localhost:8082/cars
POST http://localhost:8082/cars
GET  http://localhost:8082/cars/{id}
PUT  http://localhost:8082/cars/{id}
DELETE http://localhost:8082/cars/{id}
```

---

<div align="center">

**🏗️ TP20 - Architecture Microservices**

*Réalisé par Karzouz Saad*

</div>
