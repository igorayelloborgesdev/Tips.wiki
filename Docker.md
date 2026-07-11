Docker commands 

**Sempre executar no Docker Quickstart Terminal**

Exemplo de acesso local - http://192.168.99.100:8025/

Remove all containers - (Remover todos os containers)
docker rm -f $(docker ps -a -q)

List all containers - (Listar todos os containers)
docker ps -a

Remover container - (Remove container)
docker rm -f sqlUserDB

Anexa um conatainer - (Attach container)
docker attach sqlUserDB

Inicializa um container - (Start container)
docker start -i 0772b5a00dee

Identificar ip - (Get ip)
docker-machine ip default

Logs
docker logs 2e739ebc41b9

Reiniciar container - (Restart container)
docker restart sql1

Criar container banco de dados - (Create sql server container)
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=Password-1234" -p 1433:1433 --name accounting -h accounting -d mcr.microsoft.com/mssql/server:2017-latest

Criar container ELK
sudo docker run -p 5601:5601 -p 9200:9200 -p 5044:5044 -it --name elk sebp/elk

Listar imagens
docker image ls

Parar container
docker stop mail

logs docker logs mail

Remover imagem
docker image rm cd5c77c3bcd8

Listar imagens
docker image ls

Listar máquinas virtuais
docker-machine ls

Criar máquina virtual
docker-machine create vm

Download Docker toolbox
https://github.com/docker-archive/toolbox/releases

Acessar Docker host
docker-machine ssh vm

Iniciar Máquina Virtual
docker-machine start vm

Parar Máquina Virtual 
docker-machine stop vm

Selecionar máquina virtual
eval "$(docker-machine env <NOME DA VM>)"

Criar máquina virtual
docker-machine create --driver virtualbox vm

Remover máquina virtual
docker-machine rm default

Aumentar max_map_count para elk
docker-machine create -d virtualbox --virtualbox-cpu-count=2 --virtualbox-memory=2048 --virtualbox-disk-size=50000 default
docker-machine ssh
sudo sysctl -w vm.max_map_count=262144

#### Copiar backup do sql
https://www.youtube.com/watch?v=XHKLi1sA4TY
docker cp 039c01cb6360:/var/opt/mssql/data/TesteBackup.bak c:\IGOR

### Imagens
SQL Server 2017: docker pull mcr.microsoft.com/mssql/server:2017-latest

ELK: docker pull sebp/elk

### Redirecionar porta

Virtual Box clique em configurações > Rede > Redirecionamento de portas
![image](https://user-images.githubusercontent.com/25869626/169192297-c3268313-f220-4d70-a0dd-f74290172433.png)

troque a regra de direcionamento
![image](https://user-images.githubusercontent.com/25869626/169192387-7305ea87-7fb8-4df7-8d49-45d4d8d91975.png)

### RabbitMQ
http://192.168.99.100:15672/

### Caminho WSL Docker
C:\Users\<username>\AppData\Local\Docker\wsl\data

docker-compose down
docker-compose up --build -d

### Instalar banco de dados SQL SERVER
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=Your_password123" -p 1433:1433 --name sqlserver -d mcr.microsoft.com/mssql/server

### REINICIAR CONATINER
docker stop fastapi
docker rm fastapi
docker build -t fastapi-app .
docker run --name fastapi --link sqlserver:sqlserver -p 80:80 -d fastapi-app

### Limpeza de cache
docker system prune -a

### Remover volumes não utilizados
docker volumes prune

### Monitorar o espaço usado por imagens e contêineres
docker system df

### Reduzir tamanho
diskpart
select vdisk file="C:\Users\<Nome Usuário>\AppData\Local\Docker\wsl\data\ext4.vhdx"
detach vdisk
compact vdisk

Excluir arquivos na pasta
C:\Users\<Usuário>\AppData\Local\Temp

### Limpar cache

C:\Users\igor8\AppData\Local\Docker\wsl\data

### Rodar script Docker Python

docker run --rm python:3.12 python --version

docker run --rm -v ${PWD}:/app -w /app python:3.12 python estudo.py

### Rodar Docker com Jupyter Notebook

docker run --rm -p 8888:8888 -v ${PWD}:/app -w /app python:3.12 bash -c "pip install jupyter && jupyter notebook --ip=0.0.0.0 --port=8888 --no-browser --allow-root"

## Copiar o token para acessar o ambiente

 To access the server, open this file in a browser:
        file:///root/.local/share/jupyter/runtime/jpserver-1-open.html
    Or copy and paste one of these URLs:
        http://c86568221ba9:8888/tree?token=c963aa896bc29a8605a1b729246a3219449df41e21ae936b
        http://127.0.0.1:8888/tree?token=c963aa896bc29a8605a1b729246a3219449df41e21ae936b
    The server is listening on all interfaces, so any hostname or IP of this machine will work.
[I 2026-07-11 21:18:21.512 ServerApp] Skipped non-installed server(s): basedpyright, bash-language-server, dockerfile-language-server-nodejs, javascript-typescript-langserver, jedi-language-server, julia-language-server, pyrefly, pyright, python-language-server, python-lsp-server, r-languageserver, sql-language-server, texlab, typescript-language-server, unified-language-server, vscode-css-languageserver-bin, vscode-html-languageserver-bin, vscode-json-languageserver-bin, yaml-language-server
