# Location de voitures en microservices

[![CI](https://github.com/Feryel-Lassili/location-voitures-microservices/actions/workflows/ci.yml/badge.svg)](https://github.com/Feryel-Lassili/location-voitures-microservices/actions/workflows/ci.yml)

Plateforme de location de voitures réalisée par une équipe de sept dans le module **Applications Web Distribuées** (ESPRIT, 2026-2027).

> Projet d'équipe, publié ici avec l'accord de ses membres. Le dépôt d'origine est
> [celui de l'équipe](https://github.com/seddik123ss/location-voitures), et l'historique des commits garde le nom de chaque auteur. Ma partie est décrite [plus bas](#ma-contribution).

## Objectif

Le but était de comprendre comment des applications écrites dans des langages différents travaillent ensemble.
Chaque membre a développé un service avec un framework différent, et tous passent par la même infrastructure :

| Outil | À quoi il sert dans le projet |
|---|---|
| **API Gateway** | Point d'entrée unique : elle envoie chaque requête vers le bon service et vérifie les tokens |
| **Eureka** | Annuaire : chaque service s'y inscrit, et les autres le trouvent par son nom |
| **Keycloak** | Connexion et rôles (CLIENT, AGENT, ADMIN, et INTERNAL entre services) |
| **RabbitMQ** | Messages asynchrones entre services, avec une file d'erreurs pour les messages invalides |
| **Config Server** | Configuration commune non secrète |

## Architecture

```mermaid
flowchart TB
    F[Front Angular] --> G[API Gateway :8088]
    F -. connexion .-> K[Keycloak]
    G --> U[user-service<br/>Spring Boot]
    G --> V[vehicle-service<br/>Next.js]
    G --> R[reservation-service<br/>Laravel]
    G --> P[payment-service<br/>Django]
    G --> C[contract-service<br/>ASP.NET]
    G --> X[complaint-service<br/>Symfony]
    G --> M[ml-service<br/>FastAPI]
    G --> L[loyalty-service<br/>Spring Boot]
    R -- REST : prix conseillé --> M
    P & R & C -- messages --> Q[(RabbitMQ)]
    Q -- messages --> R & P & V & M
```

Tous les services s'inscrivent dans Eureka. Chacun a sa propre base de données.

## Les services

| Service | Rôle | Technologie | Base | Port | Auteur |
|---|---|---|---|---|---|
| user-service | utilisateurs et permis | Spring Boot (Java) | MySQL | 8101 | Montassar |
| vehicle-service | véhicules, catégories, agences | Next.js (Prisma) | MySQL | 8102 | Yossra |
| reservation-service | réservations | Laravel (PHP) | MySQL | 8103 | Aziz |
| payment-service | paiements et factures | Django (Python) | PostgreSQL | 8104 | Fadi |
| contract-service | contrats et retours | ASP.NET (C#) | PostgreSQL | 8105 | Rania |
| complaint-service | réclamations | Symfony (PHP) | MySQL | 8106 | Seddik |
| loyalty-service | fidélité et codes promo | Spring Boot (Java) | MySQL | 8108 | Fadi |
| **ml-service** | **prix journalier conseillé** | **FastAPI (Python)** | **PostgreSQL** | **8107** | **Feryel** |

## Ma contribution

**[ml-service](services/ml-service)**, le service de Machine Learning :
- il conseille un prix journalier selon la catégorie, l'agence, la saison, la durée et le délai de réservation ;
- reservation-service l'appelle en REST quand un client réserve ;
- il reçoit les réservations terminées par RabbitMQ pour enrichir ses données d'entraînement ;
- il gère plusieurs versions du modèle : entraîner, comparer, activer ;
- ses routes sont protégées par les rôles Keycloak.

**Dans le reste du projet :**
- le Config Server Spring Cloud ;
- l'inscription des utilisateurs dans Keycloak ;
- les pages Angular du service ML (versions du modèle et simulateur de prix) ;
- le [guide](docs/integration-locale.md) et les [scripts](scripts) pour lancer les services sur un seul PC.

### Résultats du modèle

| Modèle (validation) | Erreur moyenne (MAE) | R² |
|---|---|---|
| **XGBoost (retenu)** | **6,9 TND** | **0,988** |
| Random Forest | 8,3 TND | 0,982 |
| Régression linéaire | 16,5 TND | 0,924 |

**Ces données sont simulées** : 10 000 réservations générées avec des règles de prix réalistes et du bruit.
Les scores montrent que le modèle retrouve ces règles, pas qu'il prédirait aussi bien de vrais prix.

## Lancer le projet

Docker Desktop est nécessaire. Pour l'infrastructure seule :

```powershell
cd infra
copy .env.example .env
docker compose up -d
```

Pour les services et le front, suivre [docs/integration-locale.md](docs/integration-locale.md), puis :

```powershell
.\scripts\start-all.ps1
```

| Interface | Adresse |
|---|---|
| Application | http://localhost:4200 |
| Eureka | http://localhost:8761 |
| RabbitMQ | http://localhost:15672 |
| Keycloak | http://localhost:8180 |

## Outils

J'ai utilisé Claude comme outil IA.
