## Bem Vindo ao manual de configuração de ambiente Buscamed-web!

Nas sessões abaixo serão explicado os procedimentos para instalação dos ambientes de desenvolvimento.

## Instalando o GIT e Clonando o repositório

* Realize o download e faça a instalação do [GIT](https://git-scm.com/).
* Através do terminal configure o seu nome e email utilizando os comandos:
> $ git config --global user.name "seu_nome"

> $ git config --global user.email seu_email@exemplo.com
* Crie uma pasta onde deseja armazenar o projeto.
* Através do terminal navegue até a pasta criada anteriormente e digite "**git init**" para iniciar um repositório git.
* Agora você já pode clonar o projeto usando o seguinte comando:
> git clone https://github.com/eniltonangelim/buscamed.git
* se o repositório foi clonado com sucesso você receberá uma mensagem como esta:

`Cloning into 'buscamed'...`
`remote: Counting objects: 1111, done.`
`remote: Compressing objects: 100% (391/391), done.`
`Rremote: Total 1111 (delta 140), reused 0 (delta 0), pack-reused 714eceiving obj`
`Receiving objects: 100% (1111/1111), 11.31 MiB | 471.00 KiB/s, done.`

`Resolving deltas: 100% (474/474), done.`


Agora vamos seguir em frente com a configuração dos ambientes do Front/Back-end! :nut_and_bolt:

## Ambiente Front-End.

* Realize o download e instalação da versão LTS do [NodeJS](https://nodejs.org/en/).
* Entre pelo terminal na pasta **front-end/buscamed** e digite "**npm install**" para instalar as dependências do projeto.
* Agora vamos instalar o [Angular CLI](https://github.com/angular/angular-cli), para isto digite no terminal o comando "**npm install -g @angular/cli**".
* Após o CLI do Angular ser instalado podemos iniciar o servidor digitando o comando "**ng server start**".
Será feito o build dos módulos e o servidor será iniciado, após isto você poderá acessar a aplicação através das URL:

[Buscamed](http://localhost:4200/buscamed)

[Farmácias](http://localhost:4200/farmacias)

## Ambiente Back-End

* Realize o download e instalação do [STS](https://spring.io/tools) (Spring Tool Suite).

* Realize o download e instalação do [mySQL Community server](https://dev.mysql.com/downloads/mysql/).

* Crie o **banco buscamed_db** e mantenha os seguintes dados de conexão -> **user:root | password:root**.

* Abra a classe **BuscamedWebApplication.java** e clique na seta de inicio e selecione "**run as spring boot app**".

inicio_app

**Após isto o servidor deve estar iniciado e pronto para os testes!**
![.](https://camo.githubusercontent.com/8c99158ebcd39114aa005a41620a98ed7ded3fe7/687474703a2f2f692e696d6775722e636f6d2f5a6650687478562e706e67)

https://drive.google.com/drive/folders/0B7349m4B_11qcEQ4bkh4MHhuYnc
