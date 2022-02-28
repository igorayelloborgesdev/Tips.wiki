Docker commands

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
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=Password-1234" -p 1433:1433 --name accounting -h accounting -d mcr.microsoft.com/mssql/server:2017-lates

Listar imagens
docker image ls

Parar container
docker stop mail

logs docker logs mail

Remover imagem
docker image rm cd5c77c3bcd8

### Imagem servidor SMTP
docker pull bytemark/smtp
docker run --restart always --name mail -e RELAY_HOST=smtp.accounting.com -e RELAY_PORT=587 -e RELAY_USERNAME=igor@accounting.com -e RELAY_PASSWORD=teste12345 -d bytemark/smtp