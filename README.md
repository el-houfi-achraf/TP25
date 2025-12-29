# TP25 - Docker & Microservices avec Consul

## 🎯 Objectifs du Lab

À la fin de ce lab, vous serez capable de :

- ✅ **Expliquer** pourquoi Docker est utile en microservices
- ✅ **Créer** un Dockerfile multi-stage pour un microservice Spring Boot
- ✅ **Orchestrer** plusieurs conteneurs (MySQL, Consul, Gateway, Client, Voiture, phpMyAdmin) via Docker Compose
- ✅ **Comprendre** la différence entre `localhost` (machine hôte) et les noms DNS Docker (`mysql`, `consul`)
- ✅ **Vérifier** l'enregistrement automatique des services dans Consul
- ✅ **Diagnostiquer** les problèmes classiques (ports, réseau, base, dépendances)

---

## 📖 Scénario

Une petite architecture microservices est déjà prête (Client, Voiture, Gateway). En local "classique", chaque service démarre séparément, et la configuration dépend souvent de fichiers et d'adresses fixes.

**Dans ce lab, tout sera démarré en un seul clic grâce à Docker Compose**, et la découverte de services sera assurée par **Consul**.

---

## 📋 Prérequis (Check avant de démarrer)

### Outils requis

| Outil | Vérification |
|-------|-------------|
| Docker | `docker --version` |
| Docker Compose | `docker compose version` |
| Maven (optionnel) | `mvn -version` |

### Vérifications à exécuter dans un terminal

```bash
# Vérifier Docker
docker --version

# Vérifier Docker Compose
docker compose version

# Vérifier Maven (si besoin de compiler localement)
mvn -version
```

### Ports à vérifier

Assurez-vous que ces ports ne sont pas déjà utilisés :

| Port | Service |
|------|---------|
| **8500** | Consul |
| **3306** | MySQL |
| **8081** | phpMyAdmin |
| **8888** | Gateway |
| **8088** | Client |
| **8089** | Voiture |

> ⚠️ **Note** : Si un port est pris, Docker Compose échouera avec le message `"port is already allocated"`.

---

## 📁 Structure de travail recommandée

```
TP25/
├── docker-compose.yml
├── README.md
├── clientService/
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/...
├── voitureService/
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/...
└── gatewayService/
    ├── Dockerfile
    ├── pom.xml
    └── src/...
```

---

## 📚 Étape 1 — Comprendre la logique "Docker + Microservices"

### Pourquoi Docker aide vraiment ?

En microservices, on a souvent :

| Défi | Solution Docker |
|------|-----------------|
| Plusieurs services à lancer | Un seul `docker compose up` |
| Plusieurs dépendances (base, discovery, gateway) | Images prépackagées |
| Plusieurs ports à gérer | Configuration centralisée |
| Plusieurs configurations | Variables d'environnement |

**Docker apporte :**

- 📦 **Isolation** : Chaque service a son propre environnement
- 🔄 **Reproductibilité** : Même machine = même résultat
- ⚡ **Démarrage global** : Un seul fichier Compose pour tout

### ✅ Checkpoint

> **Avant d'écrire du code**, soyez capable d'expliquer ceci en une phrase :
> 
> *"Docker permet de lancer toute l'architecture microservices de manière reproductible, sans installation manuelle service par service."*

---

## 📚 Étape 2 — Créer un Dockerfile (microservice Client)

### Objectif

Créer une image Docker qui :
1. **Compile** le projet
2. **Lance** le JAR compilé

### Action

Dans `clientService/`, créer un fichier `Dockerfile` avec le contenu suivant :

```dockerfile
# ===============================
# STAGE 1 : Build (Compilation)
# ===============================
FROM maven:3.8.4-openjdk-17 AS builder

WORKDIR /app

# Copier les fichiers du projet
COPY ./src ./src
COPY ./pom.xml .

# Compiler le projet
RUN mvn clean package -DskipTests

# ===============================
# STAGE 2 : Runtime (Exécution)
# ===============================
FROM openjdk:17-jdk-alpine

VOLUME /tmp

# Copier le JAR depuis le stage builder
COPY --from=builder /app/target/*.jar client-service.jar

# Point d'entrée
ENTRYPOINT ["java", "-jar", "/client-service.jar"]
```

### 📖 Explication pédagogique

| Stage | Image utilisée | Rôle |
|-------|---------------|------|
| **Builder** | `maven:3.8.4-openjdk-17` | Contient Maven + JDK pour compiler |
| **Runtime** | `openjdk:17-jdk-alpine` | Image légère (~200MB) pour exécuter le JAR |

**Pourquoi multi-stage ?**
- L'image finale ne contient **que** le JDK + le JAR
- Pas de Maven, pas de code source = image plus petite et plus sécurisée

### ✅ Checkpoint (important)

> Expliquer la différence entre :
> - **"builder image"** = compile le code
> - **"runtime image"** = exécute l'application

---

## 📚 Étape 3 — Créer les Dockerfile pour Voiture et Gateway

### Action

Répéter exactement la même démarche :

1. Copier le Dockerfile dans `voitureService/`
2. Copier le Dockerfile dans `gatewayService/`

### 🔧 Adaptation par service

| Service | Nom du JAR |
|---------|-----------|
| Client | `client-service.jar` |
| Voiture | `voiture-service.jar` |
| Gateway | `gateway-service.jar` |

---

## 📚 Étape 4 — Test rapide : construire une image

### Objectif

Valider qu'un Dockerfile fonctionne avant de passer à Compose.

### Action

Depuis le dossier racine (`TP25/`) :

```bash
# Construire l'image Client
docker build -t client-service:1.0 ./clientService
```

### ✅ Attendu

- ✅ Pas d'erreur Maven
- ✅ L'image se construit correctement

### ❌ Si erreur

| Message d'erreur | Cause probable | Solution |
|-----------------|----------------|----------|
| `Cannot find pom.xml` | Mauvais context | Vérifier le chemin du COPY |
| `mvn not found` | Mauvais stage | Utiliser l'image Maven |
| `Compilation failed` | Projet ne compile pas | Corriger le code source |

---

## 📚 Étape 5 — Créer docker-compose.yml (orchestration complète)

### Objectif

Définir l'infrastructure complète :

```
┌─────────────────────────────────────────────────────────────────┐
│                    Docker Network                               │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌────────┐ │
│  │  MySQL  │  │ Consul  │  │ Gateway │  │ Client  │  │Voiture │ │
│  │  :3306  │  │  :8500  │  │  :8888  │  │  :8088  │  │ :8089  │ │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘  └────────┘ │
│                    ┌────────────┐                               │
│                    │ phpMyAdmin │                               │
│                    │   :8081    │                               │
│                    └────────────┘                               │
└─────────────────────────────────────────────────────────────────┘
```

### Action

Créer `docker-compose.yml` à la racine (voir le fichier fourni dans ce TP).

### 🔑 Point crucial : "localhost" n'est pas correct en Docker

Dans Docker Compose :

| Nom DNS | Ce qu'il représente |
|---------|---------------------|
| `mysql` | Le conteneur MySQL |
| `consul` | Le conteneur Consul |
| `localhost` | Le conteneur **lui-même** ❌ |

**Donc :**
- ✅ `jdbc:mysql://mysql:3306/...` — **Correct**
- ❌ `jdbc:mysql://localhost:3306/...` — **Faux** (localhost = conteneur lui-même)

### ✅ Checkpoint

> Savoir expliquer : **pourquoi "mysql" et pas "localhost"**.

---

## 📚 Étape 6 — Lancer toute l'architecture

### Action

Depuis le dossier racine (`TP25/`) :

```bash
# Construire et démarrer tous les services
docker compose up -d --build

# Vérifier l'état des conteneurs
docker compose ps

# Voir les logs en temps réel (si besoin)
docker compose logs -f consul
docker compose logs -f client-service
```

### Commandes utiles

| Commande | Description |
|----------|-------------|
| `docker compose up -d` | Démarrer en arrière-plan |
| `docker compose up -d --build` | Reconstruire et démarrer |
| `docker compose ps` | Lister les conteneurs |
| `docker compose logs -f <service>` | Suivre les logs d'un service |
| `docker compose down` | Arrêter et supprimer les conteneurs |
| `docker compose restart <service>` | Redémarrer un service |

---

## 📚 Étape 7 — Vérifications (résultats attendus)

### Vérification 1 : Consul UI 🔍

**Ouvrir :** [http://localhost:8500/](http://localhost:8500/)

Aller dans **"Services"**.

**Attendu :** Voir apparaître :
- ✅ `gateway`
- ✅ `service-client`
- ✅ `service-voiture`

*(selon les noms définis dans `spring.application.name`)*

### Vérification 2 : phpMyAdmin 🗄️

**Ouvrir :** [http://localhost:8081/](http://localhost:8081/)

**Connexion :**
| Champ | Valeur |
|-------|--------|
| Server | `mysql` |
| Username | `root` |
| Password | `root` |

**Attendu :** Bases de données visibles :
- ✅ `Micro_ClientDB`
- ✅ `Micro_VoitureDB`

### Vérification 3 : Ports exposés 🌐

| Service | URL |
|---------|-----|
| Gateway | [http://localhost:8888/](http://localhost:8888/) |
| Client | [http://localhost:8088/](http://localhost:8088/) |
| Voiture | [http://localhost:8089/](http://localhost:8089/) |

---

## 📚 Étape 8 — Mini défis (style Google Labs)

### 🎯 Défi 1 : Redémarrer un service et observer Consul

```bash
docker compose restart client-service
```

Observer la liste des services dans Consul :
- Le service disparaît-il temporairement ?
- Comment Consul détecte-t-il son retour ?

### 🎯 Défi 2 : Lire les logs du Gateway

```bash
docker compose logs -f gateway-service
```

**Repérer :**
- 🔍 Démarrage Spring Boot
- 🔍 Connexion à Consul
- 🔍 Enregistrement du service

### 🎯 Défi 3 : Arrêter MySQL et observer le comportement

```bash
docker compose stop mysql
```

**Questions :**
- Que se passe-t-il pour les services Client et Voiture ?
- Comment rétablir la situation ?

```bash
docker compose start mysql
```

---

## 📝 Résumé

Dans ce lab, vous avez appris à :

| Concept | Ce que vous avez fait |
|---------|----------------------|
| **Containerisation** | Créer des Dockerfiles multi-stage |
| **Orchestration** | Définir l'architecture avec docker-compose |
| **Service Discovery** | Configurer Consul pour la découverte |
| **Networking** | Comprendre les noms DNS Docker |
| **Debugging** | Lire les logs et diagnostiquer les erreurs |

### Architecture finale

```
                    ┌──────────────┐
                    │   Browser    │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │   Gateway    │
                    │    :8888     │
                    └──────┬───────┘
                           │
              ┌────────────┴────────────┐
              │                         │
       ┌──────▼───────┐          ┌──────▼───────┐
       │    Client    │          │   Voiture    │
       │    :8088     │          │    :8089     │
       └──────┬───────┘          └──────┬───────┘
              │                         │
              └────────────┬────────────┘
                           │
                    ┌──────▼───────┐
                    │    MySQL     │
                    │    :3306     │
                    └──────────────┘
                           │
                    ┌──────▼───────┐
                    │   Consul     │
                    │    :8500     │
                    └──────────────┘
```

---

## 🔗 Commandes de référence

```bash
# Démarrer l'architecture
docker compose up -d --build

# Voir les logs
docker compose logs -f

# Arrêter l'architecture
docker compose down

# Nettoyer tout (images, volumes)
docker compose down --rmi all -v
```

---

## ❓ FAQ - Problèmes courants

### "Port is already allocated"
Un autre service utilise déjà le port. Arrêtez-le ou changez le mapping dans `docker-compose.yml`.

### "Cannot connect to MySQL"
- Vérifiez que le conteneur MySQL est démarré : `docker compose ps`
- Vérifiez que vous utilisez `mysql` comme host (pas `localhost`)

### "Service not registered in Consul"
- Vérifiez les variables d'environnement `SPRING_CLOUD_CONSUL_*`
- Vérifiez les logs du service : `docker compose logs <service>`

### "Image build failed"
- Vérifiez que `pom.xml` et `src/` sont présents
- Vérifiez que le projet compile localement : `mvn clean package`
