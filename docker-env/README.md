# Environnement de Test Docker

Cet environnement `docker-compose` est conçu pour fournir un terrain de jeu isolé pour les exercices **Purple Team**. Il met en place les composants de base suivants :

1.  **Elasticsearch & Kibana (Blue Team)** : Un SIEM/Logging de base pour la collecte et l'analyse des logs.
2.  **Kali Linux (Red Team)** : Un conteneur pré-configuré avec les outils d'attaque de Kali Linux.
3.  **DVWA (Target)** : Une application web délibérément vulnérable (Damn Vulnerable Web Application) pour servir de cible.

## Prérequis

*   Docker
*   Docker Compose

## Démarrage de l'Environnement

1.  Assurez-vous d'être dans le répertoire `docker-env/`.
2.  Lancez les conteneurs :
    ```bash
    docker-compose up -d
    ```

## Accès aux Services

| Service | Rôle | Accès |
| :--- | :--- | :--- |
| **Kibana** | Visualisation des logs (Blue Team) | `http://localhost:5601` |
| **DVWA** | Cible d'attaque (Target) | `http://localhost:8080` |
| **Kali Linux** | Conteneur d'attaque (Red Team) | `docker exec -it kali-red-team /bin/bash` |

### Configuration Initiale de DVWA

Lors du premier accès à `http://localhost:8080`, vous devrez :
1.  Cliquer sur "Create / Reset Database".
2.  Les identifiants par défaut sont `admin` / `password`.

### Utilisation Purple Team

*   **Red Team (Kali)** : Lancez des outils comme `nmap` ou `sqlmap` depuis le conteneur Kali contre la cible DVWA (`dvwa-target` ou son IP interne au réseau Docker).
*   **Blue Team (Kibana)** : Configurez l'ingestion de logs (par exemple, des logs d'accès web de DVWA ou des logs de pare-feu si ajoutés) pour visualiser les attaques en temps réel.

## Arrêt de l'Environnement

Pour arrêter et supprimer les conteneurs et le réseau :
```bash
docker-compose down
```

Pour supprimer également les données persistantes d'Elasticsearch :
```bash
docker-compose down -v
```
