Criar container

docker pull rocker/rstudio

docker run -d --name rstudio -p 8787:8787 -e PASSWORD=123456 -v "D:\your_path_here e R:/home/rstudio" rocker/rstudio

Abra o navegador e entre em:
RStudio Server
**http://localhost:8787**

Credenciais padrão:
- Usuário: rstudio
- Senha: 123456