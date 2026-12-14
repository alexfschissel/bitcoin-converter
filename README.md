# Bitcoin Agora — bitcoin-converter

Site educacional sobre Bitcoin com conversor de cotação em tempo real, publicado em https://bitcoin-converter-ten.vercel.app

## Stack

- HTML/CSS/JS estático (sem framework, sem etapa de build)
- Funções serverless em `api/` (Stripe, Supabase, alertas WhatsApp)
- Deploy no Vercel: branch `main` publica em produção; outras branches geram Preview

## Rodar localmente

Sirva a pasta raiz com qualquer servidor estático, por exemplo:

```bash
python3 -m http.server 8000
```

As rotas limpas (`/sobre`, `/privacidade`, `/termos`, `/contato`, etc.) são definidas em `vercel.json` e só funcionam no Vercel (ou com `vercel dev`); localmente, acesse os arquivos `.html` diretamente.

## Monetização

- Google AdSense (Auto Ads) — script nas páginas de conteúdo, `ads.txt` na raiz
- Links de afiliados: Binance, Bybit, Ledger, Kast
- E-book Bitcoin para Iniciantes (Hotmart)

## Páginas

- `index.html` — home, conversor e conteúdo educacional
- `converter-bitcoin-real.html`, `converter-bitcoin-dolar.html`, `quanto-vale-1-bitcoin.html` — páginas de cotação
- `inovacao.html` — inovações do Bitcoin
- `sobre.html`, `privacidade.html`, `termos.html`, `contato.html` — institucionais
