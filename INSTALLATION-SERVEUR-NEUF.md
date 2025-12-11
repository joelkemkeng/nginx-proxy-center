# Installation Nginx Proxy Central - Serveur Neuf

Ce guide explique comment installer l'architecture Nginx Proxy Central sur un nouveau serveur Ubuntu, puis comment y deployer des projets.

---

## PARTIE 1 : Installation du Serveur

### 1.1 Pre-requis

- Ubuntu 20.04+ (ou Debian 11+)
- Acces root ou sudo
- Domaine configure (DNS pointant vers le serveur)

### 1.2 Installer Docker et Docker Compose

```bash
# Mettre a jour le systeme
sudo apt update && sudo apt upgrade -y

# Installer les dependances
sudo apt install -y apt-transport-https ca-certificates curl gnupg lsb-release

# Ajouter la cle GPG Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Ajouter le repository Docker
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Installer Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Ajouter l'utilisateur au groupe docker (evite sudo)
sudo usermod -aG docker $USER

# Appliquer les changements (ou deconnexion/reconnexion)
newgrp docker

# Verifier l'installation
docker --version
docker compose version
```

### 1.3 Cloner nginx-proxy-center

```bash
# Depuis votre repository Git (adapter l'URL)
cd /home/ubuntu
git clone https://github.com/votre-repo/nginx-proxy-center.git

# OU copier depuis un autre serveur
scp -r user@ancien-serveur:/home/ubuntu/nginx-proxy-center /home/ubuntu/
```

### 1.4 Creer le reseau Docker partage

```bash
docker network create proxy-network
```

### 1.5 Configurer nginx-proxy-center

```bash
cd /home/ubuntu/nginx-proxy-center

# Supprimer les configs specifiques a l'ancien serveur
rm -f conf.d/*.conf

# Creer une config par defaut (health check)
cat > conf.d/default.conf << 'EOF'
server {
    listen 80 default_server;
    server_name _;

    location /health {
        return 200 'Nginx Proxy Central OK\n';
        add_header Content-Type text/plain;
    }

    location / {
        return 444;
    }
}
EOF
```

### 1.6 Demarrer nginx-proxy-center

```bash
cd /home/ubuntu/nginx-proxy-center
docker compose up -d

# Verifier
docker ps | grep nginx-proxy
curl http://localhost/health
```

---

## PARTIE 2 : Deployer un Nouveau Projet

### 2.1 Cloner le projet

```bash
cd /home/ubuntu
git clone https://github.com/votre-repo/mon-projet.git
cd mon-projet
```

### 2.2 Adapter le docker-compose.yml

Le docker-compose.yml doit respecter cette structure :

```yaml
services:
  # Base de donnees (reseau interne uniquement)
  database:
    image: postgres:15-alpine
    container_name: monprojet_db
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-monprojet_db}
      POSTGRES_USER: ${POSTGRES_USER:-monprojet_user}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-secure_password}
    volumes:
      - monprojet_postgres_data:/var/lib/postgresql/data
    networks:
      - monprojet-internal    # Reseau interne seulement
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-monprojet_user}"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Backend (expose au proxy)
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: monprojet_backend
    restart: unless-stopped
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@database:5432/${POSTGRES_DB}
      # ... autres variables
    expose:
      - "8000"              # EXPOSE, pas PORTS !
    depends_on:
      database:
        condition: service_healthy
    networks:
      - monprojet-internal
      - proxy-network       # Connecte au proxy central

  # Frontend (expose au proxy)
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      target: production
      args:                 # Variables injectees au BUILD TIME pour React
        REACT_APP_API_URL: ${REACT_APP_API_URL:-https://api-monprojet.example.com}
        REACT_APP_WS_URL: ${REACT_APP_WS_URL:-wss://api-monprojet.example.com/ws}
    container_name: monprojet_frontend
    restart: unless-stopped
    expose:
      - "3000"              # EXPOSE, pas PORTS !
    depends_on:
      - backend
    networks:
      - monprojet-internal
      - proxy-network       # Connecte au proxy central

volumes:
  monprojet_postgres_data:
    name: monprojet_postgres_data

networks:
  monprojet-internal:
    name: monprojet-internal
    driver: bridge
  proxy-network:
    external: true          # Reseau partage avec le proxy
```

### 2.3 Points importants pour le docker-compose

| Element | Correct | Incorrect |
|---------|---------|-----------|
| Ports backend/frontend | `expose: ["8000"]` | `ports: ["8000:8000"]` |
| Reseau proxy | `proxy-network: external: true` | `proxy-network: driver: bridge` |
| Variables React | Dans `build.args` | Dans `environment` |
| Base de donnees | Reseau interne seulement | Connectee a proxy-network |

### 2.4 Dockerfile Frontend (React)

Le Dockerfile frontend doit accepter les variables de build :

```dockerfile
FROM node:18-alpine as base
WORKDIR /app
COPY package*.json ./
RUN npm ci --legacy-peer-deps

# Target production
FROM base as production
ENV NODE_ENV=production

# Build arguments pour React (injectes au build time)
ARG REACT_APP_API_URL
ARG REACT_APP_WS_URL
ARG REACT_APP_ENV

# Convertir en variables d'environnement pour le build
ENV REACT_APP_API_URL=$REACT_APP_API_URL
ENV REACT_APP_WS_URL=$REACT_APP_WS_URL
ENV REACT_APP_ENV=$REACT_APP_ENV

COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npx", "serve", "-s", "build", "-l", "3000"]
```

### 2.5 Creer le fichier .env du projet

```bash
cd /home/ubuntu/mon-projet

cat > .env << 'EOF'
# Base de donnees
POSTGRES_DB=monprojet_db
POSTGRES_USER=monprojet_user
POSTGRES_PASSWORD=votre_mot_de_passe_securise

# Frontend
REACT_APP_API_URL=https://api-monprojet.example.com
REACT_APP_WS_URL=wss://api-monprojet.example.com/ws
REACT_APP_ENV=production

# Backend
CORS_ORIGINS=https://monprojet.example.com,https://api-monprojet.example.com
SECRET_KEY=votre_cle_secrete_longue
EOF
```

### 2.6 Demarrer le projet

```bash
cd /home/ubuntu/mon-projet
docker compose up -d --build

# Verifier les containers
docker ps | grep monprojet
```

---

## PARTIE 3 : Configurer Nginx pour le Projet

### 3.1 Creer la config HTTP (pour generation SSL)

```bash
cat > /home/ubuntu/nginx-proxy-center/conf.d/monprojet-http.conf << 'EOF'
# Config HTTP temporaire pour monprojet
server {
    listen 80;
    server_name monprojet.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        set $frontend monprojet_frontend;
        proxy_pass http://$frontend:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name api-monprojet.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        set $backend monprojet_backend;
        proxy_pass http://$backend:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF

# Recharger Nginx
docker exec nginx-proxy-central nginx -t
docker exec nginx-proxy-central nginx -s reload
```

### 3.2 Tester l'acces HTTP

```bash
curl -I http://monprojet.example.com/
curl -I http://api-monprojet.example.com/
```

### 3.3 Generer les certificats SSL

```bash
sudo docker run --rm \
  -v /home/ubuntu/nginx-proxy-center/certs:/etc/letsencrypt \
  -v /home/ubuntu/nginx-proxy-center/www:/var/www/certbot \
  certbot/certbot certonly \
  --webroot \
  --webroot-path=/var/www/certbot \
  --email admin@example.com \
  --agree-tos \
  --no-eff-email \
  -d monprojet.example.com \
  -d api-monprojet.example.com
```

### 3.4 Creer la config HTTPS definitive

```bash
cat > /home/ubuntu/nginx-proxy-center/conf.d/monprojet.conf << 'EOF'
# =============================================================================
# PROJET: monprojet
# Domaines: monprojet.example.com, api-monprojet.example.com
# =============================================================================

# Redirection HTTP -> HTTPS (Frontend)
server {
    listen 80;
    server_name monprojet.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# Redirection HTTP -> HTTPS (API)
server {
    listen 80;
    server_name api-monprojet.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# Frontend HTTPS
server {
    listen 443 ssl;
    http2 on;
    server_name monprojet.example.com;

    ssl_certificate /etc/letsencrypt/live/monprojet.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/monprojet.example.com/privkey.pem;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    location / {
        set $frontend monprojet_frontend;
        proxy_pass http://$frontend:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 90;
    }
}

# API HTTPS
server {
    listen 443 ssl;
    http2 on;
    server_name api-monprojet.example.com;

    ssl_certificate /etc/letsencrypt/live/monprojet.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/monprojet.example.com/privkey.pem;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    client_max_body_size 50M;

    location / {
        set $backend monprojet_backend;
        proxy_pass http://$backend:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 90;
    }

    # WebSocket support (si necessaire)
    location /ws {
        set $backend monprojet_backend;
        proxy_pass http://$backend:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 86400;
    }
}
EOF

# Supprimer la config HTTP temporaire
rm /home/ubuntu/nginx-proxy-center/conf.d/monprojet-http.conf

# Recharger Nginx
docker exec nginx-proxy-central nginx -t
docker exec nginx-proxy-central nginx -s reload
```

### 3.5 Verification finale

```bash
# Test HTTPS
curl -I https://monprojet.example.com/
curl -I https://api-monprojet.example.com/

# Test redirection HTTP -> HTTPS
curl -I http://monprojet.example.com/

# Verifier le certificat
echo | openssl s_client -servername monprojet.example.com \
  -connect monprojet.example.com:443 2>/dev/null | \
  openssl x509 -noout -dates
```

---

## PARTIE 4 : Checklist Rapide

### Nouveau serveur
```bash
# 1. Installer Docker
# 2. Cloner nginx-proxy-center
git clone <repo> /home/ubuntu/nginx-proxy-center

# 3. Creer le reseau
docker network create proxy-network

# 4. Nettoyer les anciennes configs
rm /home/ubuntu/nginx-proxy-center/conf.d/*.conf

# 5. Demarrer le proxy
cd /home/ubuntu/nginx-proxy-center && docker compose up -d
```

### Nouveau projet
```bash
# 1. Cloner le projet
git clone <repo> /home/ubuntu/mon-projet

# 2. Configurer .env
nano /home/ubuntu/mon-projet/.env

# 3. Demarrer les containers
cd /home/ubuntu/mon-projet && docker compose up -d --build

# 4. Creer config Nginx HTTP
nano /home/ubuntu/nginx-proxy-center/conf.d/monprojet-http.conf
docker exec nginx-proxy-central nginx -s reload

# 5. Generer SSL
docker run --rm -v ... certbot/certbot certonly ...

# 6. Creer config Nginx HTTPS
nano /home/ubuntu/nginx-proxy-center/conf.d/monprojet.conf
rm /home/ubuntu/nginx-proxy-center/conf.d/monprojet-http.conf
docker exec nginx-proxy-central nginx -s reload
```

---

## PARTIE 5 : Maintenance

### Renouvellement automatique SSL (cron)

```bash
# Editer crontab
crontab -e

# Ajouter cette ligne (renouvellement tous les jours a 3h)
0 3 * * * docker run --rm -v /home/ubuntu/nginx-proxy-center/certs:/etc/letsencrypt -v /home/ubuntu/nginx-proxy-center/www:/var/www/certbot certbot/certbot renew --quiet && docker exec nginx-proxy-central nginx -s reload
```

### Logs Nginx

```bash
# Voir les logs en temps reel
docker logs nginx-proxy-central -f --tail 100

# Logs d'erreur seulement
docker logs nginx-proxy-central 2>&1 | grep -i error
```

### Backup des certificats

```bash
tar -czvf ~/backups/ssl-certs-$(date +%Y%m%d).tar.gz /home/ubuntu/nginx-proxy-center/certs/
```

---

## Resume Architecture

```
/home/ubuntu/
├── nginx-proxy-center/           # Proxy central (ce repo)
│   ├── docker-compose.yml
│   ├── nginx.conf
│   ├── conf.d/
│   │   ├── projet-a.conf
│   │   ├── projet-b.conf
│   │   └── ...
│   ├── certs/                    # Certificats SSL
│   └── www/                      # Challenge ACME
│
├── projet-a/                     # Projet A
│   ├── docker-compose.yml
│   ├── .env
│   ├── backend/
│   └── frontend/
│
└── projet-b/                     # Projet B
    ├── docker-compose.yml
    ├── .env
    ├── backend/
    └── frontend/
```

```
Internet --> :80/:443 --> nginx-proxy-central
                              |
                        proxy-network
                              |
              +---------------+---------------+
              |               |               |
         projet-a        projet-b        projet-c
         frontend        frontend        frontend
         backend         backend         backend
```

---

*Documentation creee le 2025-12-11*
*Architecture: Nginx Proxy Central avec Let's Encrypt*
