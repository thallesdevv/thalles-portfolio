# Portfólio · Thalles Oliveira

> **English:** personal portfolio in Portuguese and English. Each project is shown in its client's own colors, with real screenshots of the live sites. Plain HTML, CSS and JavaScript, deployed on Vercel.

Site pessoal de Thalles Oliveira, desenvolvedor e co-fundador da [Zentra](https://www.zentrasistemas.com.br/).

**No ar:** https://thalles-oliveira.vercel.app

## O que tem no site

- Projetos com capturas reais dos sites no ar, cada um na cor do próprio cliente: o cardápio digital da Sorvetes Rocha e a Zentra
- Experiência, competências e formação
- Contato por WhatsApp, e-mail, LinkedIn e GitHub
- Currículo em PDF, em português e em inglês
- Português e inglês no botão do topo; a escolha fica salva, e `?lang=en` abre direto em inglês

## Acessibilidade, SEO e segurança

- Todo o conteúdo já vem no HTML, então aparece mesmo sem JavaScript
- Link para pular direto ao conteúdo, foco visível no teclado, textos alternativos nas imagens e contraste WCAG AA
- Respeita a opção do sistema de reduzir animações
- Prévia ao compartilhar o link (Open Graph), dados estruturados (schema.org), `robots.txt` e `sitemap.xml`
- Página 404 no mesmo visual
- Cabeçalhos de segurança configurados no `vercel.json`

## Tecnologias

HTML, CSS e JavaScript puros, sem framework e sem etapa de build. Fonte Archivo (Google Fonts). Hospedado na Vercel, com deploy automático a cada push na `main`.

## Estrutura

```
index.html                      página completa (estilos e scripts embutidos)
404.html                        página de "não encontrado"
vercel.json                     cabeçalhos de segurança
robots.txt, sitemap.xml         orientação para os buscadores
curriculo-thalles-oliveira.pdf  currículo em português
resume-thalles-oliveira.pdf     currículo em inglês
projeto-*.jpg                   capturas dos projetos (computador e celular)
og.jpg                          imagem de prévia ao compartilhar o link (1200 × 630)
apple-touch-icon.png            ícone ao salvar o site na tela inicial do celular
zentra-mark.svg                 logo da Zentra
```

## Rodar localmente

Abra o `index.html` no navegador, ou sirva a pasta:

```
npx serve .
```
