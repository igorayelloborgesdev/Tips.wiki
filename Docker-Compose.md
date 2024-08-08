# Python

Usando o docker com Python
- Execute o comando `docker-compose build` para construir a imagem do Docker
- Suba a imagem com `docker-compose up`
- Crie seus arquivos Python na pasta src
Execute os comandos
docker-compose run app python nome_do_arquivo.py primeiro_programa

Arquivo Dockerfile
FROM python:3.12
WORKDIR /app
COPY . src/app

Arquivo docker-compose.Yaml
version: '3'
services:
  app:
    build: .
    volumes:
      - ./mining:/app

# FastAPI
https://github.com/hellocoder2020/fastapi-demo-3/tree/main
https://fastapi.tiangolo.com/deployment/docker/#package-requirements