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

## Before you start: NVIDIA GPU or CPU

You need Docker with Docker Compose. Then check whether your computer has an NVIDIA GPU:

```bash
nvidia-smi
```

If it shows your GPU, follow **Option A**. If you have no NVIDIA GPU, follow **Option B**.
If you have one but the command fails, install the NVIDIA driver first.

### Option A: NVIDIA GPU

Docker needs the NVIDIA Container Toolkit to use the GPU. These steps are for Ubuntu and Debian.
For Fedora, RHEL, openSUSE and others, see the
[NVIDIA install guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).

1. Add NVIDIA's package repository:

   ```bash
   sudo apt-get update && sudo apt-get install -y --no-install-recommends ca-certificates curl gnupg2

   curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

   curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
     sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
     sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
   ```

2. Install the toolkit:

   ```bash
   sudo apt-get update
   sudo apt-get install -y nvidia-container-toolkit
   ```

3. Connect it to Docker. The restart briefly stops any running containers:

   ```bash
   sudo nvidia-ctk runtime configure --runtime=docker
   sudo systemctl restart docker
   ```

4. Check that a container can see the GPU. This should print the same table as before:

   ```bash
   docker run --rm --gpus all ubuntu nvidia-smi
   ```

The default settings are for a GPU with 8 GB of memory.

### Option B: CPU only

`docker-compose.yml` asks for an NVIDIA GPU, so Ollama will not start without one. To turn that off,
create `docker-compose.override.yml` in this folder. Docker Compose 2.24 or newer reads it by itself:

```bash
cat > docker-compose.override.yml <<'EOF'
services:
  ollama:
    deploy: !reset null
EOF
```

Keep this file on your computer only. If you commit it, the GPU is turned off for everyone.

Answers are much slower on a CPU, and the default medium and large models need about 7 GB of
free RAM. If they are too slow, use smaller models.

### Check what is being used

After finishing the setup below, send a prompt and then run:

```bash
docker exec ollama ollama ps
```

The `PROCESSOR` column shows `GPU`, `CPU`, or a split of both if the model does not fit in GPU memory.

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

## Testing Model Smart Routing

Send these prompts and check which model answers.

### Level 1: SIMPLE → `qwen3.5:2b`

- What is the capital of Japan?
- How many days are in a leap year?
- Give me three fruits that are red.

### Level 2: MEDIUM → `gemma4:e4b`

- Write a python function to check if a number is prime.
- Write a sql query to find the top 5 customers by total sales.
- Write a javascript function that removes duplicates from a list.

### Level 3: COMPLEX → `qwen3.5:9b`

- Build a python api endpoint with authentication that reads from a database, and optimize it for low latency.
- Design a scalable microservice architecture for an online shop, including the database schema and api.
- Refactor a python function that queries a database so it supports concurrency and has better performance.

### Level 4: REASONING → `qwen3.5:9b`

- Think through this step by step: a farmer must cross a river with a wolf, a goat and a cabbage, and the boat holds only one of them. Explain your reasoning.
- Think carefully and weigh the options: should a small startup use a monolith or a microservice architecture? Compare the pros and cons step by step.
- Analyze this step by step and explain your reasoning: a database is fast with 10 users but slow with 1000. What are the likely causes, and which should we check first?

### Watch which model is loaded

```bash
watch -n 1 docker exec ollama ollama ps
```
