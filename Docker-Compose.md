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

![image](https://github.com/user-attachments/assets/2256bb16-dcdd-4ae5-aef2-72944f611b9d)

docker-compose.yml
version: '3'
services: 
    core_api:
        build: .
        container_name: "core-api-container"
        ports: 
            - "8000:15400"
        volumes: 
            - ./app/:/app

dockerfile
FROM python:3.7
RUN pip3 install fastapi uvicorn
COPY ./app /app
CMD [ "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "15400" ]

main.py
from typing import Union

from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"Hello": "World"}


@app.get("/items/{item_id}")
def read_item(item_id: int, q: Union[str, None] = None):
    return {"item_id": item_id, "q": q}

Acesso
http://localhost:8000/
http://localhost:8000/docs

Build do container no terminal
docker-compose up --build

# Executar o Compose e conectar com a rede

docker compose -f docker-compose.debug.yml up -d --build
docker network connect back_assetsindicators_network sqlserver

docker compose -f docker-compose.debug.yml up -d --build

Conecte o VS Code

No VS Code:

Run and Debug → selecione:

Debug FastAPI - Docker

Depois pressione:

F5