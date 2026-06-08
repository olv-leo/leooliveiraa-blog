# Blog do Leonardo Oliveira

Blog pessoal sobre **desenvolvimento web**, **boas práticas** e **tecnologia**,
construído com [Quartz v5](https://quartz.jzhao.xyz/).

## Estrutura

Todo o conteúdo do blog vive em `content/` (diretório padrão do Quartz):

```
content/
├── index.md            # Página inicial (lista os últimos posts)
├── archive.md          # Arquivo com todos os posts por data
├── posts/              # Posts PUBLICADOS, organizados por ano/mês/dia
│   └── 2025/
│       └── 01/
│           ├── 15/bem-vindo-meu-blog.md
│           ├── 20/tendencias-desenvolvimento-web-2025.md
│           └── ...
├── drafts/             # RASCUNHOS (draft: true, nunca publicados)
└── templates/          # Modelos (ignorados na build)
    └── POST_TEMPLATE.md
```

As pastas `ano/mês/dia` espelham a data de publicação e entram na URL final:
`content/posts/2025/01/15/bem-vindo-meu-blog.md` → `/posts/2025/01/15/bem-vindo-meu-blog`.

> A pasta `docs/` contém a documentação do próprio Quartz e **não** faz parte do
> blog — não coloque posts ali.

## Fluxo de escrita: rascunho → publicado

O blog separa rascunhos de posts publicados em duas pastas:

- `content/drafts/` — onde você escreve. Use sempre `draft: true`.
- `content/posts/` — apenas posts prontos e publicados.

O plugin `remove-draft` (já habilitado em `quartz.config.yaml`) **remove da build
qualquer arquivo com `draft: true`**, então rascunhos nunca vão ao ar nem aparecem
no explorer/grafo — mesmo que fiquem esquecidos na pasta.

### 1. Comece um rascunho

Crie `content/drafts/<slug>.md` a partir de `content/templates/POST_TEMPLATE.md`:

```yaml
---
title: Título do Post
date: "2025-01-28T09:15:00-03:00"
slug: titulo-do-post
tags:
  - tag1
  - tag2
draft: true
---
```

- `slug` define o último segmento da URL.
- `date` controla a ordenação e a pasta de publicação (ano/mês/dia).

> Para pré-visualizar o rascunho localmente, troque `draft: false`
> temporariamente — só lembre de voltar para `true` enquanto não publicar.

### 2. Publique

Quando estiver pronto:

1. Mude `draft: true` → `draft: false`.
2. Mova o arquivo para a pasta da data: `content/posts/<ano>/<mês>/<dia>/<slug>.md`
   (ex.: `content/posts/2025/01/28/<slug>.md`).
3. Adicione o link em `content/index.md` e `content/archive.md`.

## Rodando localmente

```bash
npm install
npx quartz plugin install   # instala os plugins declarados em quartz.config.yaml
npm run serve               # build + servidor local com hot-reload
```

O site fica disponível em `http://localhost:8080`.

Outros comandos úteis:

| Comando            | Descrição                                  |
| ------------------ | ------------------------------------------ |
| `npm run build`    | Gera o site estático em `public/`          |
| `npm run serve`    | Build + servidor local com hot-reload      |
| `npm run check`    | Checagem de tipos e formatação             |
| `npm run format`   | Formata os arquivos com Prettier           |

## Configuração

Personalizações ficam em:

- `quartz.config.yaml` — título, idioma (`pt-BR`), cores, plugins e rodapé.
- `quartz/styles/custom.scss` — ajustes visuais sobre o tema padrão.

## Deploy

`npm run build` gera a pasta `public/`, que pode ser publicada em qualquer host
estático (GitHub Pages, Cloudflare Pages, Netlify, etc.). Lembre-se de manter
`baseUrl` em `quartz.config.yaml` apontando para o domínio final.

---

Construído com [Quartz](https://quartz.jzhao.xyz/) · MIT License
