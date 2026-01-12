# Psono Docker Compose

Minimal, production-ready Docker Compose setup for Psono (CE).

## 🚀 Installation

### 1. Preparation
Create the necessary configuration files from the examples:

```bash
# Environment & Compose
cp .env.example .env
cp compose.example.yaml compose.yaml

# Configuration
cp config/config.example.json config/config.json
cp config/settings.example.yaml config/settings.yaml
```

### 2. Configuration

1. **`.env`**: Set your `SERVICE_DOMAIN` and database credentials.
2. **`config/config.json`**: Update `url` and `base_url` to match your domain.
3. **`config/settings.yaml`**: Generate the required cryptographic keys.

Run the following disposable container command to generate the keys (Secret Key, Private/Public Key, etc.):

```bash
docker run --rm -it psono/psono-combo:latest python3 ./psono/manage.py generateserverkeys
```

>
> **Important:** Manually copy the output of this command into your `config/settings.yaml`, replacing the placeholder values.
>
>

Also fill the other settings in `config/settings.yaml` as needed.

### 2.1 Test the email configuration
```shell
docker run --rm \
  -v ./config/settings.yaml:/root/.psono_server/settings.yaml \
  -ti psono/psono-combo:latest python3 ./psono/manage.py sendtestmail something@something.com
```

### 2.2 Migrate the database
First you must start the database container:
```shell
docker compose up -d psono-db && docker compose logs -f psono-db
```

When the database is initialized, run the migrations
```shell
docker run --rm \
  -v ./config/settings.yaml:/root/.psono_server/settings.yaml \
  -ti psono/psono-combo:latest python3 ./psono/manage.py migrate
```

### 3. Start

Start the containers:

```shell
docker compose up -d
```

You can now log in at `https://<YOUR-DOMAIN>`.


### 4. Setup cleaning cronjob
On the host, execute 
```
crontab -e
```

Add the line and make sure to replace the path to your settings.yaml
```
30 2 * * * /usr/bin/docker run --rm -v absolute-path-to-your/settings.yaml:/root/.psono_server/settings.yaml psono/psono-combo:latest python3 ./psono/manage.py cleartoken >> /var/log/cron.log 2>&1
```

---

## 🔄 Updates

To update Psono to the latest version:

```shell
docker compose stop

docker compose pull

docker run --rm \
  -v ./config/settings.yaml:/root/.psono_server/settings.yaml \
  -ti psono/psono-combo:latest python3 ./psono/manage.py migrate
  
docker compose up -d
```
