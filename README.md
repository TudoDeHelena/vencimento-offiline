# Gerenciador de Clientes PWA — versão LocalStorage

Esta versão roda sem Google Sheets e salva todos os dados no `localStorage` do navegador/aparelho.

## Como usar

1. Abra `index.html` em um navegador moderno.
2. Os clientes cadastrados ficam salvos somente neste navegador.
3. Para fazer backup ou passar para outro aparelho, use:
   - **📤 Exportar Tudo** para baixar um JSON;
   - **📥 Importar JSON** para restaurar em outro navegador/aparelho.

## Importante

- Não precisa configurar Google Sheets.
- Não envia dados para planilha nem para servidor.
- Ao limpar dados do navegador, trocar de aparelho ou desinstalar o app, os dados podem ser perdidos se você não exportar o JSON.
- Para PWA/offline, hospede a pasta em HTTPS ou rode localmente com:
  ```bash
  python -m http.server 8000
  ```

## Arquivos principais

- `index.html`: estrutura da aplicação.
- `style.css`: visual responsivo.
- `app.js`: lógica de cadastro, filtros, ações, WhatsApp, configurações e LocalStorage.
- `manifest.json`: metadados do app instalável.
- `service-worker.js`: cache offline.
