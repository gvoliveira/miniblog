# Como usar este blog

Este guia tem duas partes: a primeira é para quem mantém este blog, e a segunda é para quem quer criar um blog próprio a partir deste modelo.

## Parte 1: Escrevendo e publicando

### Rodando localmente

**Pré-requisitos:** [Hugo Extended](https://gohugo.io/installation/) v0.158 ou superior e [Git](https://git-scm.com/) com suporte a submódulos.

```bash
# Clone com os submódulos (o tema é um submódulo Git)
git clone --recursive https://github.com/gvoliveira/miniblog.git
cd miniblog

# Se já clonou sem --recursive
git submodule update --init --recursive

# Servidor de desenvolvimento
hugo server --disableFastRender
```

O site fica disponível em [http://localhost:1313/miniblog/](http://localhost:1313/miniblog/).

Para gerar a versão de produção, use `hugo --gc --minify`. Os arquivos ficam em `public/`, que é ignorado pelo Git.

### Criando um post

```bash
hugo new content posts/meu-novo-post/index.md
```

Isso cria a pasta `content/posts/meu-novo-post/` com um `index.md`. Coloque as imagens do post na mesma pasta.

Exemplo de front matter:

```yaml
---
title: "Título do post"
date: 2026-10-02
draft: false
description: "Uma frase que resume o post (usada no SEO)."
tags: ["hugo", "git"]
categories: ["Tutoriais"]
lightgallery: true
---
```

Para inserir uma imagem:

```
{{< figure src="minha-imagem.png" alt="Descrição" caption="Legenda" >}}
```

### Publicando

O deploy é automático. A cada push na branch `main`, o GitHub Actions compila o site e publica no GitHub Pages. Depois de cerca de um minuto, a alteração aparece no site.

```bash
git add .
git commit -m "feat: novo post sobre X"
git push
```

## Parte 2: Criando seu próprio blog a partir deste modelo

### 1. Crie o seu repositório

Você pode usar este repositório como modelo ou fazer um fork. Para usar como modelo, o dono do repositório precisa marcá-lo como *Template repository* nas configurações.

### 2. Ajuste as configurações

- Em `hugo.toml`, troque `baseURL`, `title` e as informações de autor pelos seus.
- Substitua `static/avatar.png` e `static/favicon.ico` pelos seus arquivos.
- Remova os posts de exemplo de `content/posts/` e a página de `content/sobre/`, e escreva os seus.

### 3. Configure o GitHub Pages

Em **Settings → Pages**, em *Source*, escolha **GitHub Actions**. O workflow em `.github/workflows/` faz o resto.

### 4. Teste localmente

Siga as instruções da Parte 1 com o seu repositório.

### O que não reaproveitar

O código pode ser usado livremente pela licença MIT. Os textos e imagens autorais, porém, pertencem ao autor original. Ao criar o seu blog, substitua todo o conteúdo editorial.

### Tema

Este modelo usa o tema [LoveIt](https://github.com/dillonzq/LoveIt). Consulte a documentação do tema para opções de personalização.