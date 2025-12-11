# Guide de Deploiement - Architecture Nginx Proxy Central

Ce guide explique comment deployer un nouveau projet sur l'architecture centralisee Nginx Proxy.

## Architecture Actuelle

```
                    Internet
                        |
                   Port 80/443
                        |
            +---------------------------+
            |   nginx-proxy-central     |
            |   ~/nginx-proxy-center/   |
            +---------------------------+
                        |
              proxy-network (Docker)
                        |
        +---------------+---------------+
        |               |               |
   transaction      boazstudy        housing
   (port 3004)      (port 9000)     (port 3001)
```

## Projets Actuellement Deployes

| Projet | Frontend | API | Config Nginx |
|--------|----------|-----|--------------|
| boaz_bank_transaction | transaction.boaz-study.tech | api-transaction.boaz-study.tech | transaction.conf |
| boazstudy-old | old-site.boaz-study.tech | - | boazstudy.conf |
| boaz-housing-mvp | housing.boaz-study.tech | api-housing.boaz-study.tech | housing.conf |

---

## Etape 1: Preparer le docker-compose.yml du projet

### Modifications requises:

1. **Supprimer le service `reverse-proxy`** (s'il existe)

2. **Ajouter le reseau externe `proxy-network`**:
```yaml
networks:
  # Reseau interne du projet
  my-project-internal:
    driver: bridge
  # Reseau partage avec le proxy central
  proxy-network:
    external: true
```

3. **Configurer les services frontend/backend**:
```yaml
services:
  frontend:
    # ...
    expose:
      - "3000"  # NE PAS utiliser 'ports', utiliser 'expose'
    networks:
      - my-project-internal
      - proxy-network  # Important: connecter au proxy

  backend:
    # ...
    expose:
      - "8000"  # NE PAS utiliser 'ports', utiliser 'expose'
    networks:
      - my-project-internal
      - proxy-network  # Important: connecter au proxy

  database:
    # ...
    networks:
      - my-project-internal  # PAS de proxy-network pour la BDD
```

### Exemple complet:
```yaml
services:
  frontend:
    build: ./frontend
    container_name: myproject_frontend
    restart: unless-stopped
    expose:
      - "3000"
    environment:
      - REACT_APP_API_URL=https://api-myproject.boaz-study.tech
    networks:
      - myproject-internal
      - proxy-network
    depends_on:
      - backend

  backend:
    build: ./backend
    container_name: myproject_backend
    restart: unless-stopped
    expose:
      - "8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@database:5432/mydb
    networks:
      - myproject-internal
      - proxy-network
    depends_on:
      - database

  database:
    image: postgres:15-alpine
    container_name: myproject_db
    restart: unless-stopped
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=mydb
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
    networks:
      - myproject-internal

volumes:
  postgres_data:

networks:
  myproject-internal:
    driver: bridge
  proxy-network:
    external: true
```

---

## Etape 2: Creer la configuration Nginx

### 2.1 Creer le fichier de config HTTP (temporaire pour SSL)

```bash
nano ~/nginx-proxy-center/conf.d/myproject-http.conf
```

```nginx
# Configuration HTTP temporaire pour generation SSL
server {
    listen 80;
    server_name myproject.boaz-study.tech api-myproject.boaz-study.tech;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        set $frontend myproject_frontend;
        proxy_pass http://$frontend:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 2.2 Tester et recharger Nginx

```bash
docker exec nginx-proxy-central nginx -t
docker exec nginx-proxy-central nginx -s reload
```

---

## Etape 3: Demarrer le projet

```bash
cd /path/to/myproject
docker compose up -d --build
```

Verifier que les containers sont sur le bon reseau:
```bash
docker network inspect proxy-network
```

---

## Etape 4: Generer les certificats SSL

```bash
sudo docker run --rm \
  -v ~/nginx-proxy-center/certs:/etc/letsencrypt \
  -v ~/nginx-proxy-center/www:/var/www/certbot \
  certbot/certbot certonly \
  --webroot \
  --webroot-path=/var/www/certbot \
  --email admin@boaz-study.tech \
  --agree-tos \
  --no-eff-email \
  -d myproject.boaz-study.tech \
  -d api-myproject.boaz-study.tech
```

---

## Etape 5: Activer la configuration HTTPS

### 5.1 Creer le fichier de config HTTPS definitif

```bash
nano ~/nginx-proxy-center/conf.d/myproject.conf
```

```nginx
# =============================================================================
# PROJET: myproject
# Domaines: myproject.boaz-study.tech, api-myproject.boaz-study.tech
# =============================================================================

# Redirection HTTP vers HTTPS - Frontend
server {
    listen 80;
    server_name myproject.boaz-study.tech;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# Redirection HTTP vers HTTPS - API
server {
    listen 80;
    server_name api-myproject.boaz-study.tech;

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
    server_name myproject.boaz-study.tech;

    ssl_certificate /etc/letsencrypt/live/myproject.boaz-study.tech/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/myproject.boaz-study.tech/privkey.pem;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    location / {
        set $frontend myproject_frontend;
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
    server_name api-myproject.boaz-study.tech;

    ssl_certificate /etc/letsencrypt/live/myproject.boaz-study.tech/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/myproject.boaz-study.tech/privkey.pem;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    client_max_body_size 50M;

    location / {
        set $backend myproject_backend;
        proxy_pass http://$backend:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 90;
    }

    # WebSocket support (si necessaire)
    location /ws {
        set $backend myproject_backend;
        proxy_pass http://$backend:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 86400;
    }
}
```

### 5.2 Supprimer la config HTTP temporaire et recharger

```bash
rm ~/nginx-proxy-center/conf.d/myproject-http.conf
docker exec nginx-proxy-central nginx -t
docker exec nginx-proxy-central nginx -s reload
```

---

## Etape 6: Verification finale

```bash
# Test HTTPS frontend
curl -I https://myproject.boaz-study.tech/

# Test HTTPS API
curl -I https://api-myproject.boaz-study.tech/

# Test redirection HTTP -> HTTPS
curl -I http://myproject.boaz-study.tech/

# Verifier le certificat SSL
echo | openssl s_client -servername myproject.boaz-study.tech \
  -connect myproject.boaz-study.tech:443 2>/dev/null | \
  openssl x509 -noout -dates
```

---

## Commandes Utiles

### Voir les logs du proxy
```bash
docker logs nginx-proxy-central -f --tail 100
```

### Lister les projets connectes au proxy-network
```bash
docker network inspect proxy-network --format '{{range .Containers}}{{.Name}} {{end}}'
```

### Renouveler tous les certificats SSL
```bash
docker run --rm \
  -v ~/nginx-proxy-center/certs:/etc/letsencrypt \
  -v ~/nginx-proxy-center/www:/var/www/certbot \
  certbot/certbot renew
docker exec nginx-proxy-central nginx -s reload
```

### Backup des certificats
```bash
tar -czvf ~/backups/ssl-certs-$(date +%Y%m%d).tar.gz ~/nginx-proxy-center/certs/
```

---

## Troubleshooting

### Le container n'est pas accessible depuis le proxy

1. Verifier que le container est sur `proxy-network`:
```bash
docker inspect myproject_frontend | grep -A 20 "Networks"
```

2. Reconnecter manuellement si necessaire:
```bash
docker network connect proxy-network myproject_frontend
```

### Erreur "502 Bad Gateway"

1. Verifier que le container cible tourne:
```bash
docker ps | grep myproject
```

2. Verifier que le nom du container correspond a la config Nginx:
```bash
# Dans nginx.conf: set $frontend myproject_frontend;
# Le container doit s'appeler exactement: myproject_frontend
```

### Erreur certificat SSL

1. Verifier que les fichiers existent:
```bash
ls -la ~/nginx-proxy-center/certs/live/myproject.boaz-study.tech/
```

2. Regenerer si necessaire (voir Etape 4)

---

## Structure des fichiers

```
~/nginx-proxy-center/
├── docker-compose.yml      # Proxy central + Certbot
├── nginx.conf              # Config principale Nginx
├── DEPLOY-NEW-PROJECT.md   # Cette documentation
├── conf.d/
│   ├── transaction.conf    # Config transaction.boaz-study.tech
│   ├── boazstudy.conf      # Config old-site.boaz-study.tech
│   ├── housing.conf        # Config housing.boaz-study.tech
│   └── [nouveau].conf      # Ajouter ici les nouvelles configs
├── certs/                  # Certificats Let's Encrypt
│   └── live/
│       ├── transaction.boaz-study.tech/
│       ├── housing.boaz-study.tech/
│       └── [nouveau]/
└── www/                    # Challenge ACME pour renouvellement
```

---

*Documentation creee le 2025-12-11*
*Architecture: Nginx Proxy Central avec Let's Encrypt*
