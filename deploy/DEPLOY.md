# Deploying MoneyPrinterTurbo

This guide covers two things:

1. **Running it locally** on your own machine.
2. **Serving it at a public domain** (example: `mpt.sumitahuja.in`) with a
   password, from a machine that has no public IP.

## What this app is (read first)

MoneyPrinterTurbo is **not a static website** — you can't host it on Vercel,
Netlify, or GitHub Pages. It is two long-running Python services:

- a **Streamlit WebUI** on port `8501`, and
- a **FastAPI backend** on port `8080`

that do heavy CPU/RAM work (ffmpeg, video rendering, optional Whisper). It needs
a real machine that stays running.

It also has **no built-in login**. The `*_api_key` settings in `config.toml` are
credentials for *upstream* providers (Pexels, OpenAI, …), not a way to protect
your own site. So if you put it on a public domain, you must add a password —
this guide does that at the nginx layer.

---

## Part 1 — Run it locally

### Option A: Docker (easiest)

From the project root:

```bash
cp config.example.toml config.toml      # config.toml is git-ignored
```

Edit `config.toml` and set, at minimum:

- `pexels_api_keys = ["<your key>"]` — free key from <https://www.pexels.com/api/>
  (default source of video clips).
- An LLM provider and its key, e.g.:
  ```toml
  llm_provider = "openai"
  openai_api_key = "<your key>"
  ```
  (any supported provider in the file works).
- Text-to-speech works out of the box with **Edge TTS** (free, no key).

Start it:

```bash
docker compose up -d
```

- WebUI: <http://127.0.0.1:8501>
- API docs: <http://127.0.0.1:8080/docs>

Generated videos appear in `storage/`.

### Option B: Without Docker (uv)

```bash
uv python install 3.11
uv sync --frozen
uv run streamlit run ./webui/Main.py     # terminal 1 — WebUI
uv run python main.py                     # terminal 2 — API
```

---

## Part 2 — Serve it at mpt.sumitahuja.in (with password)

We run an **nginx** container in front of the app to add a password and route
traffic, and expose it through a **Cloudflare Tunnel** so the public HTTPS
domain reaches your local machine without a public IP or port forwarding.

```
internet ──► Cloudflare (HTTPS for mpt.sumitahuja.in)
          └► cloudflared tunnel ──► nginx (basic-auth) ──► webui / api
```

All deployment files live in this `deploy/` folder.

### Step 1 — Local run works

Make sure Part 1 works first and `config.toml` is filled in.

### Step 2 — Put your domain on Cloudflare

`sumitahuja.in` must be managed by Cloudflare (add the site in the Cloudflare
dashboard and switch your registrar's nameservers to the ones Cloudflare gives
you). Free plan is fine.

### Step 3 — Create the tunnel

In the Cloudflare **Zero Trust** dashboard → **Networks → Tunnels → Create a
tunnel → Cloudflared**:

- Name it (e.g. `moneyprinterturbo`) and copy the **tunnel token** it shows.
- Under the tunnel's **Public Hostname** tab, add a route:
  - **Subdomain:** `mpt`  **Domain:** `sumitahuja.in`
  - **Service:** `HTTP`  **URL:** `nginx:80`

Then:

```bash
cp deploy/.env.example deploy/.env
# edit deploy/.env and paste the token into CLOUDFLARE_TUNNEL_TOKEN
```

(Prefer a credentials-file tunnel instead of a token? See
`deploy/cloudflared/config.example.yml`.)

### Step 4 — Create the password file

```bash
htpasswd -c deploy/.htpasswd yourusername      # prompts for a password
```

No `htpasswd`? (`apt install apache2-utils`, or use openssl):

```bash
printf 'yourusername:%s\n' "$(openssl passwd -apr1 'your-password')" > deploy/.htpasswd
```

The real `deploy/.htpasswd` is git-ignored.

### Step 5 — (if needed) match the domain

`deploy/docker-compose.prod.yml` and `deploy/nginx/mpt.conf` are preset to
`mpt.sumitahuja.in`. If you ever use a different hostname, update
`--browser.serverAddress=` in the compose file and `server_name` in `mpt.conf`.

### Step 6 — Launch

From the **project root**:

```bash
docker compose -f deploy/docker-compose.prod.yml up -d
```

Visit <https://mpt.sumitahuja.in> — your browser will prompt for the username
and password from Step 4, then load the WebUI.

> Your machine and the `cloudflared` container must stay running for the site to
> be reachable. On a laptop that sleeps, the site goes offline.

---

## Alternative: deploy on a VPS (for later)

If you move to a server with a public IP instead of a tunnel:

1. Point DNS: an **A record** `mpt` → your server's IP (in Cloudflare, set it to
   "DNS only" / grey-cloud if you terminate TLS yourself).
2. Drop the `cloudflared` service from `deploy/docker-compose.prod.yml` and
   publish nginx on `80:80` (and `443:443`).
3. Get a TLS cert with **certbot** (Let's Encrypt) and add an SSL `server {}`
   block, or front nginx with Caddy for automatic HTTPS. The same basic-auth +
   proxy rules from `mpt.conf` still apply.

---

## Things to keep in mind

- **Cost/abuse:** even with a password, generating videos calls paid LLM/TTS
  APIs. Keep the password private and watch your provider usage.
- **Concurrency:** Streamlit keeps per-session state; a single instance is meant
  for one or a few users at a time, not a public multi-user product.
- **Resources:** rendering is CPU/RAM heavy. A small machine will be slow.
- **Subtitles:** the `whisper` mode downloads a model (hundreds of MB to ~3 GB).
  The default `edge` mode needs no download.

---

## Verification checklist

1. **Local:** `docker compose up -d` → open <http://127.0.0.1:8501>, generate a
   short test video, confirm a file lands in `storage/`; check
   <http://127.0.0.1:8080/docs> loads.
2. **Password (before going public):**
   `docker compose -f deploy/docker-compose.prod.yml up -d`, then
   - `curl -I http://localhost:8080` → `401 Unauthorized`
   - `curl -u yourusername:your-password -I http://localhost:8080` → `200 OK`
3. **Public:** open <https://mpt.sumitahuja.in>, log in, generate a video end to
   end. If the UI hangs on "Please wait…", the websocket isn't passing — confirm
   the tunnel's Public Hostname points at `nginx:80` and you launched from the
   project root.
