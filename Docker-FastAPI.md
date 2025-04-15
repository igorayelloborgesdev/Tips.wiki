Para debugar uma aplicação FastAPI no VSCode enquanto ela está rodando em um container Docker, você pode seguir os passos abaixo:

1. **Instale o `debugpy` no container**:
   Adicione o `debugpy` como dependência no seu projeto ou instale-o diretamente no container. Por exemplo, no seu `Dockerfile`, inclua:
   ```dockerfile
   RUN pip install debugpy
   ```

2. **Configure o `docker-compose` para expor a porta de debug**:
   Crie um arquivo `docker-compose.debug.yml` (ou modifique o existente) para expor a porta que o `debugpy` usará. Exemplo:
   ```yaml
   version: '3.4'
   services:
     fastapi-app:
       build:
         context: .
         dockerfile: Dockerfile
       volumes:
         - .:/app
       ports:
         - "8000:8000"
         - "5678:5678" # Porta para o debug
       command: ["python", "-m", "debugpy", "--wait-for-client", "--listen", "0.0.0.0:5678", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
   ```

3. **Configure o VSCode**:
   No VSCode, crie ou edite o arquivo `.vscode/launch.json` para incluir a configuração de debug remoto:
   ```json
   {
       "version": "0.2.0",
       "configurations": [
           {
               "name": "Python: Remote Attach",
               "type": "python",
               "request": "attach",
               "connect": {
                   "host": "localhost",
                   "port": 5678
               },
               "pathMappings": [
                   {
                       "localRoot": "${workspaceFolder}",
                       "remoteRoot": "/app"
                   }
               ]
           }
       ]
   }
   ```

4. **Inicie o container em modo de debug**:
   Use o comando:
   ```bash
   docker-compose -f docker-compose.debug.yml up
   ```

5. **Conecte o VSCode ao container**:
   No VSCode, vá até a aba "Run and Debug", selecione a configuração "Python: Remote Attach" e inicie o debug. Certifique-se de que os breakpoints estão configurados no código.

Para incluir seu script de automação no `Dockerfile`, você pode adicioná-lo como um arquivo independente e copiá-lo para dentro da imagem usando a instrução `COPY`. Abaixo está uma versão atualizada do seu `Dockerfile` que inclui o script `build_and_run.sh`:

1. Crie um arquivo de script chamado `build_and_run.sh` no mesmo diretório que o `Dockerfile` com os comandos que você quer executar:

```bash
#!/bin/bash

# Parar e remover o container existente
docker stop gemini
docker rm gemini

# Construir a imagem
docker build -t gemini-app .

# Executar o container
docker run --name gemini --link sqlserver:sqlserver -p 8003:8003 -d gemini-app
```

2. Atualize o `Dockerfile` para incluir e tornar o script executável:

```dockerfile
FROM tiangolo/uvicorn-gunicorn-fastapi:python3.8

WORKDIR /app

COPY . /app

# Instalações necessárias
RUN apt-get update && apt-get install -y unixodbc unixodbc-dev
RUN apt-get install -y curl
RUN curl https://packages.microsoft.com/keys/microsoft.asc | apt-key add -
RUN curl https://packages.microsoft.com/config/ubuntu/20.04/prod.list > /etc/apt/sources.list.d/mssql-release.list
RUN apt-get update && ACCEPT_EULA=Y apt-get install -y msodbcsql17

# Instalação de pacotes Python
RUN pip install pyodbc
RUN pip install debugpy

# Copiar o script para dentro do container
COPY build_and_run.sh /app/build_and_run.sh

# Tornar o script executável
RUN chmod +x /app/build_and_run.sh

# CMD padrão da imagem (se preferir executar o script automaticamente, altere o CMD abaixo)
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8003"]
```

3. (Opcional) Se você quiser que o script seja executado automaticamente toda vez que o container for iniciado, altere o último `CMD` do `Dockerfile` para chamar o script diretamente:

```dockerfile
CMD ["/app/build_and_run.sh"]
```

No entanto, lembre-se de que scripts como esses geralmente são executados no ambiente do **host**, fora do container, especialmente porque envolvem comandos Docker (`docker build`, `docker run`) que não são projetados para serem executados dentro de um container. Portanto, usar o script no host pode ser uma abordagem mais prática.

# Debugar e acessar banco de dados em container externo

* Alterar o docker compose
* docker network connect back_gemini_gemini_network sqlserver
* docker ps
* docker network ps
* docker exec -it back_gemini-fastapi-app-1 bash
* apt-get update && apt-get install -y telnet
* telnet sqlserver 1433

Resumo dos Passos Corretos:

* docker-compose -f docker-compose.debug.yml up --build -d
* docker-compose -f docker-compose.debug.yml up -d (para criar a rede e iniciar a API)
* docker network create metaai_network (criar rede Docker)
* docker network ls (listar redes)
* docker network connect gemini_network sqlserver (para conectar o container existente à rede)
* docker exec -it <nome_do_container_fastapi> bash (para entrar na API)
* telnet sqlserver 1433 (para testar a conexão)

Criar rede

* docker network create minha-rede
* docker network connect back_metaai_metaai_network sqlserver
* docker network connect back_metaai_metaai_network back_metaai-fastapi-app-1
* docker exec -it back_metaai-fastapi-app-1 ping sqlserver