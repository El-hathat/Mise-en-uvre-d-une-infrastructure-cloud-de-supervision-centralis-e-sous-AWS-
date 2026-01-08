# Projet de Surveillance Zabbix - Infrastructure Monitoring

Ce projet presente la mise en place d'une solution complete de surveillance d'infrastructure avec **Zabbix**, permettant le monitoring de serveurs Linux et Windows, la visualisation via des cartes reseau, et la configuration d'alertes automatiques.

![Dashboard Zabbix](images/Screenshot%20from%202026-01-03%2004-56-21.png)

## Table des matieres

- [Apercu du projet](#aperçu-du-projet)
- [Prerequis](#prerequis)
- [Architecture](#architecture)
- [Installation](#installation)
- [Configuration](#configuration)
- [Utilisation](#utilisation)
- [Captures d'ecran](#captures-d'ecran)
- [Auteur](#auteur)

---

## Aperçu du projet

Ce projet a ete realise dans le cadre du projet **CyberOps** et vise a mettre en place une solution de surveillance d'infrastructure professionnelle comprenant :

- **Monitoring multi-plateforme** : Surveillance de serveurs Linux et Windows
- **Visualisation reseau** : Creation de cartes topologiques
- **Alertes automatiques** : Configuration de notifications par email
- **Templates personnalises** : Modeles de surveillance adaptes
- **Surveillance de services** : HTTP, HTTPS, processeurs, services Windows

![Architecture Globale](images/Screenshot%20from%202026-01-02%2020-14-51.png)

---

## Prerequis

### Systeme d'exploitation
- Ubuntu 22.04 LTS ou superieur
- Windows Server 2019/2022 (pour les agents Windows)

### Logiciels necessaires
- Docker & Docker Compose
- Docker Desktop (optionnel)
- Navigateur web moderne

### Configuration reseau
- Port 80 (interface web Zabbix)
- Port 10051 (Zabbix Server)
- Port 10050 (Zabbix Agent)
- Acces SMTP pour les alertes email

---

## Architecture

L'architecture Zabbix mise en place comprend les composants suivants :

```
┌─────────────────────────────────────────────────────────────┐
│                     ZABBIX SERVER                            │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   MySQL     │  │   Zabbix    │  │   Web       │         │
│  │  Database   │  │   Server    │  │  Interface  │         │
│  │   :3306     │  │   :10051    │  │    :80      │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└─────────────────────────────────────────────────────────────┘
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  Zabbix Agent   │ │  Zabbix Agent   │ │  Zabbix Agent   │
│    Linux 1      │ │    Linux 2      │ │    Windows      │
│     :10050      │ │     :10050      │ │     :10050      │
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

### Composants Docker

| Service | Image | Port | Description |
|---------|-------|------|-------------|
| MySQL | mysql:8.0 | 3306 | Base de donnees Zabbix |
| Zabbix Server | zabbix/zabbix-server-mysql | 10051 | Moteur de surveillance |
| Zabbix Web | zabbix/zabbix-web-apache-mysql | 80 | Interface web |
| Zabbix Agent | zabbix/zabbix-agent | 10050 | Agent de surveillance |

---

## Installation

### 1. Cloner le projet

```bash
cd /home/elhathat/Desktop/Zabbix_project
```

### 2. Lancer les conteneurs Docker

```bash
docker-compose up -d
```

### 3. Verifier l'etat des services

```bash
docker-compose ps
docker-compose logs
```

### 4. Acceder a l'interface web

Ouvrir votre navigateur et aller sur : `http://localhost`

**Identifiants par defaut :**
- Utilisateur : `Admin`
- Mot de passe : `zabbix`

![Page de connexion](images/Screenshot%20from%202026-01-01%2003-34-48.png)

---

## Configuration

### Ajout d'un hote Linux

1. Aller dans **Configuration > Hotes**
2. Cliquer sur **Creer un hote**
3. Remplir les informations :
   - **Nom de l'hote** : Client-Linux-Elhathat
   - **Groupes** : Linux servers
   - **Interfaces** : 10.0.2.15:10050
4. Attacher le template **Linux by Zabbix Agent**
5. Cliquer sur **Ajouter**

![Ajout d'hote Linux](images/Screenshot%20from%202026-01-02%2020-20-59.png)

### Ajout d'un hote Windows

1. Installer Zabbix Agent sur Windows :
```powershell
# Telecharger l'agent MSI
# Installer avec la configuration suivante :
Server=10.0.2.4
ServerActive=10.0.2.4
Hostname=Client-Windows-Elhathat
```

2. Ajouter l'hote dans Zabbix avec le template **Windows by Zabbix Agent**

### Configuration des alertes email

1. Aller dans **Administration > Medias types**
2. Configurer **Email** :
   - Serveur SMTP : `smtp.gmail.com`
   - Port : `587`
   - Utiliser SSL/TLS : Oui
   - Authentification requise : Oui

3. Creer un media pour l'utilisateur Admin
4. Creer une action dans **Configuration > Actions**

### Creation d'une carte reseau

1. Aller dans **Monitoring > Cartes**
2. Creer une nouvelle carte
3. Ajouter les elements :
   - Icones de serveurs
   - Liens entre elements
   - Indicateurs d'etat

---

## Utilisation

### Surveillance des processeurs

Visualiser l'utilisation des processeurs en temps reel via le tableau de bord.

### Surveillance HTTP

Ajouter une surveillance web pour verifier la disponibilite d'un site :
- Aller dans **Configuration > Web**
- Creer un scenario de surveillance HTTP
- Definir les URLs a surveiller

### Indicateurs cles surveilles

| Metrique | Description |
|----------|-------------|
| CPU Load | Charge processeur |
| Memory Usage | Utilisation de la RAM |
| Disk Space | Espace disque disponible |
| Network Traffic | Trafic reseau |
| Service Status | Etat des services |

---

## Captures d'ecran

### Dashboard principal
![Dashboard](images/Screenshot%20from%202026-01-03%2004-56-21.png)

### Vue d'ensemble des hotes
![Hotes](images/Screenshot%20from%202026-01-02%2020-14-01.png)

### Dernieres donnees
![Dernieres donnees](images/Screenshot%20from%202026-01-02%2020-27-21.png)

### Carte reseau
![Carte reseau](images/Screenshot%20from%202026-01-03%2003-39-53.png)

### Surveillance HTTP
![Surveillance HTTP](images/Screenshot%20from%202026-01-03%2003-43-58.png)

### Probleme detecte
![Probleme](images/Screenshot%20from%202026-01-03%2004-32-30.png)

---

## Auteur

**El-hathat**
- Etudiant CyberOps
- Projet de surveillance d'infrastructure

---

## Documentation supplementaire

Pour plus de details, consulter le rapport complet : `Rapport Projet CyberOps El-hathat .pdf`

---

## Licence

Ce projet est a but educatif dans le cadre du programme CyberOps.
