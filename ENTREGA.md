# :package: Entrega Final

## :computer: Como executar o projeto

Pré-requisitos
Node.js entre 22 e 26 (versão recomendada: 22, via nvm) e npm
Git
Navegador atualizado e conexão com a internet (fontes do Google)
Nenhum banco para instalar: o SQLite vem junto com o Strapi

1. Acessar o caminho api/strapi e executar nvm install
2. No arquivo .env.example estao as credenciais para copiar e colar no arquivo .env(Não há dados reais no projeto) que deve ser criado no mesmo diretório
3. Na raiz do projeto digitar ./miniserver para executar um binário responsavel por facilitar o redirecionamento de paginas se nao funcionar é por conta que a porta 5000
está ocupada entao em config.json na raiz do diretorio basta adicionar antes de "routes", "port": numerodaporta (em valor inteiro)
4. No diretório api/strapi executar npm run develop
5. Por padrão o site estará funcionando em http://0.0.0.0:5000/ e o strapi em http://localhost:1337/ 

## :key: Credenciais de acesso para teste

Para login como user:
usuario: user@user.com
senha: 123456

Para login como owner:
usuario: owner@owner.com
senha: 123456

Para login no strapi:
usuario: teste@teste.com
senha: Testeteste1

## :robot: Uso de ferramentas de Inteligência Artificial

Sim, Claude foi responsável por guiar fundamentalmente na manipulação da estética do site pelo uso de CSS e por
orientar em como trabalhar com a ferramenta Strapi e introduzir o conhecimento de integração

## :construction: Maiores dificuldades encontradas

A ausência de alguns combinados prévios fez com que no merge das branches houvesse grande quantidade de conflitos
A manipulação de CSS ficou bastante complicada de acordo como as necessidades surgiam
O mesmo vale para o entendimento do Strapi, a integração de sistemas torna o trabalho bem mais complexo dependendo das necessidades

## :warning: Limitações conhecidas

Visando ser de fato uma aplicação funcional, diversas funcionalidades mais avançadas como integração com WhatsApp e regras de negócio do
stakeholder como o funcionamento dos horários tiveram que ser omitidas dessa entrega

<!-- kit:fim-secoes-genericas -->

## :desktop_computer: Tecnologias e bibliotecas utilizadas

Front-end

HTML5, CSS3 e JavaScript puro (sem framework), em formato SPA com roteamento por hash e telas em template
CSS com variáveis, Grid e Flexbox
Google Fonts (Inter e Poppins)
fetch para consumir a API

Back-end

Strapi 5.62.0 (CMS headless em Node.js) com API REST sobre HTTP
Plugin users-permissions do Strapi: autenticação com JWT e papéis com permissões diferentes
SQLite via better-sqlite3 12.11.1 (banco em arquivo, sem servidor)

Ferramentas

Git/GitHub, nvm, npm, VS Code

