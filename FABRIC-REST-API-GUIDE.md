# Guide Complet des REST APIs Microsoft Fabric

## Vue d'ensemble

Les REST APIs Microsoft Fabric permettent d'automatiser toutes les opérations de la plateforme. Elles sont divisées en deux catégories :

- **Core APIs** : Opérations transversales (workspaces, items génériques, jobs)
- **Workload APIs** : Opérations spécifiques à chaque type d'item (Lakehouse, Notebook, etc.)

**Base URL** : `https://api.fabric.microsoft.com/v1/`

## Authentification

### Token Microsoft Entra (Azure AD)

Fabric ne supporte **pas** les API keys ni les SAS tokens. Vous devez utiliser OAuth 2.0 avec Microsoft Entra ID.

### Obtenir un Token

#### Python avec azure-identity
```python
from azure.identity import DefaultAzureCredential, InteractiveBrowserCredential

# Authentification interactive
credential = InteractiveBrowserCredential()

# Ou avec Managed Identity / Service Principal
credential = DefaultAzureCredential()

# Obtenir le token
token = credential.get_token("https://api.fabric.microsoft.com/.default")
headers = {"Authorization": f"Bearer {token.token}"}
```

#### Service Principal
```python
from azure.identity import ClientSecretCredential

credential = ClientSecretCredential(
    tenant_id="your-tenant-id",
    client_id="your-client-id",
    client_secret="your-client-secret"
)
token = credential.get_token("https://api.fabric.microsoft.com/.default")
```

#### Dans un Notebook Fabric (FabricRestClient)
```python
from sempy.fabric import FabricRestClient

client = FabricRestClient()
response = client.get("/v1/workspaces")
```

### Scopes requis
- `Workspace.ReadWrite.All` - Gestion des workspaces
- `Item.ReadWrite.All` - Gestion des items
- `Item.Execute.All` - Exécution des jobs

---

## Core APIs

### Workspaces

#### Lister les Workspaces
```http
GET https://api.fabric.microsoft.com/v1/workspaces
```

```python
import requests

response = requests.get(
    "https://api.fabric.microsoft.com/v1/workspaces",
    headers=headers
)
workspaces = response.json()["value"]
```

#### Créer un Workspace
```http
POST https://api.fabric.microsoft.com/v1/workspaces
Content-Type: application/json

{
    "displayName": "MonNouveauWorkspace",
    "description": "Description du workspace",
    "capacityId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"  // Optionnel
}
```

```python
payload = {
    "displayName": "MonNouveauWorkspace",
    "description": "Créé via API"
}
response = requests.post(
    "https://api.fabric.microsoft.com/v1/workspaces",
    headers=headers,
    json=payload
)
workspace_id = response.json()["id"]
```

#### Obtenir un Workspace
```http
GET https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}
```

#### Mettre à jour un Workspace
```http
PATCH https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}
Content-Type: application/json

{
    "displayName": "NouveauNom",
    "description": "Nouvelle description"
}
```

#### Supprimer un Workspace
```http
DELETE https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}
```

#### Assigner à une Capacité
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/assignToCapacity
Content-Type: application/json

{
    "capacityId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

#### Retirer d'une Capacité
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/unassignFromCapacity
```

---

### Gestion des Rôles (Workspace)

#### Lister les assignations de rôles
```http
GET https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/roleAssignments
```

#### Ajouter une assignation de rôle
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/roleAssignments
Content-Type: application/json

{
    "principal": {
        "id": "user-or-group-id",
        "type": "User"  // User, Group, ServicePrincipal
    },
    "role": "Contributor"  // Admin, Member, Contributor, Viewer
}
```

#### Supprimer une assignation de rôle
```http
DELETE https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/roleAssignments/{roleAssignmentId}
```

---

### Items (Générique)

#### Lister tous les Items d'un Workspace
```http
GET https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items
```

```python
response = requests.get(
    f"https://api.fabric.microsoft.com/v1/workspaces/{workspace_id}/items",
    headers=headers
)
items = response.json()["value"]

# Filtrer par type
lakehouses = [i for i in items if i["type"] == "Lakehouse"]
notebooks = [i for i in items if i["type"] == "Notebook"]
```

#### Types d'Items supportés
- `Lakehouse`
- `Warehouse`
- `Notebook`
- `DataPipeline`
- `SemanticModel`
- `Report`
- `Eventhouse`
- `KQLDatabase`
- `KQLQueryset`
- `SparkJobDefinition`
- `Environment`
- `MLModel`
- `MLExperiment`
- `Dataflow`

#### Obtenir un Item
```http
GET https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{itemId}
```

#### Supprimer un Item
```http
DELETE https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{itemId}
```

#### Mettre à jour un Item
```http
PATCH https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{itemId}
Content-Type: application/json

{
    "displayName": "NouveauNom",
    "description": "Nouvelle description"
}
```

---

### OneLake Shortcuts

#### Créer un Shortcut
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{itemId}/shortcuts
Content-Type: application/json
```

##### Vers Azure Data Lake Storage Gen2
```json
{
    "name": "MonShortcut",
    "path": "Files/bronze",
    "target": {
        "adlsGen2": {
            "location": "https://storageaccount.dfs.core.windows.net/container",
            "subpath": "folder/subfolder",
            "connectionId": "connection-id"  // Si authentification requise
        }
    }
}
```

##### Vers Amazon S3
```json
{
    "name": "S3Data",
    "path": "Files/external",
    "target": {
        "amazonS3": {
            "location": "https://bucket.s3.amazonaws.com",
            "subpath": "path/to/data",
            "connectionId": "s3-connection-id"
        }
    }
}
```

##### Vers Google Cloud Storage
```json
{
    "name": "GCSData",
    "path": "Files/gcs",
    "target": {
        "googleCloudStorage": {
            "location": "https://storage.cloud.google.com/bucket",
            "subpath": "path",
            "connectionId": "gcs-connection-id"
        }
    }
}
```

##### OneLake Interne (autre Lakehouse)
```json
{
    "name": "LinkedTable",
    "path": "Tables",
    "target": {
        "oneLake": {
            "workspaceId": "source-workspace-id",
            "itemId": "source-lakehouse-id",
            "path": "Tables/source_table"
        }
    }
}
```

#### Création en Masse (Bulk)
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{itemId}/shortcuts/bulk
Content-Type: application/json

{
    "shortcuts": [
        { "name": "shortcut1", "path": "Files/data1", "target": {...} },
        { "name": "shortcut2", "path": "Files/data2", "target": {...} }
    ]
}
```

#### Lister les Shortcuts
```http
GET https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{itemId}/shortcuts
```

#### Obtenir un Shortcut
```http
GET https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{itemId}/shortcuts/{shortcutPath}
```

#### Supprimer un Shortcut
```http
DELETE https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{itemId}/shortcuts/{shortcutPath}
```
Note: Supprime le shortcut mais PAS les données source.

#### Reset du Cache
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{itemId}/shortcuts/resetCache
```

---

### Jobs (Exécution)

#### Lancer un Job On-Demand
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{itemId}/jobs/instances?jobType={jobType}
Content-Type: application/json

{
    "executionData": {
        // Paramètres optionnels
    }
}
```

**Types de Jobs** :
- `RunNotebook` - Pour les Notebooks
- `Pipeline` - Pour les Data Pipelines
- `sparkjob` - Pour Spark Job Definitions

#### Obtenir le Statut d'un Job
```http
GET https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{itemId}/jobs/instances/{jobInstanceId}
```

**Statuts possibles** :
- `NotStarted`
- `InProgress`
- `Completed`
- `Failed`
- `Cancelled`

#### Annuler un Job
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{itemId}/jobs/instances/{jobInstanceId}/cancel
```

---

## Workload APIs

### Lakehouse

#### Créer un Lakehouse
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/lakehouses
Content-Type: application/json

{
    "displayName": "MonLakehouse",
    "description": "Lakehouse pour analytics"
}
```

```python
response = requests.post(
    f"https://api.fabric.microsoft.com/v1/workspaces/{workspace_id}/lakehouses",
    headers=headers,
    json={"displayName": "MonLakehouse"}
)
lakehouse = response.json()
lakehouse_id = lakehouse["id"]
sql_endpoint = lakehouse["properties"]["sqlEndpointProperties"]
```

#### Lister les Lakehouses
```http
GET https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/lakehouses
```

#### Obtenir un Lakehouse
```http
GET https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/lakehouses/{lakehouseId}
```

La réponse inclut :
- `id` - ID du Lakehouse
- `displayName` - Nom
- `properties.sqlEndpointProperties.connectionString` - Chaîne de connexion SQL
- `properties.sqlEndpointProperties.id` - ID du SQL Endpoint

#### Mettre à jour un Lakehouse
```http
PATCH https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/lakehouses/{lakehouseId}
Content-Type: application/json

{
    "displayName": "NouveauNom"
}
```

#### Supprimer un Lakehouse
```http
DELETE https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/lakehouses/{lakehouseId}
```

#### Maintenance des Tables (Table Maintenance)
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/lakehouses/{lakehouseId}/tables/{tableName}/maintenance
Content-Type: application/json

{
    "operation": "optimize"  // optimize, vacuum
}
```

---

### Warehouse

#### Créer un Warehouse
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/warehouses
Content-Type: application/json

{
    "displayName": "MonWarehouse",
    "description": "Data Warehouse"
}
```

#### Lister les Warehouses
```http
GET https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/warehouses
```

#### Obtenir un Warehouse
```http
GET https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/warehouses/{warehouseId}
```

---

### Notebooks

#### Créer un Notebook
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/notebooks
Content-Type: application/json

{
    "displayName": "MonNotebook",
    "definition": {
        "format": "ipynb",
        "parts": [
            {
                "path": "notebook-content.ipynb",
                "payload": "<base64-encoded-ipynb-content>",
                "payloadType": "InlineBase64"
            }
        ]
    }
}
```

```python
import base64
import json

# Créer le contenu du notebook
notebook_content = {
    "cells": [
        {
            "cell_type": "code",
            "source": ["print('Hello Fabric!')"],
            "metadata": {},
            "outputs": []
        }
    ],
    "metadata": {
        "language_info": {"name": "python"}
    },
    "nbformat": 4,
    "nbformat_minor": 5
}

# Encoder en Base64
encoded = base64.b64encode(
    json.dumps(notebook_content).encode()
).decode()

# Payload API
payload = {
    "displayName": "MonNotebook",
    "definition": {
        "format": "ipynb",
        "parts": [
            {
                "path": "notebook-content.ipynb",
                "payload": encoded,
                "payloadType": "InlineBase64"
            }
        ]
    }
}
```

#### Exécuter un Notebook
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{notebookId}/jobs/instances?jobType=RunNotebook
Content-Type: application/json

{
    "executionData": {
        "parameters": {
            "param1": {"value": "value1", "type": "string"},
            "param2": {"value": 100, "type": "int"}
        },
        "configuration": {
            "spark.executor.memory": "4g",
            "spark.executor.cores": "4"
        }
    }
}
```

```python
# Exécuter et attendre
response = requests.post(
    f"https://api.fabric.microsoft.com/v1/workspaces/{workspace_id}/items/{notebook_id}/jobs/instances?jobType=RunNotebook",
    headers=headers,
    json={}
)

job_instance_id = response.json()["id"]

# Polling du statut
import time
while True:
    status_response = requests.get(
        f"https://api.fabric.microsoft.com/v1/workspaces/{workspace_id}/items/{notebook_id}/jobs/instances/{job_instance_id}",
        headers=headers
    )
    status = status_response.json()["status"]
    if status in ["Completed", "Failed", "Cancelled"]:
        break
    time.sleep(10)
```

#### Obtenir la Définition d'un Notebook
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/notebooks/{notebookId}/getDefinition
```

#### Mettre à jour la Définition
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/notebooks/{notebookId}/updateDefinition
Content-Type: application/json

{
    "definition": {
        "format": "ipynb",
        "parts": [...]
    }
}
```

---

### Data Pipelines

#### Créer un Pipeline
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/dataPipelines
Content-Type: application/json

{
    "displayName": "MonPipeline",
    "definition": {
        "parts": [
            {
                "path": "pipeline-content.json",
                "payload": "<base64-encoded-pipeline-json>",
                "payloadType": "InlineBase64"
            }
        ]
    }
}
```

#### Structure d'un Pipeline (JSON)
```json
{
    "properties": {
        "activities": [
            {
                "name": "ExecuteNotebook",
                "type": "TridentNotebook",
                "typeProperties": {
                    "notebookId": "notebook-guid",
                    "workspaceId": "workspace-guid"
                },
                "dependsOn": []
            },
            {
                "name": "CopyData",
                "type": "Copy",
                "typeProperties": {
                    "source": {...},
                    "sink": {...}
                },
                "dependsOn": [
                    {
                        "activity": "ExecuteNotebook",
                        "dependencyConditions": ["Succeeded"]
                    }
                ]
            }
        ]
    }
}
```

#### Exécuter un Pipeline
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{pipelineId}/jobs/instances?jobType=Pipeline
Content-Type: application/json

{
    "executionData": {
        "parameters": {
            "sourceFolder": "bronze",
            "targetFolder": "silver"
        }
    }
}
```

#### Obtenir les Activity Runs
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/datapipelines/pipelineruns/{jobId}/queryactivityruns
Content-Type: application/json

{
    "lastUpdatedAfter": "2024-01-01T00:00:00Z",
    "lastUpdatedBefore": "2024-12-31T23:59:59Z"
}
```

#### Créer un Schedule
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{pipelineId}/jobs/Pipeline/schedules
Content-Type: application/json

{
    "enabled": true,
    "configuration": {
        "frequency": "Daily",
        "time": "06:00:00",
        "timeZone": "Eastern Standard Time"
    }
}
```

---

### Semantic Models (Power BI)

#### Créer un Semantic Model
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/semanticModels
Content-Type: application/json

{
    "displayName": "MonModel",
    "definition": {
        "parts": [
            {
                "path": "model.bim",
                "payload": "<base64-encoded-tmsl>",
                "payloadType": "InlineBase64"
            },
            {
                "path": "definition.pbism",
                "payload": "<base64-encoded-pbism>",
                "payloadType": "InlineBase64"
            }
        ]
    }
}
```

#### Structure TMSL pour Direct Lake (model.bim)
```json
{
    "name": "MonModel",
    "compatibilityLevel": 1604,
    "model": {
        "culture": "en-US",
        "defaultPowerBIDataSourceVersion": "powerBI_V3",
        "tables": [
            {
                "name": "Sales",
                "columns": [
                    {"name": "Date", "dataType": "dateTime"},
                    {"name": "Amount", "dataType": "decimal"}
                ],
                "partitions": [
                    {
                        "name": "Sales-Partition",
                        "mode": "directLake",
                        "source": {
                            "type": "entity",
                            "entityName": "sales",
                            "schemaName": "dbo",
                            "expressionSource": "DatabaseQuery"
                        }
                    }
                ]
            }
        ],
        "expressions": [
            {
                "name": "DatabaseQuery",
                "kind": "m",
                "expression": "let\n    Source = Sql.Database(\"sql-endpoint-url\", \"lakehouse-name\")\nin\n    Source"
            }
        ]
    }
}
```

#### Obtenir la Définition
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/semanticModels/{semanticModelId}/getDefinition
```

#### Mettre à jour la Définition
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/semanticModels/{semanticModelId}/updateDefinition
Content-Type: application/json

{
    "definition": {
        "parts": [...]
    }
}
```

#### Rafraîchir un Semantic Model
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{semanticModelId}/jobs/instances?jobType=Refresh
```

---

### Eventhouse & KQL

#### Créer un Eventhouse
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/eventhouses
Content-Type: application/json

{
    "displayName": "MonEventhouse"
}
```

```python
response = requests.post(
    f"https://api.fabric.microsoft.com/v1/workspaces/{workspace_id}/eventhouses",
    headers=headers,
    json={"displayName": "MonEventhouse"}
)
eventhouse_id = response.json()["id"]
```

#### Obtenir un Eventhouse (avec Query URI)
```http
GET https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/eventhouses/{eventhouseId}
```

Retourne :
- `properties.queryServiceUri` - URI pour les requêtes KQL
- `properties.ingestionServiceUri` - URI pour l'ingestion

#### Créer une KQL Database
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/kqlDatabases
Content-Type: application/json

{
    "displayName": "MaDatabase",
    "creationPayload": {
        "databaseType": "ReadWrite",
        "parentEventhouseItemId": "eventhouse-id"
    }
}
```

#### Exécuter une Requête KQL
```python
def query_kql(query_uri: str, database: str, query: str, token: str):
    headers = {
        "Authorization": f"Bearer {token}",
        "Content-Type": "application/json"
    }
    body = {
        "db": database,
        "csl": query
    }
    response = requests.post(
        f"{query_uri}/v1/rest/query",
        headers=headers,
        json=body
    )
    return response.json()

# Exemple
result = query_kql(
    query_uri="https://xxx.kusto.fabric.microsoft.com",
    database="MaDatabase",
    query="MyTable | take 10",
    token=token.token
)
```

#### Exécuter une Commande de Management
```python
def mgmt_kql(query_uri: str, database: str, command: str, token: str):
    headers = {
        "Authorization": f"Bearer {token}",
        "Content-Type": "application/json"
    }
    body = {
        "db": database,
        "csl": command
    }
    response = requests.post(
        f"{query_uri}/v1/rest/mgmt",
        headers=headers,
        json=body
    )
    return response.json()

# Créer une table
mgmt_kql(
    query_uri,
    "MaDatabase",
    ".create table Events (Timestamp: datetime, Message: string, Level: int)",
    token
)
```

---

### Spark Job Definitions

#### Créer un Spark Job Definition
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/sparkJobDefinitions
Content-Type: application/json

{
    "displayName": "MonSparkJob",
    "definition": {
        "parts": [
            {
                "path": "SparkJobDefinitionV1.json",
                "payload": "<base64-encoded-definition>",
                "payloadType": "InlineBase64"
            }
        ]
    }
}
```

#### Structure SparkJobDefinitionV1.json
```json
{
    "executableFile": "abfss://..../main.py",
    "defaultLakehouseArtifactId": "lakehouse-id",
    "mainClass": "",
    "additionalLakehouseIds": [],
    "retryPolicy": null,
    "commandLineArguments": "",
    "additionalLibraryUris": [],
    "language": "python",
    "environmentArtifactId": null
}
```

#### Uploader le Fichier Principal
```python
# Upload vers OneLake
upload_url = f"https://onelake.dfs.fabric.microsoft.com/{workspace_id}/{sjd_id}/main.py"
requests.put(
    upload_url,
    headers={
        "Authorization": f"Bearer {token}",
        "x-ms-version": "2021-06-08"
    },
    data=open("main.py", "rb").read()
)
```

#### Exécuter un Spark Job
```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/sparkJobDefinitions/{sparkJobDefinitionId}/jobs/instances?jobType=sparkjob
```

---

## Gestion des Long Running Operations (LRO)

Certaines opérations sont asynchrones et retournent un code `202 Accepted`.

```python
def wait_for_lro(operation_url: str, headers: dict, timeout: int = 300):
    """Attend la fin d'une opération long-running"""
    import time
    start = time.time()

    while time.time() - start < timeout:
        response = requests.get(operation_url, headers=headers)

        if response.status_code == 200:
            return response.json()
        elif response.status_code == 202:
            # Toujours en cours
            retry_after = int(response.headers.get("Retry-After", 5))
            time.sleep(retry_after)
        else:
            raise Exception(f"LRO failed: {response.status_code}")

    raise TimeoutError("Operation timed out")

# Utilisation
response = requests.post(create_url, headers=headers, json=payload)
if response.status_code == 202:
    operation_url = response.headers["Location"]
    result = wait_for_lro(operation_url, headers)
```

---

## Pagination

Les endpoints de liste utilisent la pagination avec continuation tokens.

```python
def list_all_items(workspace_id: str, headers: dict):
    """Liste tous les items avec pagination"""
    items = []
    url = f"https://api.fabric.microsoft.com/v1/workspaces/{workspace_id}/items"

    while url:
        response = requests.get(url, headers=headers)
        data = response.json()
        items.extend(data.get("value", []))
        url = data.get("continuationUri")  # URL de la page suivante

    return items
```

---

## Throttling

Les APIs Fabric ont des limites de rate. Gérez les erreurs 429.

```python
import time

def api_call_with_retry(method, url, headers, **kwargs):
    """Appel API avec retry sur throttling"""
    max_retries = 5

    for attempt in range(max_retries):
        response = method(url, headers=headers, **kwargs)

        if response.status_code == 429:
            retry_after = int(response.headers.get("Retry-After", 60))
            print(f"Throttled. Waiting {retry_after}s...")
            time.sleep(retry_after)
        else:
            return response

    raise Exception("Max retries exceeded")
```

---

## Exemple Complet : Architecture Médaillon

```python
import requests
import base64
import json
import time
from azure.identity import DefaultAzureCredential

class FabricClient:
    def __init__(self):
        self.credential = DefaultAzureCredential()
        self.base_url = "https://api.fabric.microsoft.com/v1"

    def _get_headers(self):
        token = self.credential.get_token("https://api.fabric.microsoft.com/.default")
        return {"Authorization": f"Bearer {token.token}", "Content-Type": "application/json"}

    def create_workspace(self, name: str) -> str:
        response = requests.post(
            f"{self.base_url}/workspaces",
            headers=self._get_headers(),
            json={"displayName": name}
        )
        return response.json()["id"]

    def create_lakehouse(self, workspace_id: str, name: str) -> dict:
        response = requests.post(
            f"{self.base_url}/workspaces/{workspace_id}/lakehouses",
            headers=self._get_headers(),
            json={"displayName": name}
        )
        return response.json()

    def create_shortcut(self, workspace_id: str, lakehouse_id: str,
                        name: str, path: str, target: dict) -> dict:
        response = requests.post(
            f"{self.base_url}/workspaces/{workspace_id}/items/{lakehouse_id}/shortcuts",
            headers=self._get_headers(),
            json={"name": name, "path": path, "target": target}
        )
        return response.json()

    def run_notebook(self, workspace_id: str, notebook_id: str,
                     parameters: dict = None) -> str:
        payload = {}
        if parameters:
            payload["executionData"] = {"parameters": parameters}

        response = requests.post(
            f"{self.base_url}/workspaces/{workspace_id}/items/{notebook_id}/jobs/instances?jobType=RunNotebook",
            headers=self._get_headers(),
            json=payload
        )
        return response.json()["id"]

    def wait_for_job(self, workspace_id: str, item_id: str, job_id: str) -> str:
        while True:
            response = requests.get(
                f"{self.base_url}/workspaces/{workspace_id}/items/{item_id}/jobs/instances/{job_id}",
                headers=self._get_headers()
            )
            status = response.json()["status"]
            if status in ["Completed", "Failed", "Cancelled"]:
                return status
            time.sleep(10)

# Déploiement
client = FabricClient()

# 1. Créer le workspace
workspace_id = client.create_workspace("MedallionDemo")

# 2. Créer le Lakehouse
lakehouse = client.create_lakehouse(workspace_id, "TaxiLakehouse")
lakehouse_id = lakehouse["id"]

# 3. Créer le shortcut vers NYC Taxi Data
client.create_shortcut(
    workspace_id, lakehouse_id,
    name="RawTaxiData",
    path="Files/bronze",
    target={
        "adlsGen2": {
            "location": "https://azureopendatastorage.blob.core.windows.net/nyctlc",
            "subpath": "yellow"
        }
    }
)

print(f"Lakehouse créé: {lakehouse_id}")
print(f"Shortcut créé - données disponibles instantanément!")
```

---

## Ressources

- [Documentation REST API](https://learn.microsoft.com/en-us/rest/api/fabric/articles/)
- [Structure des APIs](https://learn.microsoft.com/en-us/rest/api/fabric/articles/api-structure)
- [GitHub - API Specs](https://github.com/microsoft/fabric-rest-api-specs)
- [SDK .NET](https://www.nuget.org/packages/Microsoft.Fabric.Api/)
- [Semantic Link (Python)](https://learn.microsoft.com/en-us/python/api/semantic-link/)
