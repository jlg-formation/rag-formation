## Hypothèses issues de tes réponses

**Objectif**

-   Assistant interne + recherche documentaire avancée

**Utilisateurs**

-   IT
-   Support
-   Direction

**Volume**

-   1 000 -- 10 000 documents
-   mises à jour **quotidiennes**

**Fonctionnalités**

-   RAG multi-documents
-   citations des sources
-   analyse + synthèse
-   requêtes sur **documents + base SQL**

**Contraintes**

-   données sensibles / confidentielles
-   secret industriel
-   hébergement **on-premise**

**Architecture**

-   LLM **open source local**
-   embeddings multilingues
-   FR / EN / DE

**Usage**

-   50--200 utilisateurs
-   500--2000 requêtes/jour
-   latence cible **2--5 s**

**Produit**

-   **MVP**

**Budget cible**

-   **\< 50 k€**

------------------------------------------------------------------------

# Architecture RAG recommandée

## 1. Ingestion

Pipeline ingestion :

documents → parsing → chunking → embeddings → vector DB

Sources :

-   PDF
-   Word
-   PowerPoint
-   SQL

Outils possibles :

-   Unstructured
-   Apache Tika
-   LangChain / LlamaIndex

------------------------------------------------------------------------

## 2. Embeddings

Modèles possibles :

-   **bge-m3**
-   **e5-large**
-   **multilingual-e5**

Avantages :

-   multilingue
-   très bonne qualité RAG

------------------------------------------------------------------------

## 3. Base vectorielle

Solutions on-premise adaptées :

-   **Qdrant**
-   Weaviate
-   Milvus

Recommandation MVP :

**Qdrant**

------------------------------------------------------------------------

## 4. LLM

Pour un RAG interne :

bons candidats :

-   **Mistral 7B Instruct**
-   **Mixtral 8x7B**
-   **Llama 3 8B**

Si GPU correct :

**Mixtral 8x7B**

------------------------------------------------------------------------

## 5. Pipeline RAG

Flux :

question utilisateur ↓ authentification ↓ retrieval vector DB ↓
reranking ↓ construction prompt ↓ LLM ↓ réponse + citations

------------------------------------------------------------------------

## 6. Sécurité

À prévoir :

-   authentification (SSO ou LDAP)
-   RBAC
-   logs requêtes
-   logs réponses
-   audit

------------------------------------------------------------------------

## 7. API

Endpoints :

POST /query POST /feedback GET /sources GET /history

------------------------------------------------------------------------

# Infrastructure minimale

Pour ton volume :

### serveur RAG

CPU\
16--32 cores

RAM\
64--128 GB

GPU recommandé :

-   **1 × A100 / L40 / RTX 6000 / RTX 4090**

Stockage

-   1--2 TB SSD

------------------------------------------------------------------------

# Estimation réaliste du projet

## Phase 1 --- cadrage

-   architecture
-   choix outils
-   sécurité

**5 jours**

------------------------------------------------------------------------

## Phase 2 --- ingestion documents

-   parsing
-   chunking
-   pipeline indexation
-   index incremental

**10 jours**

------------------------------------------------------------------------

## Phase 3 --- RAG core

-   embeddings
-   vector DB
-   retrieval
-   prompting
-   citations sources

**12 jours**

------------------------------------------------------------------------

## Phase 4 --- données SQL

-   connecteurs
-   transformation
-   RAG hybride

**6 jours**

------------------------------------------------------------------------

## Phase 5 --- API backend

-   endpoints
-   auth
-   logs

**8 jours**

------------------------------------------------------------------------

## Phase 6 --- sécurité

-   RBAC
-   audit
-   gestion droits documents

**6 jours**

------------------------------------------------------------------------

## Phase 7 --- déploiement

-   docker
-   infra GPU
-   monitoring

**6 jours**

------------------------------------------------------------------------

## Phase 8 --- tests + tuning

-   qualité réponses
-   optimisation retrieval

**7 jours**

------------------------------------------------------------------------

# Total effort

60 jours homme

------------------------------------------------------------------------

# Coût du projet

Tarif typique consultant IA senior :

**800 -- 1000 € / jour**

### estimation

60 j × 900 €

≈ 54 000 €

👉 cohérent avec ton budget **≈ 50 k€**

------------------------------------------------------------------------

# Coût d'exploitation annuel

## maintenance technique

environ

2 jours / mois

soit

24 jours / an\
≈ 21 000 €

------------------------------------------------------------------------

## infrastructure

si GPU interne :

électricité + amortissement

≈ **5--10 k€ / an**

------------------------------------------------------------------------

## coût total exploitation

≈ 25 k€ / an

------------------------------------------------------------------------

# Planning projet réaliste

durée :

3 à 4 mois

phases :

M1 architecture + ingestion\
M2 RAG + API\
M3 sécurité + tuning\
M4 mise en production

------------------------------------------------------------------------

# Point important

Avec ton budget **\< 50 k€**, il faudra :

-   limiter les features
-   éviter UI complexe
-   privilégier **API + intégration intranet**
