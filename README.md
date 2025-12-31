# TP 26 : Microservice observable & résilient avec MySQL + Actuator + Profiles + Wait Strategy + Resilience4j + Multi-instances

## Vue d'ensemble

On va construire 2 microservices :

- **pricing-service** : Un petit service qui renvoie un prix. Il peut "tomber en panne" volontairement pour tester la robustesse.
- **book-service** : Un service qui gère des livres (titre, auteur, stock) dans une base MySQL.

Quand on emprunte un livre, book-service :
- décrémente le stock en base
- appelle pricing-service pour récupérer un prix
- si pricing-service est en panne, book-service ne doit pas planter ⇒ il doit continuer avec un fallback.

Ensuite on déploie tout dans Docker Compose :
- une base MySQL (avec volume pour garder les données)
- pricing-service
- 3 instances de book-service (comme en production)
- et on met une wait strategy pour éviter que book-service démarre avant MySQL (erreur classique).

## Ce que le lab produit à la fin

- **pricing-service** (port machine 8082) : renvoie un prix, peut simuler une panne
- **book-service** en 3 instances :
  - instance 1 : port machine 8081
  - instance 2 : port machine 8083
  - instance 3 : port machine 8084
- **mysql** (port machine 3306) + volume pour garder les données

## Ce que l'étudiant apprend

- **Actuator** : "comment vérifier si un service est vivant et prêt"
- **Healthcheck Docker** : "comment Docker sait qu'un service est OK"
- **Profiles Spring** : "comment changer la config selon l'environnement"
- **MySQL volume** : "comment garder les données après redémarrage"
- **Wait strategy** : "comment attendre MySQL avant démarrer l'app"
- **Résilience** : retry + circuit breaker + fallback (Resilience4j)
- **Multi-instances** : pourquoi synchronized ne marche plus et comment faire avec un verrou DB

## Prérequis et conventions

### Prérequis

- JDK 17 ou 21
- Maven 3.9+
- Docker + Docker Compose (v2 conseillé)

### Convention de packages

- pricing-service : `com.example.pricingservice`
- book-service : `com.example.bookservice`

## Arborescence finale

```
TP 26/
├── book-service/
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/
├── pricing-service/
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/
└── docker-compose.yml
```

**Remarque (débutant)** : Deux projets séparés = deux applications Spring Boot indépendantes. Chacun génère son jar et démarre avec sa propre JVM.

## Étape 1 — Création de pricing-service (Web + Actuator)

### 1.1 Structure du projet

Le projet est déjà créé avec :
- Spring Boot 3.3.0
- Spring Web
- Spring Boot Actuator

### 1.2 Config Actuator + port

Fichier : `pricing-service/src/main/resources/application.yml`

```yaml
server:
  port: 8082

management:
  endpoints:
    web:
      exposure:
        include: "health,info"
  endpoint:
    health:
      show-details: "always"
      probes:
        enabled: true
```

**Explication** :
- `server.port=8082` : éviter conflit avec book-service
- `exposure.include` : rend accessibles `/actuator/health` et `/actuator/info`
- `probes.enabled=true` : active `/actuator/health/liveness` et `/actuator/health/readiness`

**Remarque (très fréquente)** : Si `exposure.include` n'inclut pas health, Docker healthcheck échoue même si l'application tourne.

### 1.3 API pricing + simulation de panne

Le contrôleur `PricingController` permet :
- `fail=true` : provoquer une panne à volonté (test résilience)
- "random failure" : reproduit un service instable (réseau / surcharge)

**Remarque** : Sans simulation de panne, Resilience4j est difficile à observer, car tout marche "trop bien".

### 1.4 Démarrage + checkpoints

Dans `pricing-service/` :
```bash
mvn spring-boot:run
```

**Checkpoint 1 — Health**
- GET `http://localhost:8082/actuator/health`
- GET `http://localhost:8082/actuator/health/readiness`
- Attendu : `status: "UP"`

**Checkpoint 2 — Prix**
- GET `http://localhost:8082/api/prices/1` → nombre
- GET `http://localhost:8082/api/prices/1?fail=true` → erreur (normal)

## Étape 2 — Création de book-service (Web + JPA + MySQL + H2 + Actuator + Resilience4j)

### 2.1 Structure du projet

Le projet est déjà créé avec :
- Spring Boot 3.3.0
- Spring Web
- Spring Data JPA
- Spring Boot Actuator
- MySQL Driver
- H2 Database (pour le profil dev)
- Resilience4j

### 2.2 Resilience4j dans pom.xml

La dépendance est déjà ajoutée :
```xml
<dependency>
  <groupId>io.github.resilience4j</groupId>
  <artifactId>resilience4j-spring-boot3</artifactId>
  <version>2.2.0</version>
</dependency>
```

**Explication** : Cette dépendance apporte les annotations `@Retry`, `@CircuitBreaker`, etc.

### 2.3 Configuration : commun + profils

#### 2.3.1 `application.yml` (commun)

Configuration commune avec Resilience4j :
- Retry : retente 3 fois l'appel pricing si échec
- CircuitBreaker : si trop d'échecs, "coupe" l'appel pendant 10s

#### 2.3.2 `application-dev.yml` (H2)

H2 est une DB en mémoire : aucun Docker nécessaire en dev. Redémarrage = données perdues (c'est normal en dev).

#### 2.3.3 `application-docker.yml` (MySQL + DNS compose)

- `mysql` et `pricing-service` sont les noms Docker Compose (DNS automatique)
- Dans Docker, `localhost` ne pointe pas vers la machine, mais vers le conteneur lui-même

**Remarque (erreur N°1)** : Mettre `localhost:3306` dans Docker provoque souvent un "Connection refused", car localhost = conteneur, pas MySQL.

## Étape 3 — Code book-service

### 3.1 Entité Book

L'entité `Book` contient :
- id, title, author, stock
- Méthode `decrementStock()` avec validation métier

### 3.2 Repository (avec verrou DB pour multi-instances)

Le repository utilise `PESSIMISTIC_WRITE` pour le verrou DB :
- 3 instances = 3 JVM
- `synchronized` ne protège que dans une JVM
- Le verrou DB dit à MySQL : "quand une transaction emprunte ce livre, les autres attendent"

**Remarque** : C'est la solution la plus facile à comprendre en TP. Alternative plus scalable : `@Version` (optimistic locking).

### 3.3 HTTP client avec timeouts

Le `RestTemplate` est configuré avec :
- timeout connect : limite phase de connexion
- timeout read : limite attente réponse

Sans timeout, un appel peut rester bloqué → threads épuisés.

### 3.4 PricingClient (Resilience4j : retry + circuit breaker + fallback)

**Comment ça se lit (logique simple)** :
1. Essayer `getPrice`
2. Si échec : retry retente 3 fois
3. Si trop d'échecs : circuit breaker "ouvre" et évite d'appeler pricing
4. Dans tous les cas difficiles : fallback renvoie 0.0 au lieu de planter

**Remarque (erreur N°2)** : Fallback non appelé si la signature n'est pas correcte. La méthode fallback doit avoir les mêmes paramètres + Throwable.

### 3.5 Service métier + transaction (borrow)

`@Transactional` signifie :
- lecture + modification stock = une seule opération atomique
- si exception, la transaction est annulée (rollback)

**Remarque** : Sans transaction + verrou DB, deux instances peuvent décrémenter en parallèle.

### 3.6 Controller REST

Endpoints :
- `GET /api/books` : liste tous les livres
- `POST /api/books` : créer un livre
- `POST /api/books/{id}/borrow` : emprunter un livre

### 3.7 Endpoint debug "instance"

Pour prouver multi-instances : `GET /api/debug/instance`

**Remarque importante (débutant)** : `internalPort=8081` = port dans le conteneur. L'instance 2 sera accessible sur la machine via 8083, mais à l'intérieur elle écoute toujours 8081. C'est normal : Docker fait une redirection 8083 -> 8081.

### 3.8 Gestion des erreurs

- `IllegalArgumentException` → HTTP 400 (BAD_REQUEST)
- `IllegalStateException` → HTTP 409 (CONFLICT)

Stock épuisé = HTTP 409 (conflit) plutôt qu'un 500.

## Étape 4 — Test local (sans Docker) en profil dev

### 4.1 Démarrer pricing (terminal 1)

```bash
cd pricing-service
mvn spring-boot:run
```

### 4.2 Démarrer book en H2 (terminal 2)

```bash
cd book-service
SPRING_PROFILES_ACTIVE=dev mvn spring-boot:run
```

### Checkpoints

**health book** : GET `http://localhost:8081/actuator/health`

**créer un livre** :
```bash
curl -X POST http://localhost:8081/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"Dune","author":"Herbert","stock":2}'
```

**emprunter** :
```bash
curl -X POST http://localhost:8081/api/books/1/borrow
```

## Étape 5 — Dockerisation

### 5.1 pricing-service/Dockerfile

Build multi-stage :
1. Stage build : Maven compile le projet
2. Stage runtime : JRE + curl (pour healthcheck)

### 5.2 book-service/Dockerfile

Même principe avec `ENV SPRING_PROFILES_ACTIVE=docker` pour forcer le profil docker dans l'image.

**Remarque** : `ENV SPRING_PROFILES_ACTIVE=docker` force le profil docker dans l'image. Dans docker-compose, `SPRING_PROFILES_ACTIVE: docker` peut rester (redondant mais clair).

## Étape 6 — Docker Compose : MySQL + volume + healthchecks + wait strategy + 3 instances

Le fichier `docker-compose.yml` contient :

- **volumes mysql_data** : données MySQL persistantes
- **healthcheck mysql** : MySQL est "ready" seulement quand `mysqladmin ping` répond
- **depends_on condition: service_healthy** : book-service démarre seulement quand MySQL + pricing sont prêts

**Remarque (erreur N°3)** : Sans wait strategy, book-service tente MySQL trop tôt → échec au démarrage ou erreurs en boucle.

## Étape 7 — Exécution du stack

À la racine :
```bash
docker compose up -d --build
```

### Checkpoints santé

```bash
curl -s http://localhost:8082/actuator/health
curl -s http://localhost:8081/actuator/health
curl -s http://localhost:8083/actuator/health
curl -s http://localhost:8084/actuator/health
```

### Checkpoint multi-instances

```bash
curl -s http://localhost:8081/api/debug/instance
curl -s http://localhost:8083/api/debug/instance
curl -s http://localhost:8084/api/debug/instance
```

**Attendu** : 3 `instance=<hostname>` différents.

## Étape 8 — Scénarios de validation (les plus importants)

### 8.1 Données partagées (même MySQL)

**Créer un livre via instance 1** :
```bash
curl -X POST http://localhost:8081/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"Dune","author":"Herbert","stock":3}'
```

**Lire via instance 2 et 3** :
```bash
curl -s http://localhost:8083/api/books
curl -s http://localhost:8084/api/books
```

**Attendu** : même liste (DB commune).

### 8.2 Stock cohérent (verrou DB)

**Emprunts répartis** :
```bash
curl -X POST http://localhost:8081/api/books/1/borrow
curl -X POST http://localhost:8083/api/books/1/borrow
curl -X POST http://localhost:8084/api/books/1/borrow
curl -X POST http://localhost:8083/api/books/1/borrow
```

**Attendu** :
- 3 succès (stock 3 → 0)
- 4e : HTTP 409 + `{"error":"Plus d'exemplaires"}`

**Remarque** : Si le verrou DB est absent, des comportements bizarres peuvent apparaître sous concurrence.

### 8.3 Résilience : pricing down (fallback)

**Stop pricing** :
```bash
docker compose stop pricing-service
```

**Emprunter** :
```bash
curl -X POST http://localhost:8081/api/books/1/borrow
```

**Attendu** : réponse OK (si stock > 0) et `price=0.0`.

**Relancer pricing** :
```bash
docker compose start pricing-service
```

### 8.4 Volume MySQL : persistance après redémarrage

```bash
docker compose down
docker compose up -d
curl -s http://localhost:8081/api/books
```

**Attendu** : le livre existe encore.

## Remarques pédagogiques (à retenir)

- **Profiles** : dev = H2, docker = MySQL container
- **Actuator** : health/readiness/liveness sert à l'infra
- **Wait strategy** : évite les démarrages "trop tôt"
- **Multi-instances** : verrou JVM inutile → utiliser verrou DB/optimistic locking
- **Résilience** : fallback empêche une panne externe de casser tout le service

## Commandes utiles

### Voir les logs
```bash
docker compose logs -f pricing-service
docker compose logs -f book-service-1
```

### Arrêter tous les services
```bash
docker compose down
```

### Arrêter et supprimer les volumes (⚠️ supprime les données)
```bash
docker compose down -v
```

### Redémarrer un service
```bash
docker compose restart book-service-1
```

### Voir l'état des services
```bash
docker compose ps
```

## Dépannage

### Les services ne démarrent pas

Vérifier les logs :
```bash
docker compose logs
```

### Port déjà utilisé

Vérifier qu'aucun autre service n'utilise les ports :
- 8081, 8082, 8083, 8084, 3306

### Erreur de connexion à MySQL

Vérifier :
1. Que MySQL est démarré : `docker compose ps`
2. Que l'URL utilise `mysql` et non `localhost` dans `application-docker.yml`
3. Les logs MySQL : `docker compose logs -f mysql`

### Healthcheck échoue

Vérifier :
1. Que Actuator expose `/actuator/health` dans `application.yml`
2. Que curl est installé dans le conteneur (dans le Dockerfile)
3. Les logs du service : `docker compose logs -f [service-name]`

## Structure finale

```
TP 26/
├── book-service/
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/
│       └── main/
│           ├── java/com/example/bookservice/
│           │   ├── BookServiceApplication.java
│           │   ├── config/HttpConfig.java
│           │   ├── domain/Book.java
│           │   ├── repo/BookRepository.java
│           │   ├── service/BookService.java
│           │   ├── service/PricingClient.java
│           │   └── web/
│           │       ├── ApiErrors.java
│           │       ├── BookController.java
│           │       └── InstanceController.java
│           └── resources/
│               ├── application.yml
│               ├── application-dev.yml
│               └── application-docker.yml
├── pricing-service/
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/
│       └── main/
│           ├── java/com/example/pricingservice/
│           │   ├── PricingServiceApplication.java
│           │   └── web/PricingController.java
│           └── resources/
│               └── application.yml
├── docker-compose.yml
└── README.md
```

## Références

- [Spring Boot Actuator](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html)
- [Resilience4j Documentation](https://resilience4j.readme.io/)
- [Docker Compose Healthchecks](https://docs.docker.com/compose/compose-file/compose-file-v3/#healthcheck)
- [Spring Profiles](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.profiles)

