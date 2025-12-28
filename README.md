# Architecture Micro-services avec RestTemplate

## Description
![img.png](img.png)
![img_1.png](img_1.png)
Ce projet implémente une architecture micro-services avec Spring Boot et Spring Cloud. Il utilise RestTemplate pour la communication inter-services.

## Architecture

Le projet est composé des micro-services suivants :

| Service | Description | Port |
|---------|-------------|------|
| **EurekaServer** | Serveur de découverte de services (Service Registry) | 8761 |
| **Gateway** | API Gateway pour le routage des requêtes | 8888 |
| **Client** | Service de gestion des clients | 8081 |
| **Service-Voiture** | Service de gestion des voitures | 8082 |

```
                    ┌─────────────────┐
                    │  Eureka Server  │
                    │     (8761)      │
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│     Gateway     │ │     Client      │ │ Service-Voiture │
│     (8888)      │ │     (8081)      │ │     (8082)      │
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

## Prérequis

- Java 17 ou supérieur
- Maven 3.6+

## Installation

```bash
git clone <url-du-repo>
cd Architecture-Micro-services-avec-RestTemplate
```

## Build

Compiler tous les modules :

```bash
mvn clean install
```

## Exécution

### Ordre de démarrage recommandé :

1. **Eureka Server** (doit être démarré en premier)
```bash
cd EurekaServer
mvn spring-boot:run
```

2. **Gateway**
```bash
cd gateway
mvn spring-boot:run
```

3. **Service Client**
```bash
cd client
mvn spring-boot:run
```

4. **Service Voiture**
```bash
cd service-voiture
mvn spring-boot:run
```

## Accès aux services

- **Eureka Dashboard** : http://localhost:8761
- **Gateway** : http://localhost:8888
- **Service Client** : http://localhost:8081
- **Service Voiture** : http://localhost:8082

## Tests

Exécuter tous les tests :

```bash
mvn test
```

## Structure du projet

```
Architecture-Micro-services-avec-RestTemplate/
├── pom.xml                 # POM parent
├── EurekaServer/           # Serveur de découverte Eureka
├── gateway/                # API Gateway
├── client/                 # Service de gestion des clients
└── service-voiture/        # Service de gestion des voitures
```

## Technologies utilisées

- **Spring Boot 3.1.5**
- **Spring Cloud**
- **Netflix Eureka** - Service Discovery
- **Spring Cloud Gateway** - API Gateway
- **RestTemplate** - Communication inter-services
- **Maven** - Gestion des dépendances

## Auteur

@mousaab

---
*Projet réalisé dans le cadre d'un TP sur l'architecture micro-services*

