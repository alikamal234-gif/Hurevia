# Hurevia AI

> **Ask. Retrieve. Trust.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-RAG-1C3C3C)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20Database-orange)
![Groq](https://img.shields.io/badge/Groq-LLM-F55036)
![Status](https://img.shields.io/badge/Statut-En%20développement-blue)

## Présentation

**Hurevia AI** est un assistant RH intelligent basé sur le **Retrieval-Augmented Generation (RAG)**, conçu pour permettre aux collaborateurs d'Atlas Digital, une entreprise fictive, d'interroger les documents internes en langage naturel.

Contrairement à un LLM utilisé seul, Hurevia AI recherche les passages pertinents dans les documents RH avant de générer une réponse contextualisée et sourcée. Lorsque les informations disponibles sont insuffisantes, l'assistant doit refuser de répondre plutôt que d'inventer une règle.

Ce projet individuel est réalisé dans le cadre de la formation Développement Full Stack & Intelligence Artificielle à YouCode.

## Objectifs

- Automatiser l'accès aux informations RH et réduire les questions répétitives.
- Extraire, nettoyer et découper des documents PDF et Markdown.
- Mettre en place une recherche sémantique avec des embeddings multilingues.
- Construire un pipeline RAG avec citations et mécanismes de refus.
- Exposer le pipeline via une API REST et une interface de chat.
- Mesurer la qualité de la recherche et des réponses générées.

## Fonctionnalités prévues

- Indexation de 8 documents RH : 5 PDF et 3 Markdown.
- Questions en langage naturel sur les congés, le télétravail, les notes de frais, la mutuelle, etc.
- Recherche des 4 passages les plus pertinents dans ChromaDB.
- Génération de réponses en français avec références aux documents et aux pages PDF.
- Double mécanisme de refus : seuil de pertinence et vérification de la suffisance du contexte par le LLM.
- API FastAPI avec validation, injection de dépendances et gestion centralisée des erreurs.
- Interface de chat Gradio avec affichage des sources.
- Évaluation quantitative et tests automatisés.

## Architecture RAG

```mermaid
flowchart TD
    A[Documents RH : PDF et Markdown] --> B[Extraction et nettoyage]
    B --> C[Découpage par section puis par taille]
    C --> D[Embeddings Hugging Face]
    D --> E[(ChromaDB)]
    Q[Question utilisateur] --> F[Embedding de la question]
    F --> G[Recherche sémantique Top 4]
    E --> G
    G --> H{Passages au-dessus du seuil ?}
    H -->|Non| I[Refus sans appel au LLM]
    H -->|Oui| J[Construction du contexte et du prompt]
    J --> K[Groq - LLM]
    K --> L{Contexte suffisant ?}
    L -->|Oui| M[Réponse avec citations]
    L -->|Non| N[Refus sans sources]
```

### Configuration initiale du pipeline

| Paramètre | Valeur initiale |
| --- | --- |
| Modèle d'embeddings | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` |
| Normalisation des embeddings | Activée |
| Limite du modèle d'embeddings | 128 tokens |
| Base vectorielle | ChromaDB |
| Distance | Cosinus |
| Taille des chunks | 500 caractères |
| Chevauchement | 50 caractères |
| Top K | 4 |
| Seuil de pertinence | 0,35 |
| Fournisseur LLM | Groq |
| Modèle LLM | `openai/gpt-oss-20b` |
| Température | 0 |

Ces paramètres sont provisoires et seront ajustés à partir des résultats de l'évaluation.

### Stratégie de refus

Les passages dont le score est inférieur au seuil sont exclus du contexte et des sources. Si aucun passage ne reste, le LLM n'est pas appelé. Si les passages retenus ne permettent pas de répondre, le LLM doit également refuser. Dans les deux cas, aucune source n'est renvoyée et le message attendu est :

> Je ne trouve pas cette information dans les documents RH d'Atlas Digital.

## Technologies

| Technologie | Utilisation |
| --- | --- |
| Python | Langage principal |
| Jupyter Notebook | Exploration et expérimentation |
| pypdf | Extraction du texte PDF |
| LangChain | Documents, découpage et intégration du LLM |
| Hugging Face / Sentence Transformers | Embeddings locaux |
| ChromaDB | Index vectoriel et recherche sémantique |
| Groq / ChatGroq | Génération des réponses |
| FastAPI / Pydantic | API REST et validation |
| Gradio | Interface utilisateur |
| pytest | Tests automatisés |
| Git / GitHub / Jira | Versionnement et gestion du projet |

## Structure prévisionnelle

```text
hurevia-ai/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── ingestion.py
│   ├── index.py
│   ├── indexer.py
│   ├── recherche.py
│   ├── llm.py
│   ├── service.py
│   ├── schemas.py
│   ├── dependencies.py
│   ├── exceptions.py
│   ├── interface.py
│   └── prompts/
│       └── system_prompt.txt
├── data/
│   ├── documents/
│   └── evaluation/
├── notebooks/
│   └── exploration_rag.ipynb
├── evaluation/
│   ├── __init__.py
│   └── evaluer.py
├── tests/
├── chroma_db/                 # Index généré localement
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Installation et utilisation

> Le projet est en cours de développement. Les commandes suivantes décrivent l'utilisation cible ; elles seront vérifiées lorsque les modules et dépendances seront implémentés.

### 1. Cloner le projet

```bash
git clone https://github.com/<utilisateur>/hurevia-ai.git
cd hurevia-ai
```

Remplacer `<utilisateur>` par le propriétaire réel du dépôt.

### 2. Créer un environnement virtuel

```bash
python -m venv venv
```

Windows (PowerShell) :

```powershell
.\venv\Scripts\Activate.ps1
```

Linux / macOS :

```bash
source venv/bin/activate
```

### 3. Installer les dépendances

```bash
python -m pip install -r requirements.txt
```

### 4. Configurer les variables d'environnement

Copier `.env.example` vers `.env` et renseigner la clé personnelle obtenue sur [Groq Console](https://console.groq.com/keys).

Exemple de configuration proposée :

```dotenv
GROQ_API_KEY=
LLM_MODEL=openai/gpt-oss-20b
EMBEDDING_MODEL=sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
CHROMA_DB_PATH=chroma_db
CHUNK_SIZE=500
CHUNK_OVERLAP=50
TOP_K=4
RELEVANCE_THRESHOLD=0.35
```

Ne jamais publier le fichier `.env`. Le modèle d'embeddings est téléchargé au premier lancement puis exécuté localement. La génération des réponses nécessite un accès à l'API Groq.

### 5. Explorer les données

Placer les documents RH et le jeu d'évaluation fournis dans les dossiers correspondants de `data/`.

```bash
jupyter notebook notebooks/exploration_rag.ipynb
```

### 6. Construire l'index vectoriel

```bash
python -m app.indexer
```

Cette commande doit reconstruire l'index dans `chroma_db/` sans créer de doublons.

### 7. Démarrer l'application

```bash
uvicorn app.main:app --reload
```

| Interface | URL locale prévue |
| --- | --- |
| Swagger UI | http://127.0.0.1:8000/docs |
| Chat Gradio | http://127.0.0.1:8000/chat |
| État de santé | http://127.0.0.1:8000/sante |

## API REST

| Méthode | Endpoint | Description |
| --- | --- | --- |
| POST | `/questions` | Envoyer une question de 3 à 500 caractères |
| GET | `/sante` | Vérifier l'index et obtenir le nombre de morceaux indexés |

Exemple de requête `POST /questions` (contrat JSON proposé) :

```json
{
  "question": "Quelles sont les règles du télétravail ?"
}
```

La réponse contiendra le texte de réponse, un indicateur de refus et une liste de sources (document, page pour les PDF, extrait et score). Exemple de réponse en cas de refus :

```json
{
  "reponse": "Je ne trouve pas cette information dans les documents RH d'Atlas Digital.",
  "refus": true,
  "sources": []
}
```

### Gestion des erreurs

| Code HTTP | Situation |
| --- | --- |
| 422 | Question invalide |
| 503 | LLM indisponible, clé absente ou index indisponible selon l'opération |

Format commun (valeur de code illustrative) :

```json
{
  "error": {
    "code": "SERVICE_UNAVAILABLE",
    "message": "Service indisponible."
  }
}
```

## Évaluation du RAG

Le jeu d'évaluation contient 32 questions : 26 avec une réponse dans les documents et 6 sans réponse.

```bash
python -m evaluation.evaluer
```

La recherche sera comparée sans appel au LLM pour trois tailles de chunks, puis les 32 réponses du LLM seront évaluées avec le réglage retenu.

| Chunk size | Recall@4 (sur 26) | Refus corrects (sur 6) | Refus à tort | Score moyen du meilleur passage |
| --- | --- | --- | --- | --- |
| 300 | À mesurer | À mesurer | À mesurer | À mesurer |
| 500 | À mesurer | À mesurer | À mesurer | À mesurer |
| 1000 | À mesurer | À mesurer | À mesurer | À mesurer |

**Recall@4** = nombre de questions avec réponse pour lesquelles le bon document apparaît parmi les quatre premiers passages / 26.

Évaluation de la génération : réponses correctes, partielles et fausses (sur 32). Le choix final de la taille des chunks et du seuil sera justifié par les mesures obtenues.

## Tests

```bash
python -m pytest -v
```

Tests prévus avec de faux embeddings et un faux LLM :

- Conservation des métadonnées après découpage.
- Refus sans appel au LLM lorsque le seuil n'est pas atteint.
- Question vide ou invalide : HTTP 422.
- Panne du LLM : HTTP 503.

## Sécurité et limites

- Les instructions contenues dans les documents doivent être traitées comme des données, et non comme des consignes système.
- Les clés API ne doivent apparaître ni dans le code, ni dans les logs, ni dans l'historique Git.
- Les passages RH sélectionnés sont transmis à Groq pour la génération ; un déploiement avec des données RH réelles nécessiterait une validation des règles de confidentialité et de contrôle d'accès.
- La qualité des réponses dépend de l'extraction, du découpage, de la recherche et de la qualité du corpus.
- Les chunks dépassant 128 tokens peuvent être tronqués par le modèle d'embeddings ; leur fréquence sera mesurée.
- Les citations et le seuil réduisent le risque d'hallucination sans le supprimer entièrement.
- Le projet utilise un corpus limité et dépend de la disponibilité du fournisseur LLM.

## Roadmap

- [ ] Étape 1 — Préparation du projet et exploration des documents.
- [ ] Étape 2 — Nettoyage et découpage des documents.
- [ ] Étape 3 — Embeddings et recherche sémantique.
- [ ] Étape 4 — Construction du pipeline RAG.
- [ ] Étape 5 — Organisation du code et API FastAPI.
- [ ] Étape 6 — Évaluation et optimisation.
- [ ] Étape 7 — Interface Gradio, tests et documentation.

Améliorations optionnelles : déploiement Hugging Face Spaces, LCEL, reranking, filtres par document et évaluation automatique avec RAGAS ou un LLM juge.

## Auteur

**Ali Kamal** — Développeur Full Stack & IA  
Formation YouCode — UM6P  
GitHub : [alikamal234-gif](https://github.com/alikamal234-gif)

---

**Hurevia AI — Ask. Retrieve. Trust.**
