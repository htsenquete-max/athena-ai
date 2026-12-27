# athena-ai
ia federé 

# Athena AI

**Agent cognitif à mémoire fédérée et hybride.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)

Une architecture cognitive en quatre couches de mémoire, un rappel hybride à trois signaux, et une fédération entre nœuds qui partage ce que sa politique autorise.

## Ce qu'il y a dedans

| Fichier | Rôle |
|---|---|
| `athena_baby.py` | Athena en miniature — un fichier, stdlib seule, aucune dépendance |
| `athena.py` | les quatre couches mémoire sur mem0, boucle cognitive, CLI |
| `athena_fed.py` | rappel hybride (RRF) + nœud fédéré + coordinateur HTTP |
| `athena_eval.py` | harnais hit@1 / hit@k / MRR + probe de contradiction |
| `ARCHITECTURE.md` | la carte cognitif / hybride / fédéré |
| `NOTES-mem0-2.2.1.md` | signatures et pièges mem0, vérifiés en sandbox |

## Démarrage rapide

Le plus petit chemin — aucune dépendance :

```bash
python athena_baby.py -v
```

Avec un LLM (n'importe quel endpoint OpenAI-compatible) :

```bash
export ATHENA_API_KEY=sk-...
export ATHENA_BASE_URL=https://api.openai.com/v1        # ou https://api.z.ai/api/paas/v4
export ATHENA_MODEL=gpt-5-mini                           # ou glm-5.4
python athena_baby.py -v
```

Avec mem0 et la fédération :

```bash
pip install -r requirements.txt
python athena.py --backend mem0 -v
python athena_fed.py demo
python athena_eval.py --backend local
```

## Architecture

```
                     ┌──────────────────────────────┐
  user ────────────▶ │ working memory (deque, 12)   │
                     └──────────────┬───────────────┘
                                    │
                     ┌──────────────▼───────────────┐
                     │ recall: vector + keyword +   │
                     │ entity  → RRF → top-k        │
                     └──────────────┬───────────────┘
                                    │
                     ┌──────────────▼───────────────┐
                     │ LLM                          │
                     └──────────────┬───────────────┘
              ┌─────────────────────┼─────────────────────┐
              ▼                     ▼                     ▼
      episodic (run_id)     semantic (user_id)     procedural (agent_id)
```

- **Cognitif** — working / épisodique / sémantique / procédurale ; boucle `percevoir → rappeler → raisonner → agir → consolider → réfléchir`.
- **Hybride** — trois signaux de rappel fusionnés par Reciprocal Rank Fusion, avec `sources` dans chaque résultat.
- **Fédéré** — chaque nœud garde son store ; `Policy(export_kinds, redact, ttl_days, trust)` filtre à l'export ; dédup par hash ; les mémoires importées portent `metadata.federated` et ne sont jamais réexportées.

## État

| Vérifié en sandbox | Non vérifié |
|---|---|
| `py_compile` sur les 4 modules | un `add`/`search` mem0 réel (clé requise) |
| `athena_baby.py` : 2 sessions, persistance JSONL | `HybridRetriever` sur un vrai corpus |
| `athena_fed.py demo` : push/pull croisés, rédaction email | seuil de dedup 0.95 sur scores mem0 |
| `athena_eval.py` : hit@1 5/8, hit@3 6/8, MRR 0.667 | résolution de contradiction (le probe échoue) |
| mem0 2.2.1 : `from_config` + Qdrant local | |

## Limites connues

- La mémoire est ADD-only : deux faits contradictoires cohabitent (le probe de contradiction le montre).
- Pas de chiffrement de bout en bout dans la fédération ; le coordinateur voit le texte en clair.
- `trust` est stocké mais pas utilisé dans le classement.
- Le coordinateur est un `ThreadingHTTPServer` mono-processus, avec un token en clair dans l'en-tête.
- Le fallback JSONL (`--backend local`) est sans vecteur : le rappel repose sur le recouvrement de mots et de noms propres.

## Licence

Apache License 2.0 — voir [LICENSE](LICENSE).
