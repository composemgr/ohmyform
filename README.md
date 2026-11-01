## 👋 Welcome to OhMyForm 📝

Open-source form builder for static and dynamic forms

## 📋 Description

OhMyForm is an open-source form builder that serves static and dynamic forms
from a MongoDB-backed store. This stack runs the official container image with
the admin created on first boot, its uploads under `./volumes/data/ohmyform`
and its configuration under `./volumes/config/ohmyform`.

## 🚀 Services

- **app**: ohmyform/ohmyform:latest

### Infrastructure Components

- **db**: mongo:latest, MongoDB database

## 📦 Installation

### Option 1: Quick Install
```bash
curl -q -LSsf "https://raw.githubusercontent.com/composemgr/ohmyform/main/docker-compose.yaml" -o compose.yml
```

### Option 2: Git Clone
```bash
git clone "https://github.com/composemgr/ohmyform" ~/.local/srv/docker/ohmyform
cd ~/.local/srv/docker/ohmyform
cp default.env .env
docker compose --env-file .env up -d
```

### Option 3: Using composemgr
```bash
composemgr install ohmyform
```

## 🔧 Configuration

### Environment Variables

```shell
TZ=America/New_York
DB_CREATE_DATABASE_NAME=ohmyform
DB_ADMIN_NAME=root
DB_ADMIN_PASS=replace-with-a-random-password
APP_SECRET_KEY=replace-with-a-random-32-byte-hex-string
APP_ADMIN_USER=admin
APP_ADMIN_PASS=replace-with-a-random-password
```

`APP_ADMIN_USER` becomes `ADMIN_EMAIL` as
`<user>@<BASE_DOMAIN_NAME>`, and `CREATE_ADMIN` is always `TRUE`, so the admin
is only created when the database is still empty.

See `docker-compose.yaml` for complete list of configurable options.

### Environment Files

`default.env.sample` holds the full set of variables and is copied to `.env`
before starting the stack:

```bash
cp default.env .env
docker compose --env-file .env up -d
```

`app.env.sample` holds the app-specific overrides and is copied to `app.env`:

```bash
cp app.env.sample app.env
```

`composemgr up` applies `app.env` and `default.env` automatically. Raw
`docker compose` commands need `--env-file .env` to pick up the same values.

### Reverse Proxy

Three standalone compose files ship in this repo:

| File | Use |
|------|-----|
| `docker-compose.yaml` | Default, published on `172.17.0.1:64277` |
| `docker-compose.traefik.yaml` | Behind an existing external `traefik` network |
| `docker-compose.tunnel.yaml` | Behind an existing external `cloudflare` tunnel network |

```bash
docker compose -f docker-compose.traefik.yaml --env-file .env up -d
```

Only the `app` service carries the proxy labels and joins the external
network. The MongoDB service stays on the internal project network.

## 🌐 Access

- **Web Interface**: http://172.17.0.1:64277

## 📂 Volumes

- `./volumes/data/ohmyform` - Application data, mounted at `/data`
- `./volumes/config/ohmyform` - Application configuration, mounted at
  `/config`
- `./volumes/db/mongodb/ohmyform` - Database data

## 🔐 Security

- Change `DB_ADMIN_PASS` before the first start, it is the MongoDB root
  password the app connects with
- Set `APP_SECRET_KEY` to a random 32 character or longer value
- Change `APP_ADMIN_PASS` before the first start, OhMyForm creates that admin
  from `CREATE_ADMIN=TRUE`
- Use HTTPS via the reverse proxy in production, submitted form responses
  should not travel over plain HTTP
- The database is reachable only on the internal project network
- Regularly update Docker images for security patches
- Backup `./volumes/db/mongodb/ohmyform` regularly, it holds every form and
  response

## 🔍 Logging

```shell
docker compose --env-file .env logs -f app
```

## 🛠️ Management

```bash
# Start services
docker compose --env-file .env up -d

# Stop services
docker compose --env-file .env down

# Update to latest images
docker compose --env-file .env pull && docker compose --env-file .env up -d

# View logs
docker compose --env-file .env logs -f

# Restart services
docker compose --env-file .env restart
```

## 📋 Requirements

- Docker Engine 20.10+
- Docker Compose V2+

## 🤝 Author

🤖 casjay: [Github](https://github.com/casjay) 🤖  
🦄 composemgr: [Github](https://github.com/composemgr) 🦄
