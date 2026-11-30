# Job Tracker ATS

Aplicação web estática para acompanhar candidaturas, adaptar currículos para sistemas ATS e validar aderência por palavras-chave — sem etapa de build e sem dependências externas no navegador (`localStorage` + importação/exportação CSV e JSON).

## Módulos

- **`index.html`:** painel com indicadores (total, enviadas, entrevistas, taxa), busca, visualização em lista ou kanban, alteração de status e backup CSV/JSON.
- **`builder.html`:** gera currículo em coluna única a partir de `data/profile.json` + descrição da vaga, reordenando competências por compatibilidade e exportando em PDF texto via impressão do navegador.
- **`checker.html`:** análise local (0–100) avaliando contato, seções padrão, correspondência de palavras-chave, verbos de ação, quantificação, tamanho e legibilidade para ATS.

## Executar localmente

```bash
npx serve .
# ou
python -m http.server 8000
```

## Testes

```bash
node test/smoke.js
```

## Automação opcional (`scripts/`)

O repositório também inclui scripts opcionais executados via CLI ou GitHub Actions (`.github/workflows/scrape.yml` e `watch.yml`):

- `scripts/scrape.mjs`: agrega vagas remotas de APIs públicas (Remotive, Arbeitnow e Adzuna BR via `ADZUNA_APP_ID` / `ADZUNA_APP_KEY`) em `data/auto-jobs.json`, filtradas por `scripts/scrape.config.json`.
- `scripts/bot_scrape/`: coletor auxiliar em Python usando Camoufox (opcional).
- `scripts/watch.mjs`: ranking periódico com envio opcional para bot do Telegram via `TELEGRAM_BOT_TOKEN` e `TELEGRAM_CHAT_ID` configurados em `scripts/.env`.

## Créditos

Layout single-column e regras de parseabilidade baseados nos conceitos de `BradySavarie/cv-builder` e `tooladda-online/ats-resume-checker`, implementados sem dependências em JS puro.
