# Criar imagem SQL server

docker pull mcr.microsoft.com/mssql/server:2022-latest
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=P@ssw0rd!" -e "MSSQL_PID=Developer" -p 1433:1433 --name sqlserver -d mcr.microsoft.com/mssql/server:2022-latest

OU

# Step 1: Pull the SQL Server image
docker pull mcr.microsoft.com/mssql/server:2022-latest

# Step 2: Run the container
docker run -e "ACCEPT_EULA=Y" `
           -e "MSSQL_SA_PASSWORD=P@ssw0rd!" `
           -e "MSSQL_PID=Developer" `
           -p 1433:1433 `
           --name sqlserver `
           -d mcr.microsoft.com/mssql/server:2022-latest


# Conectar com o SQL Server no VS Code

Pressione Ctrl+Shift+P e digite MS SQL: Connect.
Escolha Create Connection Profile.
Preencha os campos:
Server name: localhost,1433
Authentication type: SQL Login
User name: sa
Password: a senha definida no contêiner (exemplo: P@ssw0rd!)
Database name: pode deixar vazio ou colocar master
Save password: escolha conforme sua preferência
Profile name: um nome para identificar essa conexão (ex: Docker-SQLServer)

# Fazer Backup e Restore do banco de dados

--Script SQL Server
BACKUP DATABASE AssetsIndicators
TO DISK = '/var/opt/mssql/AssetsIndicators.bak'
WITH INIT, STATS = 10;

--Script Power Shell
docker cp sqlserver:/var/opt/mssql/AssetsIndicators.bak D:\IGOR\AssetsIndicators.bak

Fazer Restore do banco de dados

--Script Power Shell
docker cp "D:\IGOR\AssetsIndicators.bak" sqlserver:/var/opt/mssql/AssetsIndicators.bak
docker exec sqlserver ls -lh /var/opt/mssql/AssetsIndicators.bak

--Script SQL Server
--Descobrir os nomes
RESTORE FILELISTONLY
FROM DISK = '/var/opt/mssql/AssetsIndicators.bak';

--Fazer restore
RESTORE DATABASE AssetsIndicators
FROM DISK = '/var/opt/mssql/AssetsIndicators.bak'
WITH
    MOVE 'AssetsIndicators'
    TO '/var/opt/mssql/data/AssetsIndicators.mdf',
    MOVE 'AssetsIndicators_log'
    TO '/var/opt/mssql/data/AssetsIndicators_log.ldf',
    REPLACE,
    STATS = 10;