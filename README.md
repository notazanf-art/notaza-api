# Notaza API - Deploy Template (Scaffold)

Esta é uma versão enxuta e segura para deploy da sua API Notaza no Render.
**IMPORTANTE:** Este scaffold contém endpoints placeholder. Substitua a lógica de assinatura XML,
integração SOAP com SEFAZ/UF, geração de PDF (DANFE) e integração com SMTP/WhatsApp pelo código final de produção.

## Arquivos importantes
- `index.js` - ponto de entrada do app (Express)
- `package.json` - dependências e scripts
- `swagger.json` - modelo de documentação (adicione seu swagger real)
- `.env.example` - exemplo de variáveis de ambiente

## Como usar localmente
```bash
npm install
npm start
```

## Variáveis de ambiente recomendadas (Render - Environment)
- NODE_ENV=production
- PORT=10000
- CERT_PFX (string base64 do .pfx)
- CERT_PASS (senha do pfx)
- SMTP_HOST
- SMTP_PORT
- SMTP_USER
- SMTP_PASS
- JWT_SECRET
- DB_URL (opcional)

## Deploy no Render - passos resumo
1. Crie um novo Web Service no Render e conecte ao repositório (ou faça upload do ZIP).  
2. Configure Build Command: `npm install && npm run build` (ou `npm install`)  
3. Configure Start Command: `npm start`  
4. Adicione ENV vars no painel do Render (CERT_PFX, CERT_PASS, SMTP_* etc.)  
5. Adicione Custom Domain `api.notaza.com.br` e siga instruções para apontar o CNAME na Hostinger.
6. Verifique e teste endpoints (`/health`, `/nfe/emitir`) via Postman/Swagger.

## Suporte
Depois que fizer o upload no Render, me envie o link do serviço (ex: https://notaza-api.onrender.com) para eu validar e finalizar ajustes.
