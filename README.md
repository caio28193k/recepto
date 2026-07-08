# Recepto — Landing page

Landing page da **Recepto**: IA que atende, qualifica e agenda os leads de clínicas de estética no WhatsApp.

Página única, self-contained em [`index.html`](index.html) (HTML + CSS + JS inline, sem build). Mobile-first.

## Estrutura

```
index.html          # a página inteira
prints/             # provas reais (WebP otimizados) usados na página
```

## Deploy

É um site estático. Basta servir os arquivos em qualquer host estático:

- **Vercel / Netlify / Cloudflare Pages** — conecte este repositório e faça o deploy (sem configuração de build).
- Ou copie `index.html` + `prints/` para qualquer servidor web.

## Observações

- O formulário envia os leads para um webhook (n8n) e dispara os eventos do Meta Pixel (PageView, Lead, Contact).
- Nenhum segredo fica no `index.html`: apenas IDs públicos (Pixel) e o número público de WhatsApp.
