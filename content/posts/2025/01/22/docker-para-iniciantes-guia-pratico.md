---
title: Docker Para Iniciantes - Um Guia Prático
dateStarted: "2025-01-18T10:15:00-03:00"
date: "2025-01-22T11:20:00-03:00"
slug: docker-para-iniciantes-guia-pratico
tags:
  - docker
  - devops
  - tutorial
  - iniciantes
draft: false
---

# Docker Para Iniciantes - Um Guia Prático

Docker revolucionou a forma como desenvolvemos e deployamos aplicações. Se você ainda não sabe o que é Docker, este é o artigo perfeito para começar!

## O Que é Docker?

Docker é uma tecnologia de containerização que permite empacotar sua aplicação com todas as suas dependências em um container isolado.

### Vantagens do Docker

- **Consistência** - Mesma aplicação em dev, teste e produção
- **Portabilidade** - Funciona em qualquer lugar
- **Isolamento** - Evita conflitos de dependências
- **Escalabilidade** - Fácil de escalar

## Conceitos Principais

### 1. Image (Imagem)

Uma imagem Docker é como um "molde" ou "blueprint" para criar containers. Ela contém:

- Código-fonte
- Dependências
- Runtime
- Configurações

### 2. Container (Contêiner)

Um container é uma instância em execução de uma imagem. É como:

- Uma máquina virtual leve
- Um processo isolado
- Uma aplicação auto-contida

## Seu Primeiro Dockerfile

```dockerfile
FROM node:20

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

## Comandos Básicos

### Construir uma imagem

```bash
docker build -t minha-app:1.0 .
```

### Executar um container

```bash
docker run -p 3000:3000 minha-app:1.0
```

### Ver containers em execução

```bash
docker ps
```

### Ver todas as imagens

```bash
docker images
```

## Docker Compose

Para aplicações com múltiplos serviços, use docker-compose:

```yaml
version: '3'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - db
  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: senha
```

## Próximos Passos

1. Instale Docker na sua máquina
2. Crie seu primeiro Dockerfile
3. Aprenda Docker Compose
4. Explore Docker Networking
5. Estude Orquestração com Kubernetes

---

Docker pode parecer complexo no início, mas com prática, você verá como é poderoso! 🐳

Tem dúvidas? Deixe um comentário abaixo!
