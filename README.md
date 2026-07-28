# Coalesce Transform API -- Complete Reference & Toolkit

A practitioner's reference for the Coalesce REST API. Covers every official endpoint, undocumented endpoints discovered through testing, example response objects, a Python client with retry/pagination, and ready-to-run scripts. Written so that someone who has never touched the Coalesce API can extract node metadata, run jobs, analyze join conditions, trace lineage through any pipeline architecture, and migrate subgraphs between workspaces.

Official docs: https://docs.coalesce.io/docs/api

**Machine-readable specs** -- the authoritative request/response schemas, more precise than the Postman collection:

- REST API OpenAPI: https://docs.coalesce.io/api/coalesce-api.json
- Scheduler / Runs OpenAPI: https://docs.coalesce.io/api/bundled/bundled-jobs.json
- Hydrated metadata schemas: https://docs.coalesce.io/api/hydrated_metadata.json
- Catalog GraphQL SDL: https://docs.coalesce.io/graphql/public-schema.graphql
- Index of all of the above plus per-operation pages: https://docs.coalesce.io/llms-api.txt

---

## Table of Contents

1. [Authentication](#1-authentication)
2. [Base URLs by Deployment](#2-base-urls-by-deployment)
3. [Pagination & Query Parameters](#3-pagination--query-parameters)
4. [Official API Endpoints](#4-official-api-endpoints)
   - 4.1 Environments
   - 4.2 Nodes (Environment-Scoped)
   - 4.3 Nodes (Workspace-Scoped)
   - 4.4 Runs (Coalesce API)
   - 4.5 Runs (Scheduler API)
   - 4.6 User Management
   - 4.7 Git Accounts
   - 4.8 Projects
5. [Response Objects -- Example Shapes](#5-response-objects--example-shapes)
6. [Discovered / Undocumented Endpoints](#6-discovered--undocumented-endpoints)
7. [Token Scope & Permissions Matrix](#7-token-scope--permissions-matrix)
8. [Endpoints Confirmed Non-Functional](#8-endpoints-confirmed-non-functional)
9. [Node Metadata Deep Dive](#9-node-metadata-deep-dive)
10. [Python Client Library](#10-python-client-library)
11. [Scripts](#11-scripts)
12. [Production Gotchas & Lessons Learned](#12-production-gotchas--lessons-learned)
13. [Common Use Cases & Recipes](#13-common-use-cases--recipes)

---

## 1. Authentication

Coalesce uses Bearer token authentication. Tokens are generated in the Coalesce UI under the **Deploy tab** by clicking **Generate Access Token**.

**Required headers for every request:**


Authorization: Bearer {access_token}
Accept: application/json
Content-Type: application/json


**Token behavior you need to know:**

- Tokens never expire on their own. They remain valid across all environments and projects.
- Tokens are regenerated after each login, but previously issued tokens stay valid.
- Tokens are revoked when: the user is deleted or disabled in Coalesce, their password changes, their email changes, or MFA is toggled on/off.
- Access tokens work independently of SSO. Disabling a user in your IdP (Okta, Azure AD, etc.) does NOT revoke their Coalesce token. You must also disable them in Coalesce directly.
- SSO users need a new token for each new environment created.

**Security recommendations:**

- Never store API keys in Coalesce Environment variables.
- Pass API keys dynamically during each API or CLI call.
- Store tokens in a secrets manager, never commit to Git.

---

## 2. Base URLs by Deployment

Your base URL depends on which Coalesce deployment your organization uses. This is the URL you log into. If you use SSO, you can prefix with your subdomain: `https://yourcompany.{base_domain}`.

| Geography | Region | Base URL |
|---|---|---|
| Australia | australia-southeast1 | `https://app.australia-southeast1.gcp.coalescesoftware.io` |
| Canada | northamerica-northeast1 | `https://app.northamerica-northeast1.gcp.coalescesoftware.io` |
| Europe | eu-west-2 | `https://app.eu-west-2.aws.coalescesoftware.io` |
| Europe | eu-central-1 (AWS Frankfurt) | `https://app.eu-central-1.aws.coalescesoftware.io` |
| Europe | europe-west-3 | `https://app.eu.coalescesoftware.io` |
| Europe | europe-west-1 | `https://app.europe-west1.gcp.coalescesoftware.io` |
| US | us-east-1 | `https://app.us-east-1.aws.coalescesoftware.io` |
| US | us-east-2 | `https://app.us-east-2.aws.coalescesoftware.io` |
| US | us-west-2 | `https://app.us-west-2.aws.coalescesoftware.io` |
| US | centralus (Azure) | `https://app.centralus.azure.coalescesoftware.io` |
| US | eastus2 (Azure) | `https://app.eastus2.azure.coalescesoftware.io` |
| US | westus2 (Azure) | `https://app.westus2.azure.coalescesoftware.io` |
| US | southcentralus (Azure) | `https://app.southcentralus.azure.coalescesoftware.io` |
| US | us-east4 (GCP Virginia) | `https://app.us-east4.gcp.coalescesoftware.io` |
| US | us-central1 (Primary) | `https://app.coalescesoftware.io` |

**SSO example:** If your company subdomain is "yourcompany" on Europe primary, use `https://yourcompany.app.eu.coalescesoftware.io`.

---

## 3. Pagination & Query Parameters

Coalesce uses cursor-based pagination on list endpoints. The key parameters:

| Parameter | Type | Description |
|---|---|---|
| `limit` | int | Max items per page. 1-500 on environments/nodes (default 100), 0-1000 on `/runs` (default 25), default 50 on `/users`. Use 500 for bulk extraction. |
| `orderBy` | string | Sort field. Required when using `startingFrom`. Only `id` is accepted everywhere except `/runs`, which also allows `runStartTime` and `runEndTime`. |
| `orderByDirection` | string | `asc` or `desc`. `/runs` only. Default `desc`. |
| `startingFrom` | string | Opaque cursor from the `next` field of the previous response. |
| `detail` | boolean | Supported on `/environments`, all four node GETs, and `/runs`. Expands to the full response objects. |

**Pagination flow:**

1. Make initial request with `limit` and `orderBy`.
2. Response includes a `next` cursor. Treat it as opaque and pass it back verbatim -- its type varies by endpoint (string on nodes, number on environments). Some endpoints also return `total`; `/runs` does not.
3. Pass `next` as `startingFrom` in the next request. Keep the same `orderBy`.
4. When `next` is `null`, you have reached the end.

**Paginated response structure:**

json
{
  "data": [ ... ],
  "total": 500,
  "limit": 25,
  "next": "eyJpZCI6IjEyOCJ9",
  "orderBy": "id"
}


**Endpoints that support pagination:**

- `GET /api/v1/environments`
- `GET /api/v1/environments/{environmentID}/nodes`
- `GET /api/v1/workspaces/{workspaceID}/nodes`
- `GET /api/v1/runs`
- `GET /api/v1/users`

---

## 4. Official API Endpoints

### 4.1 Environments

| Method | Endpoint | Description | Success Code |
|---|---|---|---|
| GET | `/api/v1/environments` | List all environments (paginated) | 200 |
| GET | `/api/v1/environments/{environmentID}` | Get a single environment | 200 |
| POST | `/api/v1/environments` | Create environment | 201 |
| PATCH | `/api/v1/environments/{environmentID}` | Update environment | 200 |
| DELETE | `/api/v1/environments/{environmentID}` | Delete environment | 204 |

**List Environments** supports `?detail=false` (default) for a lightweight response or `?detail=true` for full metadata, and `?project={projectID}` to filter to one project's environments.

**Environment object:**

json
{
  "id": "85",
  "name": "Production",
  "status": "Waiting",
  "project": "df725e81-a0d0-4025-8bdb-4332bd0fde53",
  "createdAt": "2024-01-01T00:00:00.000Z",
  "createdBy": {
    "id": "user-uuid",
    "firstName": "Jane",
    "lastName": "Doe"
  }
}


### 4.2 Nodes (Environment-Scoped)

Environment-scoped node endpoints return the materialized Snowflake object metadata -- the actual database, schema, and node type as deployed. They do NOT include join conditions, column-level lineage, source mappings, or any build-time metadata.

| Method | Endpoint | Description | Success Code |
|---|---|---|---|
| GET | `/api/v1/environments/{envID}/nodes` | List all nodes in an environment (paginated) | 200 |
| GET | `/api/v1/environments/{envID}/nodes/{nodeID}` | Get a single environment node | 200 |

**Environment node object:**

json
{
  "id": "00000000-0000-0000-0000-000000000001",
  "name": "STG_EXAMPLE_DAILY",
  "database": "EXAMPLE_DB",
  "schema": "STAGE",
  "nodeType": "36",
  "locationName": "TGT_STAGE"
}


Key fields: `id` (UUID, used to fetch workspace-level detail), `name` (the Snowflake object name), `database`, `schema`, `nodeType` (numeric string or custom ID like `externalDataPackage:::372`), `locationName` (Coalesce storage mapping name).

### 4.3 Nodes (Workspace-Scoped)

Workspace-scoped endpoints return the full build-time metadata including column definitions, join conditions, source mappings, transforms, and test configurations. This is where the real value is for governance, lineage analysis, and automation.

| Method | Endpoint | Description | Success Code |
|---|---|---|---|
| GET | `/api/v1/workspaces/{wsID}/nodes` | List all workspace nodes (paginated) | 200 |
| GET | `/api/v1/workspaces/{wsID}/nodes/{nodeID}` | Get full node metadata | 200 |
| POST | `/api/v1/workspaces/{wsID}/nodes` | Create a new node | 201 |
| PUT | `/api/v1/workspaces/{wsID}/nodes/{nodeID}` | Replace entire node (all fields required) | 200 |
| DELETE | `/api/v1/workspaces/{wsID}/nodes/{nodeID}` | Delete a node | 204 |

All four node GETs (environment and workspace, list and single) support `?detail=true` for full node detail and `?skipParsing=true` to skip parsing node transforms for a much faster response. The two combine: `detail=true&skipParsing=true` returns full detail minus parsed transform data. `skipParsing` is the spec-sanctioned fix for the 504s described in Section 12.

**GET /workspaces/{wsID}/nodes/{nodeID}** -- Full workspace node object:

json
{
  "id": "00000000-0000-0000-0000-000000000002",
  "name": "EXAMPLE_NODE",
  "database": "EXAMPLE_DB",
  "schema": "EXAMPLE_SCHEMA",
  "locationName": "TGT_EXAMPLE",
  "nodeType": "48",
  "description": "",
  "materializationType": "table",
  "overrideSQL": false,
  "isMultisource": false,
  "config": {
    "postSQL": "",
    "preSQL": "",
    "testsEnabled": true
  },
  "metadata": {
    "columns": [ ... ],
    "sourceMapping": [ ... ],
    "cteString": "",
    "appliedNodeTests": [],
    "enabledColumnTestIDs": ["isDistinct"]
  }
}


See [Section 9: Node Metadata Deep Dive](#9-node-metadata-deep-dive) for complete column, sourceMapping, and join structures.

**POST /workspaces/{wsID}/nodes** -- Create Node:

json
{
  "name": "MY_NEW_NODE",
  "nodeType": "36",
  "predecessorNodeIDs": ["uuid-of-upstream-node"]
}


The `nodeType` can be found in the Coalesce UI at Build Settings > Node Types > View, or by listing existing nodes and checking their `nodeType` field. `predecessorNodeIDs` accepts an empty array `[]` if there are no upstream dependencies.

**PUT /workspaces/{wsID}/nodes/{nodeID}** -- Set Node:

This is a full replacement. You must provide ALL fields, not just the ones you want to change. The safest pattern is: GET the node, modify the fields you need, PUT the entire object back.

### 4.4 Runs (Coalesce API)

These are read-only endpoints for querying run history and results.

| Method | Endpoint | Description | Success Code |
|---|---|---|---|
| GET | `/api/v1/runs` | List runs (paginated) | 200 |
| GET | `/api/v1/runs/{runID}` | Get a single run (always full detail) | 200 |
| GET | `/api/v1/runs/{runID}/results` | List run results (node-level outcomes) | 200 |

**Query parameters on List Runs** -- these replace client-side filtering when monitoring one environment or hunting failed runs:

| Parameter | Description |
|---|---|
| `environmentID` | Filter to one or more environments (up to 10 per request) |
| `projectID` | Filter to one or more projects |
| `runType` | `deploy` or `refresh` (up to 10 values) |
| `runStatus` | `canceled`, `completed`, `failed`, `initializing`, `rendering`, `running`, `waitingToRun` (up to 10 values) |
| `detail` | `true` returns full RunInfo objects instead of RunSummary (see Section 5) |
| `orderBy` | `id` (default), `runStartTime`, or `runEndTime` |
| `orderByDirection` | `asc` or `desc` (default `desc`) |
| `limit` | 0-1000, default 25 |

**Useful query:** Get most recent runs sorted newest first:


GET /api/v1/runs?orderBy=runStartTime&orderByDirection=desc&limit=10


### 4.5 Runs (Scheduler API)

These endpoints trigger and control job execution. They use the `/scheduler/` path prefix instead of `/api/v1/`.

| Method | Endpoint | Description | Success Code |
|---|---|---|---|
| POST | `/scheduler/startRun` | Start a new run | 200 |
| GET | `/scheduler/runStatus` | Check status of a specific run | 200 |
| POST | `/scheduler/rerun` | Retry a failed run (re-runs failed nodes only) | 200 |
| POST | `/scheduler/cancelRun` | Stop an active run | 204 |

**Start a Run** -- full body schema (from bundled-jobs.json; only `runDetails.environmentID` and `userCredentials` are required):

json
{
  "runDetails": {
    "environmentID": "39",
    "jobID": "12",
    "includeNodesSelector": "",
    "excludeNodesSelector": "",
    "parallelism": 16,
    "forceIgnoreWorkspaceStatus": false
  },
  "userCredentials": { "snowflakeAuthType": "OAuth" },
  "parameters": {}
}


`jobID` runs a saved Job; the selectors are for ad-hoc runs. `userCredentials` is required and is oneOf Snowflake Basic / KeyPair / OAuth or Databricks Token / OAuth M2M -- the OAuth one-liner above is the shortcut form. The optional `parameters` object fully REPLACES environment defaults; it is not merged. Response: `{"runCounter": <int>}` -- that integer is the same run ID used everywhere else in the API. `/scheduler/rerun` takes `{"runDetails": {"runID": <failed run>}, "userCredentials": {...}}`.

**Check Run Status** takes a `runCounter` query parameter returned from the startRun response. Response shape:

json
{
  "runStatus": "running",
  "runType": "refresh",
  "runLink": "https://app.coalescesoftware.io/runs/1",
  "hasTestFailures": true
}


Terminal states for polling loops: `completed`, `failed`, `canceled`. `runLink` is a ready-made deep link into the Coalesce UI. `hasTestFailures` only appears when true (see Section 12).

### 4.6 User Management

| Method | Endpoint | Description | Success Code |
|---|---|---|---|
| GET | `/api/v1/users` | List all organization users (paginated, default limit 50) | 200 |
| GET | `/api/v2/userRoles` | List all user roles (filters: `?projectID=`, `?environmentID=`) | 200 |
| GET | `/api/v2/userRoles/{userID}` | Get a single user's role | 200 |
| PUT | `/api/v2/userRoles/{userID}/organizationRole` | Set user's organization role | 200 |
| PUT | `/api/v2/userRoles/{userID}/projects/{projectID}` | Set user's project role | 200 |
| DELETE | `/api/v2/userRoles/{userID}/projects/{projectID}` | Delete user's project roles | 204 |
| PUT | `/api/v2/userRoles/{userID}/environments/{environmentID}` | Set user's environment role | 200 |
| DELETE | `/api/v2/userRoles/{userID}/environments/{environmentID}` | Delete environment user roles | 204 |

Role endpoints live under `/api/v2/userRoles` -- the `/api/v1/users/.../roles` paths do not exist in the current spec. Only the user list itself is still v1.

### 4.7 Git Accounts

| Method | Endpoint | Description | Success Code |
|---|---|---|---|
| GET | `/api/v1/gitAccounts` | List org Git accounts | 200 |
| GET | `/api/v1/gitAccounts/{accountID}` | Get a Git account | 200 |
| POST | `/api/v1/gitAccounts` | Create Git account | 201 |
| PATCH | `/api/v1/gitAccounts/{accountID}` | Update a Git account | 200 |
| DELETE | `/api/v1/gitAccounts/{accountID}` | Delete Git account | 204 |

**Project Git Accounts** -- per-user Git credentials scoped to a project:

| Method | Endpoint | Description | Success Code |
|---|---|---|---|
| GET | `/api/v1/projects/{projectID}/gitAccounts` | List project Git accounts | 200 |
| GET | `/api/v1/projects/{projectID}/gitAccounts/{userID}` | Get project Git account | 200 |
| PUT | `/api/v1/projects/{projectID}/gitAccounts/{userID}` | Set project Git account | 204 |
| DELETE | `/api/v1/projects/{projectID}/gitAccounts/{userID}` | Remove project Git account | 204 |

### 4.8 Projects

| Method | Endpoint | Description | Success Code |
|---|---|---|---|
| GET | `/api/v1/projects` | List projects in organization | 200 |
| GET | `/api/v1/projects/{projectID}` | Get a project | 200 |
| POST | `/api/v1/projects` | Create project | 201 |
| PATCH | `/api/v1/projects/{projectID}` | Update a project | 200 |
| DELETE | `/api/v1/projects/{projectID}` | Delete project | 204 |

**List Projects** takes `?includeWorkspaces=true` (nests a `workspaces[]` array with each workspace's `id`, `name`, and `status`) and `?includeJobs=true` (nests `jobs[]` -- see the Job object in Section 5). This is the API's only workspace and Job discovery mechanism: there is no `/workspaces` or `/jobs` list endpoint (see Sections 8 and 12).

### HTTP Response Codes (All Endpoints)

| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Created (POST endpoints) |
| 204 | Success, no body (DELETEs, cancelRun, Set Project Git Account) |
| 400 | Invalid request |
| 401 | Unauthorized -- token missing or invalid |
| 403 | Forbidden -- token lacks required scope |
| 404 | Resource not found OR wrong token scope (see Section 7) |
| 405 | Method not allowed (e.g., GET on a POST-only endpoint) |
| 500 | Internal server error |
| 502 | Upstream error |
| 503 | Service unavailable |
| 504 | Gateway timeout -- common with large environments (see Section 12) |

---

## 5. Response Objects -- Example Shapes

These show the shape of API responses. Names and IDs are illustrative only.

### Environment Node (Lightweight)

Returned by `GET /api/v1/environments/{envID}/nodes`. Contains only the deployed state.

json
{
  "id": "00000000-0000-0000-0000-000000000001",
  "name": "STG_EXAMPLE_DAILY",
  "database": "EXAMPLE_DB",
  "schema": "STAGE",
  "nodeType": "36",
  "locationName": "TGT_STAGE"
}


### Workspace Node -- Hub (Data Vault Example)

json
{
  "id": "00000000-0000-0000-0000-000000000002",
  "name": "H_EXAMPLE_ENTITY",
  "database": "EXAMPLE_DB",
  "schema": "RAWVAULT",
  "locationName": "TGT_RAWVAULT",
  "nodeType": "48",
  "materializationType": "table",
  "overrideSQL": false,
  "isMultisource": false,
  "config": {
    "postSQL": "",
    "preSQL": "",
    "testsEnabled": true
  },
  "metadata": {
    "columns": [
      {
        "name": "HK_H_EXAMPLE_ENTITY",
        "columnID": "00000000-0000-0000-0000-00000000000a",
        "dataType": "CHAR(32)",
        "description": "",
        "nullable": false,
        "sources": [
          {
            "transform": "",
            "columnReferences": [
              {
                "nodeID": "00000000-0000-0000-0000-00000000000b",
                "columnID": "00000000-0000-0000-0000-00000000000c"
              }
            ]
          }
        ],
        "config": { "isHubHash": true },
        "appliedColumnTests": { "isDistinct": true }
      }
    ],
    "sourceMapping": [
      {
        "aliases": {},
        "customSQL": { "customSQL": "" },
        "dependencies": [
          {
            "locationName": "TGT_STAGE",
            "nodeName": "STAGE_EXAMPLE_ENTITY"
          }
        ],
        "join": {
          "joinCondition": "FROM {{ ref('TGT_STAGE', 'STAGE_EXAMPLE_ENTITY') }} \"STAGE_EXAMPLE_ENTITY\""
        },
        "name": "H_EXAMPLE_ENTITY",
        "noLinkRefs": []
      }
    ],
    "cteString": "",
    "appliedNodeTests": [],
    "enabledColumnTestIDs": ["isDistinct"]
  }
}


### Workspace Node -- Fact Table (Business Views Example)

Fact tables in business-view layers often have complex multi-source joins. This is where dedup logic, business rules, and cross-layer references live.

json
{
  "id": "00000000-0000-0000-0000-000000000003",
  "name": "FACT_EXAMPLE",
  "database": "EXAMPLE_DB",
  "schema": "BIZVIEWS",
  "locationName": "TGT_BIZVIEWS",
  "nodeType": "...",
  "materializationType": "table",
  "isMultisource": false,
  "metadata": {
    "sourceMapping": [
      {
        "dependencies": [
          { "locationName": "TGT_RAWVAULT", "nodeName": "L_EXAMPLE_LINK_1" },
          { "locationName": "TGT_RAWVAULT", "nodeName": "H_EXAMPLE_HUB_1" },
          { "locationName": "TGT_RAWVAULT", "nodeName": "H_EXAMPLE_HUB_2" },
          { "locationName": "TGT_BIZVAULT", "nodeName": "S_EXAMPLE_SAT_CURRENT" },
          { "locationName": "TGT_RAWVAULT", "nodeName": "L_EXAMPLE_LINK_2" }
        ],
        "join": {
          "joinCondition": "FROM {{ ref('TGT_RAWVAULT','L_EXAMPLE_LINK_1') }} ...\nINNER JOIN {{ ref('TGT_RAWVAULT','H_EXAMPLE_HUB_1') }} ...\nINNER JOIN {{ ref('TGT_RAWVAULT','H_EXAMPLE_HUB_2') }} ...\nWHERE S_EXAMPLE_SAT_CURRENT.\"_FIVETRAN_ACTIVE\"=TRUE"
        }
      }
    ]
  }
}


### Workspace Node -- Multisource Dimension

When `isMultisource: true`, the `sourceMapping` array contains multiple entries, each with its own join condition and dependency set. Each entry has a `source_index` starting from 0.

### Run Object -- Summary (Default)

Returned by `GET /api/v1/runs` with `detail` omitted or false.

json
{
  "id": 4213,
  "runType": "refresh",
  "runStatus": "completed",
  "environmentID": "39",
  "runStartTime": "2026-07-23T06:00:11.000Z",
  "runEndTime": "2026-07-23T06:07:03.000Z",
  "reRunID": "4198",
  "runFailureReason": "",
  "hasTestFailures": true
}


Enums: `runType` is `deploy` | `refresh`; `runStatus` is `canceled` | `completed` | `failed` | `initializing` | `rendering` | `running` | `waitingToRun`. There is no duration field -- compute it from `runStartTime`/`runEndTime` (a still-running job has no end time yet). `hasTestFailures` appears only when true (see Section 12). The summary object carries no job reference and no name.

### Run Object -- Full Detail (RunInfo)

Returned by `GET /api/v1/runs/{runID}` always, and by `GET /api/v1/runs?detail=true`. Adds `runDetails`, whose shape depends on `runType`. Refresh run:

json
{
  "id": 4213,
  "runType": "refresh",
  "runStatus": "completed",
  "runStartTime": "2026-07-23T06:00:11.000Z",
  "runEndTime": "2026-07-23T06:07:03.000Z",
  "runDetails": {
    "environmentID": "39",
    "jobID": 12,
    "refreshDescription": "Nightly Vault Load",
    "includeNodesSelector": "",
    "excludeNodesSelector": "",
    "parallelism": 16,
    "nodesInRun": 148
  },
  "runTimeParameters": {},
  "userID": "user-uuid",
  "version": 3
}


`refreshDescription` IS the Job name, despite what the field is called. It is the only place a run's human-readable name appears. Ad-hoc runs (started with selectors and no `jobID`) may carry neither `jobID` nor `refreshDescription`, so display code needs a fallback. A deploy run's `runDetails` has no job reference at all -- it carries `deployCommit` and `deployCommitMessage` instead; use the commit message as the display label. Also note: on full-detail objects the environment ID lives INSIDE `runDetails`; top-level `environmentID` is a summary-object field.

### Job Object

Jobs are nested resources -- there is no `/jobs` endpoint. Fetch them via `GET /api/v1/projects?includeWorkspaces=true&includeJobs=true`; they appear at `project.jobs[]` and `project.workspaces[].jobs[]`.

json
{
  "id": "12",
  "name": "Nightly Vault Load",
  "includeSelector": "example-selector",
  "excludeSelector": "",
  "createdAt": "2026-01-01T00:00:00.000Z",
  "updatedAt": "2026-01-01T00:00:00.000Z"
}


Join key warning: `Job.id` is a string but `RefreshRunDetails.jobID` is an integer. Normalize with `str()` before joining (see Section 12).

### Subgraph Object (Undocumented)

json
{
  "id": "2",
  "name": "EXAMPLE_SUBGRAPH",
  "steps": ["node-uuid-1", "node-uuid-2", "..."],
  "version": 1,
  "createdAt": "...",
  "updatedAt": "..."
}


The `steps` array contains node IDs that belong to the subgraph. These can be fetched individually via the workspace node endpoint.

---

## 6. Discovered / Undocumented Endpoints

These endpoints are not in Coalesce's official API documentation but were discovered through testing and confirmed functional. They may change or break without notice. Re-verified against the official OpenAPI specs in July 2026: still undocumented -- the only official mention of subgraphs is as a `WriteInfo.entityType` enum value inside run details, which corroborates the entity without documenting any endpoint.

### Workspace Subgraphs

| Method | Endpoint | Description | Status |
|---|---|---|---|
| GET | `/api/v1/workspaces/{wsID}/subgraphs/{subgraphID}` | Get a single subgraph definition | Works |
| GET | `/api/v1/workspaces/{wsID}/subgraphs` | List all subgraphs in a workspace | **405 Method Not Allowed** |

The individual subgraph fetch works and returns the subgraph name, node list (`steps`), and version metadata. However, there is no way to list all subgraphs in a workspace via the API -- the list endpoint returns 405. You must know the subgraph ID in advance (from the Coalesce UI or by iterating through sequential numeric IDs).

**Workaround for listing subgraphs:** Iterate through numeric IDs (1, 2, 3, ...) and catch 404s. Subgraph IDs in older workspaces are sequential integers; newer workspaces may use UUIDs. Tested in production environments up to several dozen subgraphs per workspace.

---

## 7. Token Scope & Permissions Matrix

Coalesce tokens are scoped. A token generated in one context may not work for all endpoints. This matrix was built from real testing -- not documentation.

| Capability | Environment Token | Workspace Token |
|---|---|---|
| List environments | Yes | Yes |
| Get single environment | Yes | Yes |
| List environment nodes | Yes | Yes |
| Get single environment node | Yes | Yes |
| List workspace nodes | **No (404)** | Yes |
| Get single workspace node (full metadata) | **No (404)** | Yes |
| Create workspace node | **No** | Yes |
| Set (update) workspace node | **No** | Yes |
| Delete workspace node | **No** | Yes |
| Get subgraph (undocumented) | **No (405)** | Yes (individual only) |
| Start a run | Yes | Yes |
| Check run status | Yes | Yes |
| List runs | Yes | Yes |

**Critical distinction:** When you get a 404 on a workspace endpoint, it does NOT mean the endpoint doesn't exist. It means your token lacks workspace scope. The endpoint `GET /api/v1/workspaces/{wsID}/nodes` is a real, documented, paginated endpoint -- it just requires a workspace-scoped token.

**How to tell which token you have:** If `GET /api/v1/environments` works but `GET /api/v1/workspaces/{wsID}/nodes` returns 404, you have an environment-scoped token. Go to the Coalesce UI, navigate into the workspace, and generate a new token from the Deploy tab while inside that workspace context.

---

## 8. Endpoints Confirmed Non-Functional

These endpoints were tested and confirmed to NOT work. Some are logical guesses at undocumented endpoints; others are stale references from community posts.

| Method | Endpoint | Response | Notes |
|---|---|---|---|
| GET | `/api/v1/workspaces` | 404 | No dedicated workspace list endpoint exists -- but workspaces ARE discoverable via `GET /api/v1/projects?includeWorkspaces=true`, which nests a `workspaces[]` array (id, name, status) in each project. |
| GET | `/api/v1/orgs/workspaces` | 404 | Not a valid path. |
| GET | `/scheduler/workspaces` | 404 | Not a valid path. |
| GET | `/api/v1/workspaces/{id}/subgraphs` | 405 | GET not allowed. Individual subgraph fetch works (see Section 6). |

**How to find your workspace ID:** In the Coalesce UI, navigate to the workspace. The workspace ID is in the URL: `https://yourorg.app.coalescesoftware.io/workspace/{workspaceID}/...`. You can also find it in environment API responses that reference the workspace.

---

## 9. Node Metadata Deep Dive

The workspace node response is the most important object in the API for governance, lineage, and automation work. Here is a detailed breakdown of every significant field.

### Top-Level Fields

| Field | Type | Description |
|---|---|---|
| `id` | string (UUID) | Unique node identifier. Same across environment and workspace contexts. |
| `name` | string | Snowflake object name (e.g., a hub, dimension, or fact table name). |
| `database` | string | Target Snowflake database. |
| `schema` | string | Target Snowflake schema (varies by architecture: STAGE, RAWVAULT, BIZVAULT, BIZVIEWS, MARTS, etc.). |
| `locationName` | string | Coalesce storage mapping name (e.g., `TGT_RAWVAULT`, `TGT_BIZVIEWS`). |
| `nodeType` | string | Numeric string or custom ID. Standard types include Stage, Hub, Link, Satellite, Dimension, Fact, View. |
| `materializationType` | string | `table` or `view`. |
| `overrideSQL` | boolean | If true, the node uses custom SQL instead of generated SQL. |
| `isMultisource` | boolean | If true, `sourceMapping` has multiple entries with separate joins. |
| `description` | string | User-entered node description. |

### config Object

json
{
  "postSQL": "",
  "preSQL": "",
  "testsEnabled": true,
  "insertStrategy": "INSERT",
  "truncateBefore": true
}


Fields vary by node type. Stage nodes include `insertStrategy` and `truncateBefore`. Some nodes have `selectDistinct`, `groupByAll`, etc.

### metadata.columns Array

Each entry represents one column in the node.

json
{
  "name": "HK_H_EXAMPLE_ENTITY",
  "columnID": "00000000-0000-0000-0000-00000000000a",
  "dataType": "CHAR(32)",
  "description": "",
  "nullable": false,
  "sources": [
    {
      "transform": "",
      "columnReferences": [
        {
          "nodeID": "00000000-0000-0000-0000-00000000000b",
          "columnID": "00000000-0000-0000-0000-00000000000c"
        }
      ]
    }
  ],
  "config": {
    "isHubHash": true
  },
  "appliedColumnTests": {
    "isDistinct": true
  }
}


**Common column config flags (Data Vault patterns):**

| Flag | Meaning |
|---|---|
| `isHubHash` | Hub hash key column |
| `isSystemCreateDate` | System-generated timestamp |
| `isSystemUpdateDate` | System-generated update timestamp |
| `isChangeHash` | Change hash column |
| `isRecordSource` | Record source / DSS column |

**Column-level lineage** is in `sources[].columnReferences[]`. Each reference points to a specific column (`columnID`) in a specific upstream node (`nodeID`). This gives you column-to-column lineage across the entire pipeline. The `transform` field contains any SQL expression applied to the source column.

### metadata.sourceMapping Array

This is where join conditions, upstream dependencies, and dedup logic live.

json
{
  "aliases": {
    "STAGE_EXAMPLE_ENTITY": "00000000-0000-0000-0000-00000000000d"
  },
  "customSQL": {
    "customSQL": ""
  },
  "dependencies": [
    {
      "locationName": "TGT_STAGE",
      "nodeName": "STAGE_EXAMPLE_ENTITY"
    }
  ],
  "join": {
    "joinCondition": "FROM {{ ref('TGT_STAGE', 'STAGE_EXAMPLE_ENTITY') }} \"STAGE_EXAMPLE_ENTITY\""
  },
  "name": "H_EXAMPLE_ENTITY",
  "noLinkRefs": []
}


**Key fields:**

| Field | Description |
|---|---|
| `aliases` | Maps node names to UUIDs. Used internally by Coalesce template rendering. |
| `customSQL.customSQL` | If non-empty, this overrides the generated FROM clause. |
| `dependencies[]` | Array of upstream nodes this source references. Each has a `locationName` (storage mapping) and `nodeName`. |
| `join.joinCondition` | The actual FROM/JOIN clause. Uses `{{ ref('LOCATION', 'NODE') }}` Jinja syntax for cross-node references. This is the raw SQL that Coalesce renders into executable Snowflake SQL. |
| `name` | The source mapping name (usually matches the node name). |
| `noLinkRefs` | Link references for Data Vault hub/link relationships. |

### metadata.cteString

If non-empty, contains CTE (Common Table Expression) SQL that is prepended to the node's generated SQL. Used for complex transformations that need intermediate results.

### metadata.enabledColumnTestIDs

Array of test IDs enabled at the node level. Common values: `isDistinct`, `isNotNull`, `isUnique`.

### The ref() Syntax

Join conditions use Jinja-style references: `{{ ref('LOCATION_NAME', 'NODE_NAME') }}`. At render time, Coalesce resolves these to fully qualified Snowflake object names based on the target environment's storage mappings. For example, `{{ ref('TGT_RAWVAULT', 'H_EXAMPLE_ENTITY') }}` becomes `MY_DB_PROD.RAWVAULT.H_EXAMPLE_ENTITY` in production.

### Parsing Join Conditions for Dedup Analysis

Join conditions can contain dedup logic that is critical for data quality analysis. Patterns to look for:

| Pattern | What It Means |
|---|---|
| `ROW_NUMBER() OVER(PARTITION BY ... ORDER BY ...)` followed by `QUALIFY` | Explicit dedup -- keeps one row per partition |
| `QUALIFY ROW_NUMBER()` | Same as above, Snowflake-specific syntax |
| `NOT EXISTS (SELECT ...)` | Anti-join dedup pattern |
| `GROUP BY` with aggregate functions | Implicit dedup through aggregation |
| `DISTINCT` in SELECT | Simple dedup |

In Data Vault implementations specifically, these patterns primarily appear in BIZVIEWS layer nodes, not in RAWVAULT (where Coalesce's built-in node templates handle dedup internally).

---

## 10. Python Client Library

### lib/config.py

python
"""Shared configuration loader."""
import os
import sys
from dotenv import load_dotenv


def load_config():
    """Load and validate configuration from .env file.

    Returns:
        dict with base_url, access_token, and optional workspace_id
    """
    load_dotenv(verbose=True)

    base_url = os.getenv("COALESCE_BASE_URL", "").rstrip("/")
    access_token = os.getenv("COALESCE_ACCESS_TOKEN", "")
    workspace_id = os.getenv("COALESCE_WORKSPACE_ID", "")

    if not base_url or not access_token:
        missing = []
        if not base_url:
            missing.append("COALESCE_BASE_URL")
        if not access_token:
            missing.append("COALESCE_ACCESS_TOKEN")
        print(f"[ERROR] Missing: {', '.join(missing)}")
        env_path = os.path.join(os.getcwd(), ".env")
        if os.path.exists(env_path):
            print(f"  .env found at: {env_path}")
        else:
            print(f"  NO .env found at: {env_path}")
            print("  Copy .env.example to .env and fill in your credentials")
        sys.exit(1)

    return {
        "base_url": base_url,
        "access_token": access_token,
        "workspace_id": workspace_id,
    }


### lib/client.py

python
"""Coalesce API client with retry and pagination support."""
import time
import logging
import requests

logger = logging.getLogger(__name__)

REQUEST_TIMEOUT = 120  # seconds -- 30s is NOT enough for large environments
MAX_RETRIES = 3
RETRY_DELAY = 5  # seconds, multiplied by attempt number


class CoalesceClient:
    """Coalesce API client with retry and pagination support.

    Usage:
        client = CoalesceClient("https://yourorg.app.coalescesoftware.io", "your_token")
        envs = client.get_environments()
        nodes = client.get_environment_nodes("85")
        ws_node = client.get_workspace_node("272", "node-uuid-here")
    """

    def __init__(self, base_url, access_token):
        self.base_url = base_url.rstrip("/")
        self.headers = {
            "Authorization": f"Bearer {access_token}",
            "Accept": "application/json",
            "Content-Type": "application/json",
        }

    def get(self, path, params=None):
        """GET with retry logic. Returns parsed JSON or None on failure."""
        url = f"{self.base_url}{path}"
        for attempt in range(1, MAX_RETRIES + 1):
            try:
                resp = requests.get(
                    url,
                    headers=self.headers,
                    params=params,
                    timeout=REQUEST_TIMEOUT,
                )
                if resp.status_code == 404:
                    logger.warning(f"404 for {path} -- resource not found or token lacks scope")
                    return None
                if resp.status_code == 405:
                    logger.warning(f"405 for {path} -- method not allowed")
                    return None
                if resp.status_code != 200:
                    logger.warning(f"HTTP {resp.status_code} for {path}: {resp.text[:200]}")
                    return None
                return resp.json()
            except requests.exceptions.Timeout:
                logger.warning(f"Timeout attempt {attempt}/{MAX_RETRIES} for {path}")
                if attempt < MAX_RETRIES:
                    time.sleep(RETRY_DELAY * attempt)
                else:
                    logger.error(f"FAILED after {MAX_RETRIES} attempts: {path}")
                    return None
            except Exception as e:
                logger.error(f"Error on {path}: {e}")
                if attempt < MAX_RETRIES:
                    time.sleep(RETRY_DELAY)
                else:
                    return None

    def post(self, path, json_body=None):
        """POST with retry logic. Returns parsed JSON or None."""
        url = f"{self.base_url}{path}"
        for attempt in range(1, MAX_RETRIES + 1):
            try:
                resp = requests.post(
                    url,
                    headers=self.headers,
                    json=json_body,
                    timeout=REQUEST_TIMEOUT,
                )
                if resp.status_code not in (200, 201):
                    logger.warning(f"HTTP {resp.status_code} for POST {path}: {resp.text[:200]}")
                    if attempt == MAX_RETRIES:
                        return None
                    time.sleep(RETRY_DELAY * attempt)
                    continue
                return resp.json()
            except requests.exceptions.Timeout:
                logger.warning(f"Timeout attempt {attempt}/{MAX_RETRIES} for POST {path}")
                if attempt < MAX_RETRIES:
                    time.sleep(RETRY_DELAY * attempt)
                else:
                    return None
            except Exception as e:
                logger.error(f"Error on POST {path}: {e}")
                if attempt < MAX_RETRIES:
                    time.sleep(RETRY_DELAY)
                else:
                    return None

    def put(self, path, json_body=None):
        """PUT with retry logic. Returns parsed JSON or None."""
        url = f"{self.base_url}{path}"
        for attempt in range(1, MAX_RETRIES + 1):
            try:
                resp = requests.put(
                    url,
                    headers=self.headers,
                    json=json_body,
                    timeout=REQUEST_TIMEOUT,
                )
                if resp.status_code != 200:
                    logger.warning(f"HTTP {resp.status_code} for PUT {path}: {resp.text[:200]}")
                    if attempt == MAX_RETRIES:
                        return None
                    time.sleep(RETRY_DELAY * attempt)
                    continue
                return resp.json()
            except Exception as e:
                logger.error(f"Error on PUT {path}: {e}")
                if attempt < MAX_RETRIES:
                    time.sleep(RETRY_DELAY)
                else:
                    return None

    def delete(self, path):
        """DELETE with retry logic. Returns True on success, False on failure."""
        url = f"{self.base_url}{path}"
        try:
            resp = requests.delete(url, headers=self.headers, timeout=REQUEST_TIMEOUT)
            return resp.status_code in (200, 204)
        except Exception as e:
            logger.error(f"Error on DELETE {path}: {e}")
            return False

    def paginate(self, path, limit=500):
        """Paginate a list endpoint to retrieve all items.

        Works with any endpoint that returns:
        { "data": [...], "next": "cursor_or_null", "total": N }
        """
        all_items = []
        cursor = None
        max_pages = 100  # safety valve

        for page in range(max_pages):
            params = {"limit": limit, "orderBy": "id"}
            if cursor:
                params["startingFrom"] = cursor

            data = self.get(path, params=params)
            if data is None:
                break

            # Handle both wrapped {"data": [...]} and raw [...] responses
            items = data.get("data", data) if isinstance(data, dict) else data
            if not isinstance(items, list) or not items:
                break

            all_items.extend(items)
            cursor = data.get("next") if isinstance(data, dict) else None
            if not cursor:
                break

            logger.info(f"  Page {page + 1}: {len(items)} items (total so far: {len(all_items)})")

        return all_items

    # -------------------------------------------------------------------------
    # Convenience methods
    # -------------------------------------------------------------------------

    def get_environments(self):
        """Get all environments."""
        return self.paginate("/api/v1/environments")

    def get_environment(self, env_id):
        """Get a single environment."""
        return self.get(f"/api/v1/environments/{env_id}")

    def get_environment_nodes(self, env_id):
        """Get all nodes in an environment."""
        return self.paginate(f"/api/v1/environments/{env_id}/nodes")

    def get_environment_node(self, env_id, node_id):
        """Get a single environment node."""
        return self.get(f"/api/v1/environments/{env_id}/nodes/{node_id}")

    def get_workspace_nodes(self, workspace_id):
        """Get all nodes in a workspace (requires workspace-scoped token)."""
        return self.paginate(f"/api/v1/workspaces/{workspace_id}/nodes")

    def get_workspace_node(self, workspace_id, node_id):
        """Get full node metadata (requires workspace-scoped token)."""
        return self.get(f"/api/v1/workspaces/{workspace_id}/nodes/{node_id}")

    def create_workspace_node(self, workspace_id, node_body):
        """Create a new node in a workspace."""
        return self.post(f"/api/v1/workspaces/{workspace_id}/nodes", node_body)

    def set_workspace_node(self, workspace_id, node_id, node_body):
        """Replace a workspace node (full object required)."""
        return self.put(f"/api/v1/workspaces/{workspace_id}/nodes/{node_id}", node_body)

    def delete_workspace_node(self, workspace_id, node_id):
        """Delete a workspace node."""
        return self.delete(f"/api/v1/workspaces/{workspace_id}/nodes/{node_id}")

    def get_subgraph(self, workspace_id, subgraph_id):
        """Get a subgraph definition (UNDOCUMENTED endpoint)."""
        return self.get(f"/api/v1/workspaces/{workspace_id}/subgraphs/{subgraph_id}")

    def discover_subgraphs(self, workspace_id, max_id=100):
        """Brute-force discover subgraphs by iterating IDs (UNDOCUMENTED).

        Tries sequential numeric IDs and UUID-format IDs from known sources.
        Returns list of subgraph objects found.
        """
        found = []
        consecutive_misses = 0
        for sg_id in range(1, max_id + 1):
            result = self.get_subgraph(workspace_id, str(sg_id))
            if result:
                found.append(result)
                consecutive_misses = 0
            else:
                consecutive_misses += 1
                if consecutive_misses > 20:
                    break  # likely past the end
        return found

    def get_runs(self, limit=25, order_by="runStartTime", direction="desc"):
        """Get recent runs."""
        return self.get("/api/v1/runs", params={
            "limit": limit,
            "orderBy": order_by,
            "orderByDirection": direction,
        })

    def get_run(self, run_id):
        """Get a single run."""
        return self.get(f"/api/v1/runs/{run_id}")

    def get_run_results(self, run_id):
        """Get results for a specific run."""
        return self.get(f"/api/v1/runs/{run_id}/results")

    def start_run(self, run_body):
        """Start a new run via the scheduler API."""
        return self.post("/scheduler/startRun", run_body)

    def check_run_status(self, run_counter):
        """Check run status via the scheduler API."""
        return self.get("/scheduler/runStatus", params={"runCounter": run_counter})

    def get_projects(self):
        """List all projects."""
        return self.get("/api/v1/projects")

    def get_users(self):
        """List all organization users."""
        return self.get("/api/v1/users")

    def get_git_accounts(self):
        """List all Git accounts."""
        return self.get("/api/v1/gitAccounts")


---

## 11. Scripts

### .env.example


COALESCE_BASE_URL=https://yourorg.app.coalescesoftware.io
COALESCE_ACCESS_TOKEN=your_token_here
COALESCE_WORKSPACE_ID=optional_workspace_id


### requirements.txt


requests>=2.25.0
python-dotenv>=1.0.0
pandas>=1.5.0


### 01_discover_environments.py

Lists all environments with their metadata.

python
#!/usr/bin/env python3
"""Discover all Coalesce environments and their metadata."""
import sys, os, logging

sys.path.insert(0, os.path.join(os.path.dirname(__file__), ".."))
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)-8s %(message)s")

from lib.config import load_config
from lib.client import CoalesceClient


def main():
    cfg = load_config()
    client = CoalesceClient(cfg["base_url"], cfg["access_token"])

    print("=" * 70)
    print("DISCOVERING ENVIRONMENTS")
    print("=" * 70)

    envs = client.get_environments()
    print(f"\nFound {len(envs)} environments:\n")

    for env in envs:
        print(f"  ID: {env.get('id', '?')}")
        print(f"    Name:    {env.get('name', '?')}")
        print(f"    Status:  {env.get('status', '?')}")
        print(f"    Project: {env.get('project', '?')}")
        print(f"    Created: {env.get('createdAt', '?')}")
        print()


if __name__ == "__main__":
    main()


### 02_discover_nodes_by_environment.py

Pulls all nodes from all environments with retry logic, then breaks down by database.schema, name prefix, and reports failures.

python
#!/usr/bin/env python3
"""Pull all nodes from all environments with breakdown analysis."""
import sys, os, logging

sys.path.insert(0, os.path.join(os.path.dirname(__file__), ".."))
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)-8s %(message)s")

from lib.config import load_config
from lib.client import CoalesceClient


def main():
    cfg = load_config()
    client = CoalesceClient(cfg["base_url"], cfg["access_token"])

    envs = client.get_environments()
    print(f"Found {len(envs)} environments\n")

    all_nodes = []
    failed = []

    for env in envs:
        env_id = str(env.get("id", ""))
        env_name = env.get("name", "?")
        print(f"Fetching: {env_name} (ID: {env_id})...")

        nodes = client.get_environment_nodes(env_id)
        if nodes:
            print(f"  OK: {len(nodes)} nodes")
            for n in nodes:
                n["_source_env"] = env_name
                n["_source_env_id"] = env_id
            all_nodes.extend(nodes)
        else:
            print(f"  FAILED or EMPTY")
            failed.append(env_name)

    print("\n" + "=" * 70)
    print(f"TOTAL NODES: {len(all_nodes)}")
    print(f"FAILED ENVIRONMENTS: {failed if failed else 'none'}")
    print("=" * 70)

    if not all_nodes:
        return

    unique_names = set()
    schema_counts = {}
    prefix_counts = {}

    for n in all_nodes:
        if not isinstance(n, dict):
            continue
        name = n.get("name", "")
        db = n.get("database", "?")
        schema = n.get("schema", "?")
        unique_names.add(name.upper())

        key = f"{db}.{schema}"
        schema_counts[key] = schema_counts.get(key, 0) + 1

        categorized = False
        for prefix in ["DIM_", "FACT_", "VIEW_", "STG_", "STAGE_",
                        "H_", "S_", "L_", "LSAT_", "REF_", "PIT_", "BRG_",
                        "TBL_", "REFS_"]:
            if name.upper().startswith(prefix):
                prefix_counts[prefix] = prefix_counts.get(prefix, 0) + 1
                categorized = True
                break
        if not categorized:
            prefix_counts["OTHER"] = prefix_counts.get("OTHER", 0) + 1

    print(f"\nUnique node names: {len(unique_names)}")
    print(f"\nBY DATABASE.SCHEMA:")
    for key in sorted(schema_counts.keys()):
        print(f"  {key}: {schema_counts[key]}")
    print(f"\nBY NAME PREFIX:")
    for prefix, count in sorted(prefix_counts.items(), key=lambda x: -x[1]):
        print(f"  {prefix:10s}: {count}")

    print(f"\nBY ENVIRONMENT:")
    env_counts = {}
    for n in all_nodes:
        env = n.get("_source_env", "?")
        env_counts[env] = env_counts.get(env, 0) + 1
    for env, count in sorted(env_counts.items(), key=lambda x: -x[1]):
        print(f"  {env}: {count}")


if __name__ == "__main__":
    main()


### 03_extract_workspace_nodes.py

Extracts full metadata for all nodes in a workspace. Requires workspace-scoped token.

python
#!/usr/bin/env python3
"""Extract full node metadata from a workspace."""
import sys, os, json, logging

sys.path.insert(0, os.path.join(os.path.dirname(__file__), ".."))
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)-8s %(message)s")

from lib.config import load_config
from lib.client import CoalesceClient


def main():
    cfg = load_config()
    workspace_id = cfg.get("workspace_id")
    if not workspace_id:
        print("[ERROR] COALESCE_WORKSPACE_ID required in .env for this script")
        sys.exit(1)

    client = CoalesceClient(cfg["base_url"], cfg["access_token"])

    print(f"Fetching all nodes for workspace {workspace_id}...")
    nodes = client.get_workspace_nodes(workspace_id)

    if not nodes:
        print("No nodes returned. Check that your token has workspace scope.")
        print("If you get 404, you likely have an environment-scoped token.")
        return

    print(f"Found {len(nodes)} nodes\n")

    # Save full dump
    output_file = f"workspace_{workspace_id}_nodes.json"
    with open(output_file, "w") as f:
        json.dump(nodes, f, indent=2)
    print(f"Full metadata saved to {output_file}")

    # Summary
    by_schema = {}
    by_type = {}
    multisource_count = 0
    for n in nodes:
        schema = n.get("schema", "?")
        by_schema[schema] = by_schema.get(schema, 0) + 1
        ntype = n.get("nodeType", "?")
        by_type[ntype] = by_type.get(ntype, 0) + 1
        if n.get("isMultisource"):
            multisource_count += 1

    print(f"\nBy Schema:")
    for s, c in sorted(by_schema.items(), key=lambda x: -x[1]):
        print(f"  {s}: {c}")
    print(f"\nMultisource nodes: {multisource_count}")


if __name__ == "__main__":
    main()


### 04_discover_subgraphs.py

Discovers subgraphs in a workspace using brute-force ID iteration (undocumented endpoint).

python
#!/usr/bin/env python3
"""Discover subgraphs in a workspace (UNDOCUMENTED endpoint)."""
import sys, os, logging

sys.path.insert(0, os.path.join(os.path.dirname(__file__), ".."))
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)-8s %(message)s")

from lib.config import load_config
from lib.client import CoalesceClient


def main():
    cfg = load_config()
    workspace_id = cfg.get("workspace_id")
    if not workspace_id:
        print("[ERROR] COALESCE_WORKSPACE_ID required in .env")
        sys.exit(1)

    client = CoalesceClient(cfg["base_url"], cfg["access_token"])

    print(f"Discovering subgraphs in workspace {workspace_id}...")
    print("(Using undocumented endpoint -- iterating sequential IDs)\n")

    subgraphs = client.discover_subgraphs(workspace_id, max_id=100)

    print(f"\nFound {len(subgraphs)} subgraphs:\n")
    for sg in subgraphs:
        sg_id = sg.get("id", "?")
        name = sg.get("name", "?")
        steps = sg.get("steps", [])
        print(f"  ID: {sg_id}")
        print(f"    Name:  {name}")
        print(f"    Nodes: {len(steps)}")
        print()


if __name__ == "__main__":
    main()


### 05_scan_join_conditions.py

Scans all workspace nodes for dedup patterns in join conditions. Outputs CSV for analysis.

python
#!/usr/bin/env python3
"""Scan workspace nodes for dedup patterns in join conditions."""
import sys, os, re, csv, logging
from datetime import datetime

sys.path.insert(0, os.path.join(os.path.dirname(__file__), ".."))
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)-8s %(message)s")

from lib.config import load_config
from lib.client import CoalesceClient

DEDUP_PATTERNS = {
    "ROW_NUMBER": r"ROW_NUMBER\s*\(",
    "QUALIFY": r"\bQUALIFY\b",
    "NOT_EXISTS": r"\bNOT\s+EXISTS\b",
    "DISTINCT": r"\bSELECT\s+DISTINCT\b",
    "GROUP_BY": r"\bGROUP\s+BY\b",
    "RANK": r"\bRANK\s*\(",
    "DENSE_RANK": r"\bDENSE_RANK\s*\(",
}


def scan_node(node, workspace_name, workspace_id):
    """Scan a single node for dedup patterns. Returns list of findings."""
    findings = []
    name = node.get("name", "?")
    node_id = node.get("id", "?")
    schema = node.get("schema", "?")
    node_type = node.get("nodeType", "?")
    is_multi = node.get("isMultisource", False)

    layer = "UNKNOWN"
    if schema in ("STAGE",):
        layer = "STAGE"
    elif schema in ("RAWVAULT",):
        layer = "RAWVAULT"
    elif schema in ("BIZVAULT",):
        layer = "BIZVAULT"
    elif schema in ("BIZVIEWS",):
        layer = "BIZVIEWS"
    elif schema in ("MARTS", "DATASTORE"):
        layer = "MARTS"

    metadata = node.get("metadata", {})
    source_mappings = metadata.get("sourceMapping", [])

    for idx, sm in enumerate(source_mappings):
        join_cond = sm.get("join", {}).get("joinCondition", "")
        source_name = sm.get("name", "?")

        if not join_cond:
            continue

        join_upper = join_cond.upper()

        for dedup_type, pattern in DEDUP_PATTERNS.items():
            matches = re.findall(pattern, join_upper, re.IGNORECASE)
            if matches:
                # Extract context (surrounding text)
                for match_obj in re.finditer(pattern, join_upper, re.IGNORECASE):
                    start = max(0, match_obj.start() - 80)
                    end = min(len(join_cond), match_obj.end() + 80)
                    context = join_cond[start:end].replace("\n", " ").strip()

                    findings.append({
                        "workspace": workspace_name,
                        "workspace_id": workspace_id,
                        "layer": layer,
                        "node_type": node_type,
                        "node_name": name,
                        "node_id": node_id,
                        "is_multisource": is_multi,
                        "source_name": source_name,
                        "source_index": idx,
                        "dedup_type": dedup_type,
                        "match_count": len(matches),
                        "context": context,
                        "join_condition": join_cond,
                    })

    return findings


def main():
    cfg = load_config()
    workspace_id = cfg.get("workspace_id")
    if not workspace_id:
        print("[ERROR] COALESCE_WORKSPACE_ID required")
        sys.exit(1)

    client = CoalesceClient(cfg["base_url"], cfg["access_token"])
    workspace_name = f"workspace_{workspace_id}"

    print(f"Scanning workspace {workspace_id} for dedup patterns...\n")
    nodes = client.get_workspace_nodes(workspace_id)

    if not nodes:
        print("No nodes returned.")
        return

    print(f"Scanning {len(nodes)} nodes...")
    all_findings = []

    for node in nodes:
        findings = scan_node(node, workspace_name, workspace_id)
        all_findings.extend(findings)

    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")

    if all_findings:
        output = f"dedup_scan_{timestamp}.csv"
        with open(output, "w", newline="") as f:
            writer = csv.DictWriter(f, fieldnames=all_findings[0].keys())
            writer.writeheader()
            writer.writerows(all_findings)
        print(f"\nFound {len(all_findings)} dedup patterns")
        print(f"Results saved to {output}")

        # Summary
        by_type = {}
        by_layer = {}
        for finding in all_findings:
            dt = finding["dedup_type"]
            by_type[dt] = by_type.get(dt, 0) + 1
            layer = finding["layer"]
            by_layer[layer] = by_layer.get(layer, 0) + 1

        print(f"\nBy dedup type:")
        for dt, count in sorted(by_type.items(), key=lambda x: -x[1]):
            print(f"  {dt}: {count}")
        print(f"\nBy layer:")
        for layer, count in sorted(by_layer.items(), key=lambda x: -x[1]):
            print(f"  {layer}: {count}")
    else:
        print("\nNo dedup patterns found in join conditions.")


if __name__ == "__main__":
    main()


### 06_dump_all_join_conditions.py

Dumps every join condition from every node in a workspace to CSV for bulk analysis.

python
#!/usr/bin/env python3
"""Dump all join conditions from a workspace for analysis."""
import sys, os, csv, logging
from datetime import datetime

sys.path.insert(0, os.path.join(os.path.dirname(__file__), ".."))
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)-8s %(message)s")

from lib.config import load_config
from lib.client import CoalesceClient


def main():
    cfg = load_config()
    workspace_id = cfg.get("workspace_id")
    if not workspace_id:
        print("[ERROR] COALESCE_WORKSPACE_ID required")
        sys.exit(1)

    client = CoalesceClient(cfg["base_url"], cfg["access_token"])

    print(f"Fetching all nodes from workspace {workspace_id}...")
    nodes = client.get_workspace_nodes(workspace_id)
    if not nodes:
        print("No nodes returned.")
        return

    print(f"Processing {len(nodes)} nodes...")
    rows = []

    for node in nodes:
        metadata = node.get("metadata", {})
        source_mappings = metadata.get("sourceMapping", [])

        for idx, sm in enumerate(source_mappings):
            join_cond = sm.get("join", {}).get("joinCondition", "")
            if not join_cond:
                continue

            rows.append({
                "workspace": f"workspace_{workspace_id}",
                "layer": node.get("schema", "?"),
                "node_type": node.get("nodeType", "?"),
                "node_name": node.get("name", "?"),
                "node_id": node.get("id", "?"),
                "is_multisource": node.get("isMultisource", False),
                "source_name": sm.get("name", "?"),
                "source_index": idx,
                "is_complex": len(join_cond) > 200,
                "join_char_count": len(join_cond),
                "join_condition": join_cond,
            })

    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    output = f"join_conditions_{timestamp}.csv"

    with open(output, "w", newline="") as f:
        writer = csv.DictWriter(f, fieldnames=rows[0].keys())
        writer.writeheader()
        writer.writerows(rows)

    print(f"\nDumped {len(rows)} join conditions to {output}")


if __name__ == "__main__":
    main()


### 07_full_extraction_test.py

End-to-end extraction test: environments, nodes, schema breakdown, workspace metadata sanity check.

python
#!/usr/bin/env python3
"""Full extraction test -- environments, nodes, schema breakdown."""
import sys, os, logging

sys.path.insert(0, os.path.join(os.path.dirname(__file__), ".."))
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)-8s %(message)s")

from lib.config import load_config
from lib.client import CoalesceClient


def main():
    cfg = load_config()
    client = CoalesceClient(cfg["base_url"], cfg["access_token"])

    # Phase 1: Environments
    envs = client.get_environments()
    print(f"Found {len(envs)} environments\n")

    # Phase 2: All nodes across all environments
    all_nodes = []
    failed = []
    for env in envs:
        env_id = str(env.get("id", ""))
        env_name = env.get("name", "?")
        print(f"  Fetching: {env_name}...", end=" ")
        nodes = client.get_environment_nodes(env_id)
        if nodes:
            print(f"{len(nodes)} nodes")
            all_nodes.extend(nodes)
        else:
            print("FAILED")
            failed.append(env_name)

    print(f"\nTotal: {len(all_nodes)} nodes from {len(envs) - len(failed)}/{len(envs)} environments")
    if failed:
        print(f"FAILED: {', '.join(failed)}")

    # Phase 3: Schema distribution
    schema_counts = {}
    for n in all_nodes:
        if isinstance(n, dict):
            schema = n.get("schema", "?")
            schema_counts[schema] = schema_counts.get(schema, 0) + 1

    print(f"\nSchema distribution:")
    for schema, count in sorted(schema_counts.items(), key=lambda x: -x[1]):
        print(f"  {schema}: {count}")

    # Phase 4: Workspace test (if configured)
    workspace_id = cfg.get("workspace_id")
    if workspace_id:
        print(f"\nWorkspace {workspace_id} test:")
        ws_nodes = client.get_workspace_nodes(workspace_id)
        if ws_nodes:
            print(f"  Workspace nodes: {len(ws_nodes)}")
            # Check first node has full metadata
            first = ws_nodes[0]
            has_metadata = "metadata" in first
            has_columns = bool(first.get("metadata", {}).get("columns"))
            print(f"  Has metadata: {has_metadata}")
            print(f"  Has columns: {has_columns}")
        else:
            print("  Failed -- token may lack workspace scope")


if __name__ == "__main__":
    main()


---

## 12. Production Gotchas & Lessons Learned

These were learned the hard way running this client against large production environments.

**1. Timeout kills you silently.** Large environments (500+ nodes) can take 60-120 seconds to respond to the list nodes endpoint. If your HTTP client has a 30-second timeout, the request fails silently and returns no data. You don't get a timeout error from Coalesce -- your HTTP library just gives up. Use 120 seconds minimum with 3 retries and exponential backoff. This single issue can cause partial-data returns that look successful but silently drop entire environments.

**2. 404 does not mean "endpoint doesn't exist."** When you get a 404 on workspace endpoints, it almost always means your token lacks workspace scope. The endpoint is real and documented. Generate a new token from inside the workspace context.

**3. Environment nodes != workspace nodes.** Environment endpoints return deployed-state metadata (name, database, schema, node type). Workspace endpoints return build-time metadata (columns, joins, source mappings, transforms). If you need join conditions or column lineage, you need workspace-scoped access.

**4. There is no dedicated workspace list endpoint -- but discovery works through projects.** `GET /api/v1/workspaces` is a 404. The working path is `GET /api/v1/projects?includeWorkspaces=true`, which nests a `workspaces[]` array (id, name, status) in every project. Add `includeJobs=true` and you get each workspace's Job definitions too -- the only way to list Jobs via the API.

**5. Subgraph list endpoint doesn't work.** `GET /api/v1/workspaces/{id}/subgraphs` returns 405. Individual fetch works but you need to know the ID. Brute-force iterate numeric IDs starting from 1 and catch 404s. Stop after 20 consecutive misses.

**6. PUT replaces the entire object.** The Set Node endpoint is not a PATCH -- it replaces everything. Always GET first, modify what you need, then PUT the full object back. If you forget a field, you'll wipe it.

**7. Token scope is not documented clearly.** The official docs don't explicitly say which token types work with which endpoints. The matrix in Section 7 was built from testing. When in doubt, try the request and check the response code.

**8. Environment node names ARE the correct Snowflake names.** Early theory was that environment nodes returned intermediate/Coalesce names different from the actual Snowflake objects. Wrong. The name returned in the API response matches the deployed Snowflake object. No mapping needed.

**9. RAWVAULT dedup is invisible in join metadata (Data Vault implementations).** If you scan RAWVAULT join conditions looking for ROW_NUMBER or QUALIFY patterns, you won't find them. Coalesce's built-in Hub, Link, and Satellite node type templates handle dedup internally through their template logic, not through user-configurable join metadata. Dedup patterns in join conditions appear primarily in BIZVIEWS-layer nodes (Dimension and Fact nodes).

**10. Pagination cursors are opaque.** The `next` field is a base64-encoded cursor. Don't try to decode or construct them. Just pass them back as `startingFrom` verbatim.

**11. ID types are inconsistent across the API.** A run's `id` is an integer, but `reRunID` is a string. `RefreshRunDetails.jobID` is an integer, but `Job.id` (from `/projects`) is a string. Never assume a numeric-looking ID field is a number -- `str()`-normalize both sides before joining runs to Jobs.

**12. `hasTestFailures` is omitted, not false.** When all tests pass, the field simply isn't present in the response. Use `run.get("hasTestFailures", False)`, never `run["hasTestFailures"]`, and don't read its absence as "tests didn't run."

**13. The spec contradicts itself on `/runs` orderBy.** The request-parameter enum allows `id`, `runStartTime`, and `runEndTime`; the response schema claims "Only `id` allowed." Trust the parameter enum -- `orderBy=runStartTime` works against live deployments.

**14. Corporate TLS interception breaks Python clients.** On networks with HTTPS-inspection proxies (Zscaler, Netskope, etc.), every call fails with `CERTIFICATE_VERIFY_FAILED: self-signed certificate in certificate chain` -- the proxy re-signs traffic with a company root CA that Python's bundled CA list has never heard of. Don't disable verification. Install `truststore` and call `truststore.inject_into_ssl()` at startup so Python trusts the OS certificate store, which already contains the corporate root.

---

## 13. Common Use Cases & Recipes

### Inventory all nodes across all environments

python
cfg = load_config()
client = CoalesceClient(cfg["base_url"], cfg["access_token"])
envs = client.get_environments()
for env in envs:
    nodes = client.get_environment_nodes(env["id"])
    print(f"{env['name']}: {len(nodes) if nodes else 'FAILED'}")


### Extract column-level lineage for a single node

python
node = client.get_workspace_node("WORKSPACE_ID", "node-uuid-here")
for col in node["metadata"]["columns"]:
    for source in col["sources"]:
        for ref in source["columnReferences"]:
            print(f"{col['name']} <- node:{ref['nodeID']} col:{ref['columnID']}")
        if source["transform"]:
            print(f"  transform: {source['transform']}")


### Find all nodes with dedup logic

python
nodes = client.get_workspace_nodes("WORKSPACE_ID")
for node in nodes:
    for sm in node.get("metadata", {}).get("sourceMapping", []):
        join = sm.get("join", {}).get("joinCondition", "")
        if "ROW_NUMBER" in join.upper() or "QUALIFY" in join.upper():
            print(f"DEDUP: {node['name']} in {node['schema']}")


### Trace upstream dependencies for a node

python
node = client.get_workspace_node("WORKSPACE_ID", "target-node-uuid")
for sm in node["metadata"]["sourceMapping"]:
    print(f"Source: {sm['name']}")
    for dep in sm["dependencies"]:
        print(f"  <- {dep['locationName']}.{dep['nodeName']}")


### Migrate nodes between workspaces

python
# 1. Get the source node
source_node = client.get_workspace_node("SOURCE_WORKSPACE_ID", "source-node-id")

# 2. Create in target workspace
new_node = client.create_workspace_node("TARGET_WORKSPACE_ID", {
    "name": source_node["name"],
    "nodeType": source_node["nodeType"],
    "predecessorNodeIDs": [],  # adjust as needed
})

# 3. Copy full metadata
if new_node:
    source_node["id"] = new_node["id"]  # use the new ID
    client.set_workspace_node("TARGET_WORKSPACE_ID", new_node["id"], source_node)


### Monitor recent job runs

python
runs = client.get_runs(limit=10)
if runs and "data" in runs:
    for run in runs["data"]:
        print(f"Run {run['id']}: {run['runStatus']} at {run.get('runStartTime')}")


---

## Repo Structure


coalesce_api_documentation/
|-- README.md              <-- This file
|-- .env.example
|-- .gitignore
|-- requirements.txt
|-- lib/
|   |-- __init__.py
|   |-- client.py          <-- Full API client with retry/pagination
|   |-- config.py          <-- .env loader with validation
|-- scripts/
|   |-- 01_discover_environments.py
|   |-- 02_discover_nodes_by_environment.py
|   |-- 03_extract_workspace_nodes.py
|   |-- 04_discover_subgraphs.py
|   |-- 05_scan_join_conditions.py
|   |-- 06_dump_all_join_conditions.py
|   |-- 07_full_extraction_test.py


---

## .gitignore


.env
__pycache__/
*.pyc
*.json
*.xlsx
*.csv
.venv/
venv/


---

**Official API docs:** https://docs.coalesce.io/docs/api

**Postman collection:** Available from the official docs page
