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
| `.env` | Your model names, passwords and keys. Do not share it |
| `.env.example` | Template for `.env`, safe to share |

## Before you start

This branch runs on the **CPU only**. You do not need a GPU or any GPU drivers. If you have an
NVIDIA GPU, use the `main` branch instead, because it is much faster.

You need:

- Docker with Docker Compose
- 16 GB of RAM, with about 8 GB free
- About 25 GB of free disk space for the models and containers

## Setup

1. Create `.env` (skip this if it already exists). Do not change the keys and
   passwords later; you can change the models at any time:

   ```bash
   cat > .env <<EOF
   LITELLM_MASTER_KEY=sk-$(openssl rand -hex 32)
   LITELLM_SALT_KEY=sk-$(openssl rand -hex 32)
   POSTGRES_PASSWORD=$(openssl rand -hex 24)
   WEBUI_SECRET_KEY=$(openssl rand -hex 32)
   SMALL_MODEL=qwen3.5:2b
   MEDIUM_MODEL=qwen3.5:4b
   LARGE_MODEL=gemma4:e4b
   EXTRA_MODELS=""
   EOF
   ```

2. Start everything:

   ```bash
   docker compose up -d
   ```

3. Wait for the models to download (about 13 GB the first time). The `ollama` container pulls
   every model named in `.env` by itself when it starts. To see which are ready:

   ```bash
   docker compose logs ollama | grep -E "Pulling|Ready|FAILED|finished"
   ```

4. Connect Open WebUI to LiteLLM (first time only). Open http://localhost:3000, go to
   Admin Settings > Connections, and add an OpenAI connection:
   - URL: `http://litellm:4000/v1`
   - Key: `LITELLM_MASTER_KEY` from `.env`

## Test

Pick `smart-router` in Open WebUI and send each prompt in a new chat. The models shown are the defaults:

| Prompt | Level | Model |
|---|---|---|
| What is the capital of Nepal? | SIMPLE | `qwen3.5:2b` |
| Write a python function to reverse a string. | MEDIUM | `qwen3.5:4b` |
| Implement a python api endpoint with authentication and a database query, and optimize latency. | COMPLEX | `gemma4:e4b` |
| Think through this step by step: compare and contrast two distributed database architectures and evaluate latency and throughput. | REASONING | `gemma4:e4b` |

To see which model answered, open http://localhost:4000/ui, log in as `admin` with
`LITELLM_MASTER_KEY` as the password, and open **Logs**.

## Add or change models

Edit `.env` only. Names are listed at https://ollama.com/library.

| Variable | Used for |
|---|---|
| `SMALL_MODEL` | SIMPLE prompts |
| `MEDIUM_MODEL` | MEDIUM prompts |
| `LARGE_MODEL` | COMPLEX and REASONING prompts |
| `EXTRA_MODELS` | Optional. Downloaded so you can pick them in Open WebUI, but not used by the router |

Separate extra models with spaces:

```bash
EXTRA_MODELS="llama3.2:3b qwen3.5:0.8b"
```

Then apply the change:

```bash
docker compose up -d
```

New models download by themselves. Until a download finishes, prompts sent to that model fail.
Use `up -d`, not `restart`, because `restart` does not read `.env` again.

Removing a name from `.env` does not delete the model. To delete it, run
`docker exec ollama ollama rm <model>`.

### Which models suit a CPU

Measured on a Ryzen 7 260 laptop with the GPU turned off:

| Model | Speed |
|---|---|
| `qwen3.5:2b` | about 12 tokens per second |
| `gemma4:e4b` | about 11 tokens per second |
| `qwen3.5:9b` | about 5 tokens per second |

If your computer is slower or short on RAM, set `LARGE_MODEL=qwen3.5:4b`.

## Good to know

- The router scores keywords and length. It does not understand the question or check the answer.
- Small models can get facts wrong.
- If a model is deleted or its download failed, run `docker compose restart ollama` to pull it again.
- `docker compose down` stops everything and keeps the data. Adding `-v` deletes the models, chats and logs.

## Testing Model Smart Routing

Send these prompts and check which model answers.

### Level 1: SIMPLE → `qwen3.5:2b`

- What is the capital of Japan?
- How many days are in a leap year?
- Give me three fruits that are red.

### Level 2: MEDIUM → `qwen3.5:4b`

- Write a python function to check if a number is prime.
- Write a sql query to find the top 5 customers by total sales.
- Write a javascript function that removes duplicates from a list.

### Level 3: COMPLEX → `gemma4:e4b`

- Build a python api endpoint with authentication that reads from a database, and optimize it for low latency.
- Design a scalable microservice architecture for an online shop, including the database schema and api.
- Refactor a python function that queries a database so it supports concurrency and has better performance.

### Level 4: REASONING → `gemma4:e4b`

- Think through this step by step: a farmer must cross a river with a wolf, a goat and a cabbage, and the boat holds only one of them. Explain your reasoning.
- Think carefully and weigh the options: should a small startup use a monolith or a microservice architecture? Compare the pros and cons step by step.
- Analyze this step by step and explain your reasoning: a database is fast with 10 users but slow with 1000. What are the likely causes, and which should we check first?

### Watch which model is loaded

The `PROCESSOR` column should show `100% CPU`.

```bash
watch -n 1 docker exec ollama ollama ps
```
