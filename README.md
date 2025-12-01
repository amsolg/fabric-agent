# Fabric Agent - Microsoft Fabric Automation Knowledge Base

Base de connaissances complète pour automatiser Microsoft Fabric via Claude Code. Ce projet permet à Claude d'interfacer avec Microsoft Fabric en utilisant le CLI et les REST APIs.

## 📋 Contenu

- **[CLAUDE.md](CLAUDE.md)** - Guide principal pour Claude Code avec tests à effectuer
- **[FABRIC-CLI-GUIDE.md](FABRIC-CLI-GUIDE.md)** - Référence complète du Fabric CLI (`fab`)
- **[FABRIC-REST-API-GUIDE.md](FABRIC-REST-API-GUIDE.md)** - Documentation complète des REST APIs
- **[wow.md](wow.md)** - Vision du projet et scénario de démonstration "Architecture Médaillon"

## 🚀 Démarrage Rapide

### Prérequis

```bash
# Python 3.10, 3.11 ou 3.12
python --version

# Installer le Fabric CLI
pip install ms-fabric-cli

# Vérifier l'installation
fab --version
```

### Authentification

```bash
# Connexion interactive
fab auth login

# Vérifier le statut
fab auth status
```

### Premier Test

```bash
# Lister vos workspaces
fab ls

# Créer un workspace de test
fab mkdir /Test_Workspace

# Créer un Lakehouse
fab mkdir /Test_Workspace/MonLakehouse.Lakehouse
```

## 📚 Guides Détaillés

### Fabric CLI

Le [guide CLI](FABRIC-CLI-GUIDE.md) couvre :
- Navigation (ls, cd, pwd)
- Gestion des items (mkdir, rm, mv, cp)
- Shortcuts OneLake
- Exécution de jobs
- Gestion des tables
- Sécurité et permissions

### REST API

Le [guide REST API](FABRIC-REST-API-GUIDE.md) documente :
- Workspaces (CRUD, capacités, rôles)
- Lakehouses et Warehouses
- Notebooks et Spark Jobs
- Data Pipelines
- Semantic Models (Direct Lake)
- Eventhouses et KQL Databases
- Shortcuts OneLake

## 🎯 Cas d'Usage

### 1. Architecture Médaillon Automatisée

```bash
# Créer le workspace
fab mkdir /MedallionDemo

# Créer le Lakehouse
fab mkdir /MedallionDemo/TaxiLakehouse.Lakehouse

# Structure Bronze/Silver/Gold
fab mkdir /MedallionDemo/TaxiLakehouse.Lakehouse/Files/bronze
fab mkdir /MedallionDemo/TaxiLakehouse.Lakehouse/Files/silver
fab mkdir /MedallionDemo/TaxiLakehouse.Lakehouse/Files/gold

# Shortcut vers données publiques
fab ln -t adls "https://azureopendatastorage.blob.core.windows.net/nyctlc/yellow" \
    /MedallionDemo/TaxiLakehouse.Lakehouse/Files/bronze/nyc_taxi
```

### 2. CI/CD avec Service Principal

```python
from azure.identity import ClientSecretCredential
import requests

credential = ClientSecretCredential(
    tenant_id="xxx",
    client_id="xxx",
    client_secret="xxx"
)

token = credential.get_token("https://api.fabric.microsoft.com/.default")
headers = {"Authorization": f"Bearer {token.token}"}

# Déployer un notebook
response = requests.post(
    f"https://api.fabric.microsoft.com/v1/workspaces/{ws_id}/notebooks",
    headers=headers,
    json={"displayName": "ETL_Notebook", "definition": {...}}
)
```

## 🧪 Tests de Validation

Le fichier [CLAUDE.md](CLAUDE.md) contient 11 tests à effectuer pour valider vos capacités :

1. Authentification
2. Lister les workspaces
3. Créer un workspace
4. Créer un Lakehouse
5. Structure de dossiers
6. Shortcut vers données publiques
7. Vérification des données
8. Exécution de Notebook
9. API REST directe
10. Propriétés du Lakehouse
11. Nettoyage

## 🤖 Utilisation avec Claude Code

Ce projet est conçu pour être utilisé par Claude Code. Exemple :

> "Claude, déploie une architecture médaillon pour les données NYC Taxi dans un nouveau workspace appelé TaxiDemo"

Claude peut :
- Créer workspaces et items
- Configurer des shortcuts OneLake
- Importer et exécuter des notebooks
- Créer des pipelines
- Gérer les permissions
- Monitorer les jobs

## ⚠️ Limitations

### Ce que Claude PEUT faire
✅ Créer/modifier/supprimer workspaces et items
✅ Créer des shortcuts vers sources publiques
✅ Exécuter notebooks et pipelines
✅ Gérer les permissions
✅ Créer des semantic models Direct Lake

### Ce que Claude NE PEUT PAS faire
❌ Créer des capacités (nécessite Azure subscription)
❌ Modifier les paramètres du tenant (nécessite admin)
❌ Créer des connexions gateway (preview)
❌ Accéder à des données privées sans credentials

## 📖 Ressources

- [Documentation Fabric CLI](https://microsoft.github.io/fabric-cli/)
- [REST API Reference](https://learn.microsoft.com/en-us/rest/api/fabric/articles/)
- [GitHub - Fabric CLI](https://github.com/microsoft/fabric-cli)
- [API Specifications](https://github.com/microsoft/fabric-rest-api-specs)

## 🤝 Contribution

Ce projet est une base de connaissances vivante. Les contributions sont bienvenues pour :
- Ajouter des exemples
- Corriger des erreurs
- Documenter de nouvelles APIs
- Partager des workflows

## 📝 License

Ce projet est sous licence MIT.

---

**Créé par Claude Code** pour faciliter l'automatisation de Microsoft Fabric.
