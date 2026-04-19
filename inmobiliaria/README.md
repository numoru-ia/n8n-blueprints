# inmobiliaria blueprint

Importable n8n workflow for a mid-size real estate agency.

## Flows included

1. `wa-inbound` — WhatsApp intent classification + routing.
2. `listings-indexer` — cron every 30 min; reads new properties, generates descriptions with Ollama, upserts to Qdrant.
3. `weekly-recalification` — Sunday 22:00; scores leads hot/warm/cold and triggers sequences.

## Setup

1. Import `flow.json` to n8n.
2. Configure WhatsApp Business Cloud credentials.
3. Download Ollama model: `ollama pull llama3.3:8b-instruct-q4_K_M`.
4. Create Qdrant collection `properties` with the schema below.
5. Adapt prompts in `prompts/`.

## Qdrant schema

```python
vectors_config = {"size": 1024, "distance": "COSINE"}
payload_fields = ["title", "description", "city", "bedrooms", "bathrooms",
                  "price", "url", "images", "indexed_at"]
```

## Economics

| Concept | USD/month |
|---|---|
| Droplet (shared with ai-stack-do) | 10 (pro-rata) |
| WhatsApp Business Cloud | 30 (750 outbound convs) |
| Embeddings | 5 |
| **Marginal** | **~45** |

Ollama local runs at zero $/listing.
