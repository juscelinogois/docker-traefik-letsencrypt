NGINX com Docker

Este projeto utiliza **Docker Compose** para subir rapidamente um servidor ** WEB NGINX** com configuração personalizada.

Estrutura do projeto

docker-web/
docker-compose.yml
nginx.conf
html/
index.html

- **docker-compose.yml** → Define o serviço do NGINX.  
- **nginx.conf** → Arquivo de configuração do NGINX.  
- **html/index.html** → Página inicial servida pelo NGINX.  

Como executar

1. Clone este repositório:
   git clone https://github.com/juscelinogois/docker-web.git
   cd docker-web
   
2. Suba o container com:
   docker compose up -d
   
3. Acesse no navegador:
   http://localhost

4. Página inicial
   O projeto já inclui um index.html estilizado com CSS básico:

5. Observações
   Caso queira alterar a página, edite o arquivo html/index.html.
   Se precisar de configurações avançadas, ajuste o nginx.conf.
   
