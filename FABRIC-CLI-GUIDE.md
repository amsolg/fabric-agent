# Guide Complet du Microsoft Fabric CLI (fab)

## Vue d'ensemble

Le Microsoft Fabric CLI (`fab`) est une interface en ligne de commande officielle permettant d'explorer, automatiser et scripter votre environnement Microsoft Fabric directement depuis le terminal. Il utilise une métaphore de système de fichiers familière avec des commandes comme `ls`, `cd`, `mkdir`, `cp`, `rm`.

**Statut** : Generally Available (GA) - Supporté en production avec SLA Microsoft

## Installation

### Prérequis
- Python 3.10, 3.11 ou 3.12
- Compte Microsoft Fabric actif

### Installation via pip
```bash
pip install ms-fabric-cli

# Mise à jour
pip install --upgrade ms-fabric-cli

# Vérification
fab --version
```

## Authentification

### Méthodes supportées

| Méthode | Usage | Commande |
|---------|-------|----------|
| Interactive (Browser) | Usage quotidien | `fab auth login` |
| Service Principal | CI/CD, Automation | `fab auth login -u <client_id> -p <client_secret> --tenant <tenant_id>` |
| Certificat | Sécurité renforcée | `fab auth login --certificate <path>` |
| Managed Identity | Azure VMs, AKS | `fab auth login --identity` |
| Variables d'environnement | Pipelines headless | Via `FABRIC_*` env vars |

### Exemples d'authentification

```bash
# Connexion interactive (ouvre le navigateur)
fab auth login

# Service Principal avec secret
fab auth login -u "app-client-id" -p "app-secret" --tenant "tenant-id"

# Managed Identity (sur Azure)
fab auth login --identity

# Vérifier l'état d'authentification
fab auth status

# Déconnexion
fab auth logout
```

## Structure des Commandes

```
fab [groupe-commandes] [commande] <arguments> [paramètres]
```

Le CLI supporte les styles Unix et Windows pour les commandes de système de fichiers.

---

## Commandes de Navigation (File System)

### `ls` / `dir` - Lister les ressources

```bash
# Lister tous les workspaces
fab ls

# Lister les items dans un workspace
fab ls /MonWorkspace

# Lister les fichiers dans un Lakehouse
fab ls /MonWorkspace/MonLakehouse.Lakehouse/Files

# Lister les tables Delta
fab ls /MonWorkspace/MonLakehouse.Lakehouse/Tables

# Format détaillé
fab ls -l /MonWorkspace
```

### `cd` - Changer de répertoire

```bash
# Naviguer vers un workspace
fab cd /MonWorkspace

# Naviguer vers un Lakehouse
fab cd /MonWorkspace/MonLakehouse.Lakehouse

# Remonter d'un niveau
fab cd ..

# Retour à la racine
fab cd /
```

### `pwd` - Afficher le répertoire courant

```bash
fab pwd
# Output: /MonWorkspace/MonLakehouse.Lakehouse
```

### `exists` - Vérifier l'existence

```bash
# Vérifier si un workspace existe
fab exists /MonWorkspace
# Exit code 0 = existe, 1 = n'existe pas

# Utilisation dans un script
if fab exists /MonWorkspace/MonLakehouse.Lakehouse; then
    echo "Lakehouse existe"
fi
```

---

## Commandes de Gestion des Items

### `mkdir` / `create` - Créer des ressources

```bash
# Créer un workspace
fab mkdir /NouveauWorkspace

# Créer un Lakehouse
fab mkdir /MonWorkspace/MonLakehouse.Lakehouse

# Créer un dossier dans OneLake
fab mkdir /MonWorkspace/MonLakehouse.Lakehouse/Files/bronze

# Créer un Warehouse
fab mkdir /MonWorkspace/MonWarehouse.Warehouse

# Créer un Notebook
fab mkdir /MonWorkspace/MonNotebook.Notebook

# Créer un Pipeline
fab mkdir /MonWorkspace/MonPipeline.DataPipeline

# Créer un Eventhouse
fab mkdir /MonWorkspace/MonEventhouse.Eventhouse
```

### `rm` / `del` - Supprimer des ressources

```bash
# Supprimer un item
fab rm /MonWorkspace/MonLakehouse.Lakehouse

# Supprimer un fichier dans OneLake
fab rm /MonWorkspace/MonLakehouse.Lakehouse/Files/data.csv

# Suppression récursive d'un dossier
fab rm -r /MonWorkspace/MonLakehouse.Lakehouse/Files/temp

# Forcer sans confirmation
fab rm -f /MonWorkspace/OldWorkspace
```

### `cp` / `copy` - Copier des ressources

```bash
# Copier un fichier local vers OneLake
fab cp ./data.csv /MonWorkspace/MonLakehouse.Lakehouse/Files/

# Copier depuis OneLake vers local
fab cp /MonWorkspace/MonLakehouse.Lakehouse/Files/data.csv ./

# Copier un dossier entier
fab cp -r ./data/ /MonWorkspace/MonLakehouse.Lakehouse/Files/bronze/

# Copier un item Fabric
fab cp /Workspace1/MonNotebook.Notebook /Workspace2/
```

### `mv` / `move` - Déplacer des ressources

```bash
# Déplacer/renommer un fichier
fab mv /MonWorkspace/MonLakehouse.Lakehouse/Files/old.csv /MonWorkspace/MonLakehouse.Lakehouse/Files/new.csv

# Déplacer un item entre workspaces
fab mv /Workspace1/MonNotebook.Notebook /Workspace2/
```

### `ln` / `mklink` - Créer des raccourcis (Shortcuts)

```bash
# Créer un raccourci vers ADLS Gen2
fab ln -t adls "https://storageaccount.dfs.core.windows.net/container/path" /MonWorkspace/MonLakehouse.Lakehouse/Files/shortcut

# Créer un raccourci vers Amazon S3
fab ln -t s3 "s3://bucket/path" /MonWorkspace/MonLakehouse.Lakehouse/Files/s3data

# Créer un raccourci OneLake interne
fab ln /Workspace1/Lakehouse1.Lakehouse/Tables/table1 /Workspace2/Lakehouse2.Lakehouse/Tables/linked_table
```

---

## Commandes d'Import/Export

### `export` - Exporter une définition d'item

```bash
# Exporter un Notebook
fab export /MonWorkspace/MonNotebook.Notebook ./notebook-backup/

# Exporter un Pipeline
fab export /MonWorkspace/MonPipeline.DataPipeline ./pipeline-def/

# Exporter un Semantic Model
fab export /MonWorkspace/MonModel.SemanticModel ./model-backup/
```

### `import` - Importer/Créer un item

```bash
# Importer un Notebook depuis fichier .ipynb
fab import ./notebook.ipynb /MonWorkspace/MonNotebook.Notebook

# Importer un Pipeline depuis définition JSON
fab import ./pipeline.json /MonWorkspace/MonPipeline.DataPipeline

# Mettre à jour un item existant
fab import --update ./updated-notebook.ipynb /MonWorkspace/MonNotebook.Notebook
```

---

## Commandes de Propriétés

### `get` - Obtenir les propriétés

```bash
# Obtenir les propriétés d'un workspace
fab get /MonWorkspace

# Obtenir une propriété spécifique
fab get /MonWorkspace --property capacityId

# Obtenir les propriétés d'un Lakehouse (inclut SQL Endpoint)
fab get /MonWorkspace/MonLakehouse.Lakehouse
```

### `set` - Définir les propriétés

```bash
# Renommer un item
fab set /MonWorkspace/MonLakehouse.Lakehouse --displayName "NouveauNom"

# Modifier la description
fab set /MonWorkspace/MonLakehouse.Lakehouse --description "Description mise à jour"
```

---

## Commandes de Gestion des Tables (Lakehouse)

### `table load` - Charger des données dans une table

```bash
# Charger un CSV dans une table Delta
fab table load /MonWorkspace/MonLakehouse.Lakehouse/Tables/ma_table ./data.csv

# Charger un Parquet
fab table load /MonWorkspace/MonLakehouse.Lakehouse/Tables/ma_table ./data.parquet

# Charger avec options
fab table load --mode overwrite /MonWorkspace/MonLakehouse.Lakehouse/Tables/ma_table ./data.csv
```

### `table optimize` - Optimiser une table

```bash
# Appliquer V-Order et compaction
fab table optimize /MonWorkspace/MonLakehouse.Lakehouse/Tables/ma_table

# Vacuum (nettoyage des fichiers obsolètes)
fab table optimize --vacuum /MonWorkspace/MonLakehouse.Lakehouse/Tables/ma_table
```

### `table schema` - Afficher le schéma

```bash
fab table schema /MonWorkspace/MonLakehouse.Lakehouse/Tables/ma_table
```

---

## Commandes de Jobs (Exécution)

### `run` - Exécuter un item

```bash
# Exécuter un Notebook
fab run /MonWorkspace/MonNotebook.Notebook

# Exécuter un Pipeline
fab run /MonWorkspace/MonPipeline.DataPipeline

# Exécuter un Spark Job Definition
fab run /MonWorkspace/MonSparkJob.SparkJobDefinition

# Exécuter avec paramètres
fab run /MonWorkspace/MonNotebook.Notebook --parameters '{"param1": "value1"}'

# Attendre la fin de l'exécution
fab run --wait /MonWorkspace/MonPipeline.DataPipeline
```

### Vérifier le statut d'un job

```bash
# Obtenir le statut
fab job status <job-instance-id>

# Lister les jobs récents
fab job list /MonWorkspace/MonNotebook.Notebook
```

---

## Commandes d'Assignation de Capacité

### `assign` - Assigner à une capacité

```bash
# Assigner un workspace à une capacité
fab assign /MonWorkspace --capacity <capacity-id>
```

### `unassign` - Retirer d'une capacité

```bash
fab unassign /MonWorkspace
```

### `start` / `stop` - Gérer les ressources

```bash
# Démarrer une capacité (via Azure CLI complémentaire)
az fabric capacity resume --name "MaCapacite" --resource-group "MonRG"

# Mettre en pause
az fabric capacity suspend --name "MaCapacite" --resource-group "MonRG"
```

---

## Commandes API Directes

### `api` - Appels REST directs

```bash
# GET - Lister les workspaces
fab api get /v1/workspaces

# GET - Obtenir un item spécifique
fab api get /v1/workspaces/{workspaceId}/lakehouses/{lakehouseId}

# POST - Créer un item
fab api post /v1/workspaces/{workspaceId}/lakehouses --body '{"displayName": "NouveauLakehouse"}'

# DELETE - Supprimer
fab api delete /v1/workspaces/{workspaceId}/items/{itemId}

# PATCH - Mettre à jour
fab api patch /v1/workspaces/{workspaceId}/items/{itemId} --body '{"displayName": "NouveauNom"}'
```

---

## Commandes de Sécurité

### `acl` - Gestion des permissions

```bash
# Lister les permissions d'un workspace
fab acl list /MonWorkspace

# Ajouter un utilisateur
fab acl add /MonWorkspace --principal user@domain.com --role Contributor

# Supprimer une permission
fab acl remove /MonWorkspace --principal user@domain.com
```

### Rôles disponibles
- `Admin` - Contrôle total
- `Member` - Peut créer et modifier
- `Contributor` - Peut modifier
- `Viewer` - Lecture seule

### `label` - Étiquettes de sensibilité

```bash
# Appliquer une étiquette
fab label set /MonWorkspace/MonLakehouse.Lakehouse --label "Confidential"

# Obtenir l'étiquette
fab label get /MonWorkspace/MonLakehouse.Lakehouse
```

---

## Configuration du CLI

### `config` - Gérer la configuration

```bash
# Voir la configuration actuelle
fab config ls

# Définir le workspace par défaut
fab config set default_workspace /MonWorkspace

# Définir le format de sortie
fab config set output_format json

# Définir le timeout
fab config set timeout 300
```

---

## Modes d'Exécution

### Mode Commande (Scripting)
```bash
# Exécution directe
fab ls /MonWorkspace
```

### Mode Interactif (Shell)
```bash
# Lancer le shell interactif
fab

# Dans le shell:
fab> ls
fab> cd /MonWorkspace
fab> pwd
fab> exit
```

---

## Exemples de Scripts d'Automatisation

### Script Bash - Déploiement complet

```bash
#!/bin/bash

# Configuration
WORKSPACE="Demo_Fabric"
LAKEHOUSE="TaxiLakehouse"

# Authentification
fab auth login --identity

# Créer le workspace
fab mkdir /$WORKSPACE

# Créer le Lakehouse
fab mkdir /$WORKSPACE/$LAKEHOUSE.Lakehouse

# Créer la structure de dossiers Bronze/Silver/Gold
fab mkdir /$WORKSPACE/$LAKEHOUSE.Lakehouse/Files/bronze
fab mkdir /$WORKSPACE/$LAKEHOUSE.Lakehouse/Files/silver
fab mkdir /$WORKSPACE/$LAKEHOUSE.Lakehouse/Files/gold

# Créer un raccourci vers les données publiques NYC Taxi
fab ln -t adls "https://azureopendatastorage.blob.core.windows.net/nyctlc/yellow" \
    /$WORKSPACE/$LAKEHOUSE.Lakehouse/Files/bronze/nyc_taxi

# Importer et exécuter un notebook de transformation
fab import ./transform_notebook.ipynb /$WORKSPACE/Transform.Notebook
fab run --wait /$WORKSPACE/Transform.Notebook

echo "Déploiement terminé!"
```

### Script PowerShell - CI/CD

```powershell
# Authentification Service Principal
$env:FABRIC_CLIENT_ID = "xxx"
$env:FABRIC_CLIENT_SECRET = "xxx"
$env:FABRIC_TENANT_ID = "xxx"

fab auth login -u $env:FABRIC_CLIENT_ID -p $env:FABRIC_CLIENT_SECRET --tenant $env:FABRIC_TENANT_ID

# Déployer tous les notebooks d'un dossier
Get-ChildItem ./notebooks/*.ipynb | ForEach-Object {
    $name = $_.BaseName
    fab import $_.FullName /Production/$name.Notebook
    Write-Host "Deployed: $name"
}
```

---

## Codes de Sortie

| Code | Signification |
|------|--------------|
| 0 | Succès |
| 1 | Erreur générale |
| 2 | Erreur d'authentification |
| 3 | Ressource non trouvée |
| 4 | Permission refusée |
| 5 | Erreur de validation |

---

## Aide et Documentation

```bash
# Aide générale
fab --help

# Aide sur une commande
fab ls --help
fab cp --help

# Version
fab --version
```

## Ressources

- [Documentation officielle](https://microsoft.github.io/fabric-cli/)
- [GitHub Repository](https://github.com/microsoft/fabric-cli)
- [Cheat Sheet](https://microsoft.github.io/fabric-cli/cheatsheet.html)
- [Exemples d'usage](https://microsoft.github.io/fabric-cli/examples.html)
