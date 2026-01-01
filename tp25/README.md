# TP-25 : Conteneurisation des Microservices avec Docker et Découverte de services via Consul

Ce projet est une reprise du TP-25, réorganisé et commenté différemment. Il contient trois microservices :
- **clientService**
- **gatewayService**
- **voitureService**

Chaque service possède son propre Dockerfile, fichier de configuration et structure de projet Spring Boot.

## Structure du projet

- `clientService/` : Service client
- `gatewayService/` : Service passerelle
- `voitureService/` : Service voiture

## Instructions

1. Complétez les fichiers `pom.xml` avec les dépendances nécessaires pour Spring Boot et Consul.
2. Ajoutez le code source Java dans les fichiers `*ServiceApplication.java`.
3. Renseignez les fichiers `application.properties` pour la configuration de chaque service.
4. Complétez les `Dockerfile` pour conteneuriser chaque service.
5. Ajoutez un fichier `docker-compose.yml` à la racine pour orchestrer les services et Consul.

## Lancement

1. Construisez chaque service avec Maven :
   ```sh
   mvn clean package
   ```
2. Construisez les images Docker :
   ```sh
   docker build -t clientservice ./clientService
   docker build -t gatewayservice ./gatewayService
   docker build -t voitureservice ./voitureService
   ```
3. Lancez l'ensemble avec Docker Compose :
   ```sh
   docker-compose up
   ```

## Auteur
TP adapté et restructuré par [Votre Nom].
