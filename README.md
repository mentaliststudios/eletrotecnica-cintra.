# Eletrotécnica Cintra — site institucional

Site institucional responsivo para a Eletrotécnica Cintra, desenvolvido com React, TypeScript, Vite, Three.js / React Three Fiber, Framer Motion e Tailwind CSS.

## Desenvolvimento local

```bash
npm install
npm run dev
```

## Build de produção

```bash
npm run build
npm run preview
```

## Publicação na Cloudflare Workers

Este projeto publica o site como um **Worker com assets estáticos**, mantendo o padrão de endereço `.workers.dev`.

No painel Cloudflare, conecte o repositório GitHub ao Worker e configure o build:

- Root directory: `/`
- Build command: `npm run build`
- Deploy command: `npx wrangler deploy`
- Production branch: `main`

O arquivo `wrangler.jsonc` aponta os arquivos gerados em `dist` e configura o fallback de Single Page Application para as rotas do React Router. Não configure um arquivo `index.js` de Worker manual nem substitua o projeto por um template Hello World.

Para implantação manual, após autenticar o Wrangler com a conta Cloudflare:

```bash
npm install
npm run deploy
```

## Estrutura

- `src/App.tsx`: páginas, navegação, conteúdo institucional, formulário e modelo 3D.
- `src/index.css`: identidade visual, responsividade e animações.
- `public/robots.txt` e `public/sitemap.xml`: base de SEO técnico.
- `public/_redirects`: fallback de rotas para Cloudflare Pages.

## Antes de publicar

1. Substituir o símbolo provisório pelo logotipo original, se a oficina fornecer um.
2. Adicionar fotografias reais autorizadas à galeria.
3. Confirmar o domínio oficial e atualizar sitemap, robots e metadados Open Graph.
4. Conferir o ponto exato da oficina no mapa; atualmente a rota abre uma busca pelo endereço informado, sem afirmar cadastro comercial confirmado.
5. Confirmar as condições e abrangência da garantia antes de publicar eventual regulamento detalhado.

## Funcionalidades

- Seis páginas com navegação responsiva.
- Modelo 3D interativo de motor estilizado (arrastar para girar e zoom).
- Contato direto e botões de WhatsApp.
- Pré-avaliação que monta uma mensagem e abre o WhatsApp; fotografias devem ser anexadas pelo próprio cliente na conversa.
- FAQ, horário, endereço, rota via Google Maps e dados estruturados LocalBusiness.

O modelo 3D é uma representação visual estilizada, não um modelo técnico de um equipamento específico. A galeria permanece sem imagens de trabalhos até a oficina fornecer fotografias reais.

O domínio oficial ainda não foi informado; por isso, o sitemap permanece sem URLs absolutas e deve ser preenchido após a definição do domínio.
