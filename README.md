# Docker Compose - Landing Page

Projeto desenvolvido como parte de um desafio prático do **[Bootcamp WEX - End to End Engineering](https://www.dio.me/bootcamp/wex-end-end-engineering)**, oferecido pela [DIO](https://www.dio.me/).

## Sobre o projeto

O objetivo é utilizar Docker e Docker Compose para disponibilizar uma aplicação web em um ambiente containerizado, utilizando o servidor Apache HTTP Server.

Para atender ao desafio, foi escolhida uma landing page previamente desenvolvida com HTML, CSS e JavaScript. A aplicação foi incorporada ao ambiente Docker para ser servida pelo Apache, demonstrando a utilização de containers na execução de aplicações web.

## Tecnologias utilizadas

- Docker
- Docker Compose
- Apache HTTP Server
- HTML5
- CSS3
- JavaScript

## Como executar

**Pré-requisito:** Docker instalado e em execução.

1. Clone este repositório:

   ```bash
   git clone https://github.com/rennansilva16/docker-compose-landingpage-provavel-escritora.git
   ```

2. Acesse a pasta do projeto:

   ```bash
   cd docker-compose-landingpage-provavel-escritora
   ```

3. Inicie a aplicação:

   ```bash
   docker compose up -d
   ```

4. Acesse no navegador:

   ```text
   http://localhost:8080
   ```

Para encerrar a aplicação:

```bash
docker compose down
```

## Projeto original

A landing page utilizada neste desafio foi desenvolvida anteriormente e está disponível no repositório:

[Landing Page - Projeto Original](https://github.com/rennansilva16/landingpage-livro-provavel-escritora)

## Desenvolvido por

[Rennan Silva](https://github.com/rennansilva16)