# Recepto — Landing page

Landing page da **Recepto**: IA que ajuda clínicas de estética a responder novos contatos, qualificar o interesse e organizar o próximo passo no WhatsApp.

Página única, self-contained em [`index.html`](index.html) (HTML + CSS + JS inline, sem build). Mobile-first.

## Estrutura

```
index.html          # a página inteira
n8n/                # scripts de criação e hardening do workflow de leads
```

## Deploy

É um site estático. Basta servir os arquivos em qualquer host estático:

- **Vercel / Netlify / Cloudflare Pages** — conecte este repositório e faça o deploy (sem configuração de build).
- Ou copie `index.html` para qualquer servidor web.

## Observações

- O formulário envia os leads para um webhook n8n e só confirma sucesso após a persistência do lead.
- Os eventos do Meta distinguem início do formulário, demonstração no WhatsApp e lead confirmado.
- O número de WhatsApp presente nos CTAs é temporariamente um ambiente de demonstração. Atualize-o antes de publicar a versão comercial.
- Nenhum segredo fica no `index.html`: apenas IDs públicos (Pixel) e o número público de WhatsApp.
