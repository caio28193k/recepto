# Recepto — Landing page

Landing page da **Recepto**: IA que ajuda clínicas de estética a responder novos contatos, qualificar o interesse e organizar o próximo passo no WhatsApp.

O caminho principal é único: **landing → demonstração no WhatsApp → qualificação do dono/gestor → horários reais → reunião**, se houver fit. O formulário é apenas um caminho alternativo para registrar o contato antes de abrir a mesma conversa.

Página única, self-contained em [`index.html`](index.html) (HTML + CSS + JS inline, sem build). Mobile-first.

## Estrutura

```
index.html          # a página inteira
n8n/                # scripts de criação, hardening e deploy dos workflows Recepto
```

## Deploy

É um site estático. Basta servir os arquivos em qualquer host estático:

- **Vercel / Netlify / Cloudflare Pages** — conecte este repositório e faça o deploy (sem configuração de build).
- Ou copie `index.html` para qualquer servidor web.

## Observações

- O formulário envia os leads para um webhook n8n e só confirma sucesso após a persistência do lead; a confirmação mostra o caminho para continuar no WhatsApp.
- `n8n/deploy_agent.py` alinha o agente que demonstra, qualifica e agenda; o mesmo script corrige a duração do evento para 15 minutos. Use `inspect` antes de `apply`; use `deactivate` para manter a entrada do agente inativa sem apagar sua configuração.
- Os eventos do Meta distinguem início do formulário alternativo, início da demonstração/qualificação no WhatsApp e lead confirmado.
- O número de WhatsApp presente nos CTAs é temporariamente um ambiente de demonstração. Ele foi mantido como está e deve ser atualizado antes de publicar a versão comercial.
- Nenhum segredo fica no `index.html`: apenas IDs públicos (Pixel) e o número público de WhatsApp.
