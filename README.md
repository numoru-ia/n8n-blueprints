> Read the full article on Numoru: https://numoru.com/en/contributions/n8n-blueprint-inmobiliaria

# n8n-blueprints

Importable **n8n self-hosted** workflows for Spanish-speaking SMBs.
Each blueprint is a JSON that drops into n8n, connects to Ollama/Qdrant/Langfuse on the same stack, and works in < 2h of adaptation.

Companion to: [n8n blueprint para inmobiliaria](https://numoru.com/contribuciones/n8n-blueprint-inmobiliaria).

## Available blueprints

| Vertical | Blueprint | Ticket suggested |
|---|---|---|
| Real estate | `inmobiliaria/` | USD 4-8k setup + 400-700/mo |
| Dental clinic | `dental/` | (coming) |
| Law firm | `legal/` | (coming) |
| Coaching | `coaching/` | (coming) |
| Automotive | `automotriz/` | (coming) |

## Import

1. Open n8n self-hosted (part of [ai-stack-do](https://github.com/numoru-ia/ai-stack-do)).
2. Workflows → Import → select `<vertical>/flow.json`.
3. Create credentials: WhatsApp Business, Qdrant, Ollama.
4. Adapt prompts in `prompts/`.

## License
Apache 2.0
