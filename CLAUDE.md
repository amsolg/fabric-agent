# CLAUDE.md - Guide d'Interaction avec Microsoft Fabric

## Contexte du Projet

Ce projet est une base de connaissances permettant à Claude Code d'interfacer avec Microsoft Fabric. Le tenant Fabric est contrôlé par l'organisation, l'utilisateur peut créer des workspaces qui sont automatiquement provisionnés avec une capacité trial.

## Prérequis pour Claude

### Outils Requis

Pour interagir avec Microsoft Fabric, les outils suivants doivent être installés :

```bash
# Python 3.10, 3.11 ou 3.12
python --version

# Fabric CLI
pip install ms-fabric-cli
fab --version

# Azure CLI (optionnel mais recommandé)
az --version

# Librairies Python pour REST API
pip install azure-identity requests
```

### Authentification

L'utilisateur doit être authentifié avant toute opération :

```bash
# Authentification interactive (ouvre le navigateur)
fab auth login

# Vérifier l'état
fab auth status
```

## Ce que Claude PEUT Faire

### Via Fabric CLI (fab)

| Opération | Commande | Statut |
|-----------|----------|--------|
| Lister les workspaces | `fab ls` | ✅ Disponible |
| Créer un workspace | `fab mkdir /NomWorkspace` | ✅ Disponible |
| Créer un Lakehouse | `fab mkdir /Workspace/MonLakehouse.Lakehouse` | ✅ Disponible |
| Créer des dossiers OneLake | `fab mkdir /Workspace/Lakehouse.Lakehouse/Files/bronze` | ✅ Disponible |
| Copier des fichiers | `fab cp ./local.csv /Workspace/Lakehouse.Lakehouse/Files/` | ✅ Disponible |
| Créer des shortcuts | `fab ln -t adls "url" /Workspace/Lakehouse.Lakehouse/Files/shortcut` | ✅ Disponible |
| Exécuter un Notebook | `fab run /Workspace/MonNotebook.Notebook` | ✅ Disponible |
| Exécuter un Pipeline | `fab run /Workspace/MonPipeline.DataPipeline` | ✅ Disponible |
| Importer un Notebook | `fab import ./notebook.ipynb /Workspace/Nom.Notebook` | ✅ Disponible |
| Exporter un item | `fab export /Workspace/Item.Type ./backup/` | ✅ Disponible |
| Appels API directs | `fab api get /v1/workspaces` | ✅ Disponible |

### Via REST API (Python/requests)

| Opération | Endpoint | Statut |
|-----------|----------|--------|
| CRUD Workspaces | `POST/GET/PATCH/DELETE /v1/workspaces` | ✅ Disponible |
| CRUD Lakehouses | `/v1/workspaces/{id}/lakehouses` | ✅ Disponible |
| CRUD Notebooks | `/v1/workspaces/{id}/notebooks` | ✅ Disponible |
| CRUD Pipelines | `/v1/workspaces/{id}/dataPipelines` | ✅ Disponible |
| CRUD Warehouses | `/v1/workspaces/{id}/warehouses` | ✅ Disponible |
| CRUD Eventhouses | `/v1/workspaces/{id}/eventhouses` | ✅ Disponible |
| CRUD KQL Databases | `/v1/workspaces/{id}/kqlDatabases` | ✅ Disponible |
| Créer Shortcuts | `/v1/workspaces/{id}/items/{id}/shortcuts` | ✅ Disponible |
| Exécuter Jobs | `/v1/workspaces/{id}/items/{id}/jobs/instances` | ✅ Disponible |
| Créer Semantic Models | `/v1/workspaces/{id}/semanticModels` | ✅ Disponible |
| Gestion des rôles | `/v1/workspaces/{id}/roleAssignments` | ✅ Disponible |

## Ce que Claude NE PEUT PAS Faire

### Limitations Techniques

| Limitation | Raison | Alternative |
|------------|--------|-------------|
| Créer des connexions (Gateways) | APIs en preview, nécessite config admin | Utiliser le portail Fabric |
| Modifier les paramètres du tenant | Nécessite rôle Admin tenant | Contacter l'admin |
| Accéder à des données sans shortcut public | Authentification requise | Créer une connexion dans le portail |
| Créer des capacités | Azure subscription requise | Utiliser la capacité trial existante |
| XMLA endpoint direct | Nécessite Power BI Premium/Fabric | Utiliser REST API pour semantic models |

### Limitations Organisationnelles (Tenant Contrôlé)

- **Pas d'accès admin** : Impossible de modifier les politiques du tenant
- **Capacité limitée** : La capacité trial a des limites de compute
- **Rétention des données** : Selon les politiques de l'organisation
- **Partage externe** : Peut être restreint par l'admin

## Tests à Effectuer

Avant d'utiliser ce projet en production, effectuer les tests suivants pour valider les capacités réelles :

### Test 1 : Authentification
```bash
# Tester l'authentification
fab auth login
fab auth status

# Résultat attendu : Authentifié avec le compte utilisateur
```

### Test 2 : Lister les Workspaces
```bash
fab ls

# Résultat attendu : Liste des workspaces accessibles
# Note : Vérifier si des workspaces existants sont visibles
```

### Test 3 : Créer un Workspace
```bash
fab mkdir /Claude_Test_Workspace

# Résultat attendu : Workspace créé avec succès
# Note : Vérifier si la capacité trial est automatiquement assignée
```

### Test 4 : Créer un Lakehouse
```bash
fab mkdir /Claude_Test_Workspace/TestLakehouse.Lakehouse
fab ls /Claude_Test_Workspace

# Résultat attendu : Lakehouse visible dans la liste
```

### Test 5 : Créer une Structure de Dossiers
```bash
fab mkdir /Claude_Test_Workspace/TestLakehouse.Lakehouse/Files/bronze
fab mkdir /Claude_Test_Workspace/TestLakehouse.Lakehouse/Files/silver
fab mkdir /Claude_Test_Workspace/TestLakehouse.Lakehouse/Files/gold
fab ls /Claude_Test_Workspace/TestLakehouse.Lakehouse/Files

# Résultat attendu : Les 3 dossiers sont créés
```

### Test 6 : Créer un Shortcut Public (NYC Taxi Data)
```bash
fab ln -t adls "https://azureopendatastorage.blob.core.windows.net/nyctlc/yellow" \
    /Claude_Test_Workspace/TestLakehouse.Lakehouse/Files/bronze/nyc_taxi

# Résultat attendu : Shortcut créé, données visibles instantanément
# Note : C'est un conteneur public, pas d'auth requise
```

### Test 7 : Vérifier les Données du Shortcut
```bash
fab ls /Claude_Test_Workspace/TestLakehouse.Lakehouse/Files/bronze/nyc_taxi

# Résultat attendu : Fichiers Parquet listés (plusieurs GB de données)
```

### Test 8 : Créer et Exécuter un Notebook Simple
```python
# Créer un fichier test_notebook.ipynb localement puis :
fab import ./test_notebook.ipynb /Claude_Test_Workspace/TestNotebook.Notebook
fab run --wait /Claude_Test_Workspace/TestNotebook.Notebook

# Résultat attendu : Notebook exécuté avec succès
```

### Test 9 : API REST Directe
```bash
fab api get /v1/workspaces

# Résultat attendu : JSON avec la liste des workspaces
```

### Test 10 : Obtenir les Propriétés du Lakehouse
```bash
fab get /Claude_Test_Workspace/TestLakehouse.Lakehouse

# Résultat attendu : Propriétés incluant le SQL Endpoint
```

### Test 11 : Nettoyage
```bash
# Supprimer le workspace de test
fab rm -f /Claude_Test_Workspace

# Résultat attendu : Workspace et tous ses items supprimés
```

## Script de Validation Automatique

Créer un script `validate_capabilities.py` pour exécuter tous les tests :

```python
#!/usr/bin/env python3
"""
Script de validation des capacités Fabric pour Claude Code
Exécuter après installation pour valider l'environnement
"""

import subprocess
import json
import sys

def run_command(cmd, description):
    """Exécute une commande et retourne le résultat"""
    print(f"\n{'='*60}")
    print(f"TEST: {description}")
    print(f"CMD: {cmd}")
    print('='*60)

    result = subprocess.run(cmd, shell=True, capture_output=True, text=True)

    if result.returncode == 0:
        print(f"✅ SUCCÈS")
        print(result.stdout[:500] if result.stdout else "(no output)")
        return True
    else:
        print(f"❌ ÉCHEC (code: {result.returncode})")
        print(result.stderr[:500] if result.stderr else "(no error output)")
        return False

def main():
    tests = [
        ("fab auth status", "Vérifier l'authentification"),
        ("fab ls", "Lister les workspaces"),
        ("fab api get /v1/workspaces", "Appel API REST"),
    ]

    results = []
    for cmd, desc in tests:
        results.append(run_command(cmd, desc))

    print("\n" + "="*60)
    print("RÉSUMÉ")
    print("="*60)
    passed = sum(results)
    total = len(results)
    print(f"Tests réussis: {passed}/{total}")

    if passed == total:
        print("✅ Environnement prêt pour l'automatisation Fabric!")
    else:
        print("⚠️  Certains tests ont échoué. Vérifier l'authentification.")

    return 0 if passed == total else 1

if __name__ == "__main__":
    sys.exit(main())
```

## Workflows Claude Recommandés

### Workflow 1 : Déploiement Architecture Médaillon

Quand l'utilisateur demande de déployer une architecture médaillon :

```
1. Créer le workspace (si nécessaire)
2. Créer le Lakehouse principal
3. Créer la structure bronze/silver/gold dans Files/
4. Créer les shortcuts vers les sources de données
5. Importer et exécuter les notebooks de transformation
6. Créer le semantic model Direct Lake (si demandé)
7. Retourner les URLs des ressources créées
```

### Workflow 2 : Ingestion de Données

```
1. Vérifier/créer le Lakehouse cible
2. Pour données publiques : créer un shortcut
3. Pour données locales : utiliser fab cp
4. Vérifier que les données sont accessibles
5. Optionnel : créer une table Delta si nécessaire
```

### Workflow 3 : Exécution de Transformations

```
1. Vérifier que le notebook existe (sinon l'importer)
2. Lancer l'exécution avec fab run --wait
3. Monitorer le statut jusqu'à completion
4. Reporter le résultat à l'utilisateur
```

## Variables d'Environnement Utiles

```bash
# Pour l'authentification Service Principal (CI/CD)
export FABRIC_CLIENT_ID="your-client-id"
export FABRIC_CLIENT_SECRET="your-client-secret"
export FABRIC_TENANT_ID="your-tenant-id"

# Pour les scripts Python
export FABRIC_WORKSPACE_ID="default-workspace-id"
export FABRIC_LAKEHOUSE_ID="default-lakehouse-id"
```

## Références

- [FABRIC-CLI-GUIDE.md](./FABRIC-CLI-GUIDE.md) - Guide complet du CLI
- [FABRIC-REST-API-GUIDE.md](./FABRIC-REST-API-GUIDE.md) - Guide complet des REST APIs
- [wow.md](./wow.md) - Vision du projet et scénario démonstration

## Notes Importantes

1. **Capacité Trial** : Les workspaces créés utilisent automatiquement la capacité trial. Celle-ci a des limites de compute mais est suffisante pour les démonstrations.

2. **Données Publiques** : Pour les démonstrations, privilégier les jeux de données publics Azure Open Datasets (NYC Taxi, etc.) qui ne nécessitent pas d'authentification.

3. **Sécurité** : Ne jamais stocker de credentials dans le code. Utiliser l'authentification interactive ou les variables d'environnement.

4. **Idempotence** : Vérifier l'existence des ressources avant de les créer pour éviter les erreurs de duplication.

5. **Nettoyage** : Toujours proposer de nettoyer les ressources de test après les démonstrations pour éviter les coûts inutiles.
