# How To Run n8n Locally (Windows)

Living doc for setup + run steps. Keep updating as we go.

## Current choice: Docker Desktop

### Steps we took (Docker)
1) Install Docker Desktop for Windows: https://www.docker.com/products/docker-desktop/
2) Launch Docker Desktop and ensure it shows "Docker is running".
3) Start n8n container:

```powershell
docker run -it --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```

4) Open the editor: http://localhost:5678

### Stop / start after first run
```powershell
docker stop n8n
docker start n8n
```

---

## Workflow 1: Webhook -> LLM -> Respond

Goal: send a prompt to a local webhook, call a cheap model, return the response.

### Create the workflow
1) In the n8n editor, click "New Workflow".
2) Name it: `Webhook AI Reply`.

### Add the Webhook node
1) Click the plus (+) and add **Webhook**.
2) Set:
   - **HTTP Method**: `POST`
   - **Path**: `ai-reply`
   - **Respond**: `Using 'Respond to Webhook' node`
3) Click **Save** on the node.
4) Click **Listen for test event** (this creates a test URL).

### Add the LLM node (OpenAI or Gemini)
Choose one:

**Option A: OpenAI**
1) Add node: **OpenAI** (or **OpenAI Chat**, depending on your version).
2) Add **Credentials** with your OpenAI API key.
3) Set **Model** to a cheap model (e.g. `gpt-4o-mini`).
4) Set the prompt to:
   - `{{$json["prompt"]}}`

**Option B: Gemini**
1) Add node: **Google Gemini**.
2) Add **Credentials** with your Gemini API key.
3) Set **Model** to a cheap model (e.g. `gemini-1.5-flash`).
4) Set the prompt/text to:
   - `{{$json["prompt"]}}`

### Add the Respond to Webhook node
1) Add node: **Respond to Webhook**.
2) Set **Response Body** to:
   - OpenAI: `{{$json["choices"][0]["message"]["content"]}}`
   - Gemini: `{{$json["candidates"][0]["content"]["parts"][0]["text"]}}`
3) Set **Response Code**: `200`.

### Connect the nodes
- Webhook -> LLM node -> Respond to Webhook

### Test the workflow
1) Use the **Test URL** shown in the Webhook node.
2) Run this in PowerShell (replace the URL with your Test URL):

```powershell
$body = @{ prompt = "Explain n8n in one sentence." } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://localhost:5678/webhook-test/ai-reply" -Body $body -ContentType "application/json"
```

### Activate for production
1) Click the workflow toggle to **Active**.
2) Use the **Production URL** (shown in the Webhook node, no `webhook-test` in the path).

---

## Option A: Docker Desktop (recommended)

### Why
- Clean, isolated environment
- Easy upgrades/rollback
- Matches production-style deployment

### Steps
1) Install Docker Desktop and ensure it's running.
2) Run:

```powershell
docker run -it --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```

3) Open http://localhost:5678

---

## Option B: npm (Node.js)

### Why
- Fast if you already have Node.js
- No Docker required

### Steps
1) Install Node.js LTS from https://nodejs.org
2) Run:

```powershell
npx n8n
```

3) Open http://localhost:5678

### Notes
- If you want a global install:

```powershell
npm install -g n8n
n8n
```

---

## Option C: n8n Desktop app

### Why
- Easiest install, least terminal work

### Steps
1) Download from https://n8n.io/download
2) Install and launch
3) Use the built-in editor
