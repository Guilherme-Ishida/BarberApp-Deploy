1) Identificação do projeto

BarberApp — Pacote de Deploy (Docker Compose)
Este pacote sobe o ambiente completo do BarberApp usando apenas Docker Compose e um arquivo de variáveis de ambiente.

Serviços:

MySQL

auth-service

user-service

schedule-service

frontend

2) Imagens Docker utilizadas (Docker Hub) e tags

As imagens são baixadas automaticamente ao executar o Docker Compose.

Auth Service: kiria625/barberapp-auth:v1

User Service: kiria625/barberapp-user:v1

Schedule Service: kiria625/barberapp-schedule:v1

Frontend: kiria625/barberapp-frontend:v1

3) Arquivos necessários (baixar deste Release)

Baixe os arquivos abaixo e coloque todos na mesma pasta (ex.: barberapp-deploy/):

docker-compose.deploy.yml

env.prod.example

init-db.sql


4) Pré-requisitos para rodar

Docker instalado

Docker Compose instalado (plugin do Docker)

Portas livres na máquina:

3000 (frontend)

8081 (user-service)

8082 (auth-service)

8083 (schedule-service)

5) Como subir o ambiente (comandos exatos)
5.1 Criar o arquivo de variáveis de ambiente

Na pasta onde estão os arquivos do release, execute:

cp env.prod.example .env.prod

5.2 Subir os serviços

Execute:

docker compose -f docker-compose.deploy.yml --env-file .env.prod up -d

5.3 Verificar se os containers estão rodando

docker ps

6) Testes mínimos para validação (endpoints e respostas esperadas)
6.1 Frontend

URL: http://localhost:3000/

Esperado: página do sistema carregar (HTTP 200)

6.2 Swagger (Documentação)

Verificar se as páginas abrem no navegador:

User Service: http://localhost:8081/swagger-ui/index.html

Esperado: Swagger UI abrir

Auth Service: http://localhost:8082/swagger-ui/index.html

Esperado: Swagger UI abrir

Schedule Service: http://localhost:8083/swagger-ui/index.html

Esperado: Swagger UI abrir

Health check (se existir no projeto)

Se vocês usam Spring Boot Actuator:

http://localhost:8081/actuator/health

http://localhost:8082/actuator/health

http://localhost:8083/actuator/health

Esperado: JSON com "status":"UP".