# Portfólio · Thalles Oliveira

> **English:** personal portfolio styled as an interactive terminal, in Portuguese and English. Type commands such as `help`, `projects` or `contact`, or use the shortcut buttons. Plain HTML, CSS and JavaScript, deployed on Vercel.

Site pessoal de Thalles Oliveira, desenvolvedor e co-fundador da [Zentra](https://www.zentrasistemas.com.br/), no formato de um terminal interativo.

**No ar:** https://thalles-oliveira.vercel.app

## Como funciona

- Ao abrir, o terminal "digita" sozinho a apresentação: quem sou, experiência, projetos, formação e contato (clique em qualquer lugar para pular a animação)
- Depois dá para digitar comandos: `help`, `sobre`, `experiencia`, `projetos`, `formacao`, `contato`, `curriculo`, `whatsapp` e `clear`, além de alguns escondidos para quem conhece terminal
- Botões de atalho embaixo da janela para quem prefere não digitar, incluindo o download do currículo
- Histórico de comandos com ↑ ↓ e autocompletar com Tab
- Português e inglês (botão EN/PT ou `lang en` / `lang pt`), e a escolha fica salva
- Currículo em PDF para baixar, em português e em inglês
- O essencial (apresentação, experiência e contato) já vem no HTML, então aparece mesmo sem JavaScript

## Acessibilidade, SEO e segurança

- Rótulos acessíveis nos controles, animação que não é lida letra por letra pelo leitor de tela e texto com contraste WCAG AA
- Respeita a opção do sistema de reduzir animações
- Prévia ao compartilhar o link (Open Graph), dados estruturados (schema.org), `robots.txt` e `sitemap.xml`
- Página 404 no mesmo estilo de terminal
- Cabeçalhos de segurança configurados no `vercel.json`

## Tecnologias

HTML, CSS e JavaScript puros, sem framework e sem etapa de build. Hospedado na Vercel, com deploy automático a cada push na `main`.

## Estrutura

```
index.html                      página completa (estilos e scripts embutidos)
404.html                        página de "não encontrado"
vercel.json                     cabeçalhos de segurança
robots.txt, sitemap.xml         orientação para os buscadores
curriculo-thalles-oliveira.pdf  currículo em português
resume-thalles-oliveira.pdf     currículo em inglês
og.jpg                          imagem de prévia ao compartilhar o link (1200 × 630)
foto.jpg                        foto de perfil, usada nos dados estruturados
zentra-mark.svg                 logo da Zentra
apple-touch-icon.png            ícone ao salvar o site na tela inicial do celular
```

## Rodar localmente

Abra o `index.html` no navegador, ou sirva a pasta:

```
npx serve .
```
