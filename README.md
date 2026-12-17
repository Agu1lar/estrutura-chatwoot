# Acesso Chat

Atendimento em produção da Acesso Equipamentos, no WhatsApp e no site. Este repositório é só o mapa. Não inclui conversas, contatos, anexos, senhas nem a instalação completa do Chatwoot.

## Peças

O atendimento usa o Chatwoot com quatro serviços: a aplicação Rails, o Sidekiq, o Postgres e o Redis. Um proxy HTTPS fica na frente. O site não guarda a conversa. Ele só recebe um aviso quando a conversa muda.

```text
navegador
   │
   ▼
proxy HTTPS
   │
   ├── aplicação Rails
   ├── filas Sidekiq
   ├── Postgres
   └── Redis
   │
   └── aviso de evento ──► API do site
```

## Fluxo

1. O site abre a conversa e marca o clique.
2. O Chatwoot recebe a mensagem no canal já configurado.
3. Um webhook avisa a API do site.
4. A API liga o evento ao lead. O histórico da conversa permanece no Chatwoot.

## O que não entra aqui

- Código completo do Chatwoot
- Base de conversas e contatos
- Tokens, SMTP e segredos do proxy
