# [Vídeo aula (Lucas)](https://drive.google.com/file/d/1V7tyGrc7y0EBZF-TACR_lTgkuWYtuUSm/view?usp=sharing)
## Overview
A construção do aplicativo Healthway se dará com a união de algumas tecnologias, dentre elas as principais são o Node.js, com o qual será criado o backend da aplicação, e o Flutter, que será usado para construir a interface de usuário. A fim de facilitar o desenvolvimento integrado com essas duas tecnologias e promover a portabilidade do código, nós também iremos conteinerizar o nosso projeto com a ferramenta Docker. Este artigo tem como objetivo, portanto, auxiliar na instalação do docker e na preparação do ambiente de desenvolvimento usando essa ferramenta.

## Download e instalação do Docker
* Os usuários de Windows devem fazer o download da ferramenta [Docker Desktop](https://www.docker.com/products/docker-desktop/). Apenas com a instalação desse executável teremos à disposição todos os recursos do docker. Sempre que o usuário for utilizar o Docker por qualquer motivo deve primeiro executar o Docker Desktop, pois é ele que irá ligar a docker engine, que o princípio de funcionamento do Docker. A instalção do Docker Desktop segue os passos tradicionais de uma instalção no Windows. Ao final da instalação você pode verificar se ela foi bem sucedida digitando docker --version no terminal.
* Os usuários de Linux podem fazer o download do [Docker Desktop](https://docs.docker.com/desktop/setup/install/linux/) ou apenasa a [Docker Engine](https://docs.docker.com/engine/install/). Usualmente nas distros linux instalamos apenas a docker engine. Em distros baseadas no Debian basta rodar os seguintes comandos no terminal: 

 ```
# Configurando o repositório:
 sudo apt-get update
 sudo apt-get install ca-certificates curl
 sudo install -m 0755 -d /etc/apt/keyrings
 sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
 sudo chmod a+r /etc/apt/keyrings/docker.asc

# Adicionando o repositório às fontes do apt:
 echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

# Instalando a engine:
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Pode-se instalar a imagem hello-world para testar a instalação:
sudo docker run hello-world
```
Em distros não baseadas no Debian os comandos são distintos, mas o processo é similar.

## Sobre o docker compose
Quando nossa aplicação é formada por mais de uma imagem docker, nós utilizamos o docker compose para rodar as duas imagens juntas como uma única aplicação. É o que ocorrerá nesse projeto já que teremos uma imagem para o Node.js (backend) e outra imagem para o Flutter(frontend). Cada uma das partes do projeto terá seu próprio arquivo Dockerfile. Nesse arquivo estão as intruções para a criação das imagens docker. Criados esses arquivos Dockerfile o docker compose usará o conteúdo destes para criar uma imagem para toda a aplicação. O docker compose surge num projeto com a criação do arquivo docker-compose.yml na raiz do projeto e a execução do projeto com esse arquivo é a seguinte:

```docker compose up --build```

ps: o docker compose não era instalado junto com o Docker em versões mais antigas deste.

## Estruturando o projeto
1. Criamos uma pasta para ser a raiz do projeto
2. Dentro dela criamos uma pasta chamada backend.
3. Dentro da pasta backend criamos o projeto node com o comando: ```npm init -y```
4. De volta para a pasta raiz do projeto criamos o projeto flutter: ```flutter create app```
5. Na pasta backend e na pasta app teremos arquivos Dockerfile
6. Na raíz do projeto criaremos arquivo docker-compose.yml

## Estrutura do projeto
A estrutura final do projeto ficará aproximadamente assim:
```
projeto/
├── docker-compose.yml
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├──index.js
└── app/
    ├── Dockerfile
    └── lib/
        └── main.dart
```
## Vídeo com um exemplo de projeto
[Link](https://drive.google.com/file/d/1V7tyGrc7y0EBZF-TACR_lTgkuWYtuUSm/view?usp=sharing)