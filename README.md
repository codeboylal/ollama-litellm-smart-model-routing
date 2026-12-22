# Model routing with Ollama, LiteLLM and Open WebUI

Easy prompts go to a small model and hard prompts go to a large one.

```
Open WebUI (chat)  ->  LiteLLM (picks a model)  ->  Ollama (runs it)
```

## Files

| File | Why it is needed |
|---|---|
| `docker-compose.yml` | Starts the containers: Ollama, LiteLLM, its Postgres database, and Open WebUI |
| `litellm-config.yaml` | The routing rules: which model handles which level of difficulty |
| `.env` | Passwords and keys. Do not share it |

## Setup

1. Create `.env` (skip this if it already exists). Do not change these values later:

   ```bash
   cat > .env <<EOF
   LITELLM_MASTER_KEY=sk-$(openssl rand -hex 32)
   LITELLM_SALT_KEY=sk-$(openssl rand -hex 32)
   POSTGRES_PASSWORD=$(openssl rand -hex 24)
   WEBUI_SECRET_KEY=$(openssl rand -hex 32)
   EOF
   ```

2. Start everything:

   ```bash
   docker compose up -d
   ```

3. Wait for the models to download (about 16 GB the first time). The `ollama` container pulls
   every model listed under `MODELS` in `docker-compose.yml` by itself when it starts. To see which are ready:

   ```bash
   docker compose logs ollama | grep -E "Pulling|Ready|FAILED|finished"
   ```

4. Connect Open WebUI to LiteLLM (first time only). Open http://localhost:3000, go to
   Admin Settings > Connections, and add an OpenAI connection:
   - URL: `http://litellm:4000/v1`
   - Key: `LITELLM_MASTER_KEY` from `.env`

## Test

Pick `smart-router` in Open WebUI and send each prompt in a new chat:

| Prompt | Level | Model |
|---|---|---|
| What is the capital of Nepal? | SIMPLE | `qwen3.5:2b` |
| Write a python function to reverse a string. | MEDIUM | `gemma4:e4b` |
| Implement a python api endpoint with authentication and a database query, and optimize latency. | COMPLEX | `qwen3.5:9b` |
| Think through this step by step: compare and contrast two distributed database architectures and evaluate latency and throughput. | REASONING | `qwen3.5:9b` |

To see which model answered, open http://localhost:4000/ui, log in as `admin` with
`LITELLM_MASTER_KEY` as the password, and open **Logs**.

## Add a model

1. In `docker-compose.yml`, add its name on a new line under `MODELS`. Names are listed at
   https://ollama.com/library.
2. Run `docker compose up -d`. The model downloads by itself, and you can then pick it in Open WebUI.
3. To let `smart-router` use it, also edit `litellm-config.yaml`: put the name after `ollama_chat/`
   in the `small`, `medium` or `large` entry. Then run `docker compose restart litellm`.

Removing a line from `MODELS` stops the automatic download but does not delete the model.
To delete it, run `docker exec ollama ollama rm <model>`.

## Good to know

- The router scores keywords and length. It does not understand the question or check the answer.
- Small models can get facts wrong.
- If a model is deleted or its download failed, run `docker compose restart ollama` to pull it again.
- `docker compose down` stops everything and keeps the data. Adding `-v` deletes the models, chats and logs.
