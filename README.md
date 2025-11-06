# Cyber-Tools Repository

Bienvenue dans le dépôt **Cyber-Tools**, une collection organisée d'outils de cybersécurité essentiels pour les équipes **Blue Team** (Défense), **Red Team** (Attaque) et **Purple Team** (Collaboration).

Ce dépôt est conçu pour servir de référence rapide et de base pour la mise en place d'un environnement de test sécurisé.

## Table des Matières
1. [Outils Blue Team (Défense)](#outils-blue-team-défense)
2. [Outils Red Team (Attaque)](#outils-red-team-attaque)
3. [Outils Purple Team (Collaboration)](#outils-purple-team-collaboration)
4. [Environnement de Test (Docker)](#environnement-de-test-docker)
5. [Installation et Utilisation](#installation-et-utilisation)

---

## Outils Blue Team (Défense)

Les outils de la Blue Team sont axés sur la **prévention**, la **détection** et la **réponse** aux incidents de sécurité. Ils sont cruciaux pour maintenir la résilience des systèmes d'information.

| Catégorie | Outil | Description |
| :--- | :--- | :--- |
| **SIEM/Logging** | **Elastic Stack (ELK)** | Suite pour la recherche, l'analyse et la visualisation de logs. |
| | **Splunk** | Plateforme de sécurité et d'observabilité pour l'analyse de données machine. |
| | **Sysmon** | Service système Windows qui surveille et enregistre l'activité du système. |
| **Détection d'Intrusion** | **Snort** | Système de détection d'intrusion réseau (NIDS) open-source. |
| | **Suricata** | Moteur de détection d'intrusion, de prévention et de surveillance de sécurité réseau. |
| **Analyse Forensique** | **Volatility** | Framework d'extraction d'artefacts numériques à partir d'échantillons de mémoire vive. |
| | **Autopsy** | Outil d'analyse forensique numérique open-source. |
| **Analyse de Malware** | **Ghidra** | Outil d'ingénierie inverse (reverse engineering) de la NSA. |
| **Threat Intel/IR** | **MISP** | Plateforme de partage d'informations sur les menaces. |
| | **TheHive** | Plateforme de réponse aux incidents. |

Pour une liste détaillée, consultez le fichier [blue-team/TOOLS.md](./blue-team/TOOLS.md).

## Outils Red Team (Attaque)

Les outils de la Red Team sont utilisés pour simuler des attaques réelles, permettant de tester l'efficacité des défenses et d'identifier les vulnérabilités avant qu'elles ne soient exploitées par des acteurs malveillants.

| Catégorie | Outil | Description |
| :--- | :--- | :--- |
| **Scanning/Reconnaissance** | **Nmap** | Scanner de ports et outil de découverte de réseau. |
| | **Masscan** | Scanner de ports ultra-rapide. |
| **Exploitation** | **Metasploit Framework** | Plateforme de développement et d'exécution d'exploits. |
| | **SQLmap** | Outil d'automatisation de l'injection SQL. |
| **Post-Exploitation/C2** | **Cobalt Strike** | Plateforme commerciale de simulation d'adversaire (C2). |
| | **Caldera** | Plateforme d'émulation d'adversaire open-source de la NSA. |
| **Web Application** | **Burp Suite** | Suite d'outils pour les tests de sécurité des applications web. |
| **Active Directory** | **BloodHound** | Outil d'analyse des relations dans un environnement Active Directory. |
| **Phishing** | **GoPhish** | Framework open-source pour les simulations de phishing. |

Pour une liste détaillée, consultez le fichier [red-team/TOOLS.md](./red-team/TOOLS.md).

## Outils Purple Team (Collaboration)

La Purple Team est la fonction qui assure la collaboration et le feedback continu entre la Red Team et la Blue Team. Elle utilise les outils des deux équipes pour améliorer la posture de sécurité globale.

| Outil | Description | Utilisation Purple Team |
| :--- | :--- | :--- |
| **MITRE ATT&CK** | Base de connaissances des tactiques et techniques des adversaires. | Alignement des tests Red Team sur les capacités Blue Team. |
| **Caldera** | Plateforme d'émulation d'adversaire. | Exécuter des scénarios d'attaque pour tester la détection Blue Team. |
| **Atomic Red Team** | Ensemble de tests unitaires pour simuler des techniques ATT&CK. | Automatiser les tests de détection. |
| **BAS** | **Picus Security (BAS)** | Plateforme de Simulation de Brèche et d'Attaque. |
| **Reporting** | **VECTR** | Plateforme pour suivre et gérer les exercices Red Team. |

Pour une liste détaillée, consultez le fichier [purple-team/TOOLS.md](./purple-team/TOOLS.md).

---

## Environnement de Test (Docker)

Un environnement de test isolé est essentiel pour la **Purple Team** afin de réaliser des exercices d'émulation d'adversaire en toute sécurité. Le répertoire `docker-env/` contient les fichiers nécessaires pour mettre en place un environnement de base.

### Composants de l'Environnement

L'environnement est orchestré par `docker-compose` et comprend :
*   **Elasticsearch & Kibana** : Pour la collecte et l'analyse des logs (Blue Team).
*   **Kali Linux** : Un conteneur pour exécuter les outils d'attaque (Red Team).
*   **DVWA (Damn Vulnerable Web Application)** : Une cible web vulnérable pour les tests.

### Installation et Utilisation

#### Prérequis
*   Docker
*   Docker Compose

#### 1. Cloner le dépôt
```bash
git clone https://github.com/votre-utilisateur/cyber-tools-repo.git
cd cyber-tools-repo
```

#### 2. Démarrer l'environnement de test
```bash
cd docker-env
docker-compose up -d
```

#### 3. Accéder aux Services
*   **Kibana (Blue Team)** : `http://localhost:5601`
*   **DVWA (Cible)** : `http://localhost:8080`
*   **Kali Linux (Red Team)** : `docker exec -it kali-red-team /bin/bash`

Consultez le fichier [docker-env/README.md](./docker-env/README.md) pour plus de détails sur la configuration et l'utilisation.

---

## Contribution

Vos contributions sont les bienvenues ! N'hésitez pas à soumettre des *pull requests* pour ajouter de nouveaux outils, améliorer la documentation ou proposer des scénarios Docker plus complexes.
