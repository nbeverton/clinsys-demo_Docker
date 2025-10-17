# ClinSys — Demo com Docker

Sistema de gestão para profissionais de saúde (psicologia, odontologia, fisioterapia, clínica médica), com backend em **Java 17 + Spring Boot 3**, **MySQL 8**, **JWT** e **frontend estático** servido por **Nginx**.  
Este repositório fornece a **demo em Docker** para avaliação sem instalar dependências locais.

> **Repositórios**
> - Backend: `https://github.com/ClinSys/clinsys`  
> - Frontend: `https://github.com/ClinSys/clinsys-frontend`

## Stack
- **API**: Java 17, Spring Boot 3.5.x, JPA/Hibernate, Validation, Security (JWT)
- **DB**: MySQL 8 (container, não exposto ao host)
- **Adminer**: GUI do banco (porta 8081)
- **Web**: Nginx servindo o frontend e proxando `/api` → API (porta 8082)
- **Orquestração**: Docker Compose

## Arquitetura
Browser ──> http://localhost:8082
 (Nginx)
 
└── / (arquivos do frontend)

└── /api/* ──proxy──> app:8080 (Spring Boot)

└── JDBC ──> db:3306 (MySQL, rede interna)

Adminer: http://localhost:8081

 (Server: db | User/Pass: clinsys/clinsys)

 ## Pré-requisitos
- Docker Desktop (ou Docker + Docker Compose)
- Ter o diretório do **frontend** no seu disco (este repo apenas referencia a pasta via `.env`)

## Como rodar
1. Copie o arquivo de exemplo e ajuste variáveis:
   ```bash
   cp .env.example .env
`
   Edite o .env e aponte FRONTEND_DIR para a pasta do frontend (caminho absoluto).

Ex.:
FRONTEND_DIR=/Users/<seu-usuario>/Projetos/clinsys-frontend

2. Suba os serviços:
   ```bash
    docker compose -f docker-compose.demo.yml up -d


3. Acesse:

- Frontend: http://localhost:8082


4. Criar um usuário ADMIN (se o banco subir vazio):
   ```bash
   curl -i -X POST "http://localhost:8080/api/auth/register" \
   -H "Content-Type: application/json" \
   -d '{"name":"Admin","email":"admin@demo.local","password":"123456","role":"ADMIN"}'


Depois faça login no http://localhost:8082
.

> Importante: o frontend deve chamar a API com caminho relativo (/api/...). O Nginx faz o proxy e evita CORS.


Reset da demo (reaplicar seed)
```bash
docker compose -f docker-compose.demo.yml down -v

docker compose -f docker-compose.demo.yml up -d
```


## Problemas comuns

- FRONTEND_DIR vazio: crie .env (o Compose lê .env, não .env.example) e informe caminho absoluto.

- CORS: se o front chamar http://localhost:8080, o navegador bloqueia. Use fetch('/api/...').

- connection refused ao navegar: verifique se web consegue atingir a API (proxy default.compose.conf) e se o serviço app está “healthy”.


## Segurança (demo)

- Banco não exposto ao host (sem ports no serviço db).

- JWT_SECRET fraco apenas para demo. Em produção, usar segredos externos e banco gerenciado.
