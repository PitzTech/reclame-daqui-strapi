# 📦 Strapi + PostgreSQL + Redis (Docker)

Ambiente Docker com:

* Strapi (build local via Dockerfile)
* PostgreSQL 16
* Redis 7

---

# 🚀 Subir o ambiente

## 🔨 Build + start

```bash
docker compose up --build
```

## 🔄 Rodar em background

```bash
docker compose up -d --build
```

## 📋 Ver logs

```bash
docker compose logs -f
```

Ou apenas do Strapi:

```bash
docker compose logs -f strapi
```

---

# 🛑 Parar containers

```bash
docker compose down
```

---

# 💣 Apagar tudo (containers + volumes + imagens)

⚠️ Isso apaga banco, redis e tudo persistido.

```bash
docker compose down -v --rmi all --remove-orphans
```

Se quiser garantir limpeza total:

```bash
docker system prune -a --volumes -f
```

---

# 🔍 Ver o que está rodando

```bash
docker ps
```

Ver volumes:

```bash
docker volume ls
```

---

# 🗄️ Acessar o PostgreSQL

Banco está exposto na porta **5454**.

Exemplo via psql:

```bash
psql -h localhost -p 5454 -U strapi -d strapi
```

Ou conectar via DBeaver:

* Host: localhost
* Porta: 5454
* Database: strapi
* User: strapi
* Password: strapi123

---

# 🧠 Entrar dentro do container

Entrar no Strapi:

```bash
docker exec -it strapi sh
```

Entrar no Postgres:

```bash
docker exec -it strapi-postgres sh
```

---

# 🔄 Rebuild forçado

Se algo bugou e você quer rebuildar do zero:

```bash
docker compose down -v
docker compose build --no-cache
docker compose up
```

---

# 📁 Estrutura esperada

```
.
├── Dockerfile
├── docker-compose.yml
├── .env
├── src/
├── config/
└── public/
```
