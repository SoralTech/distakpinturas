# Distak Pinturas — Orçamento profissional

Arquivos do projeto:

- `index.html`: estrutura da tela e do modelo de impressão.
- `styles.css`: identidade visual, responsividade e layout A4 do PDF.
- `script.js`: itens, cálculos, rascunho local, envio para planilha e geração do PDF.
- `Code.gs`: código do Google Apps Script para registrar os orçamentos no Google Sheets.

## Configuração

1. Publique o conteúdo de `Code.gs` como Web App no Google Apps Script.
2. Defina o ID da planilha na constante `SPREADSHEET_ID`.
3. Copie a URL do Web App e cole na constante `APPS_SCRIPT_URL`, no início de `script.js`.
4. Abra `index.html` em um navegador ou publique a pasta em um servidor web.

Para gerar o documento, clique em **Gerar PDF** e escolha **Salvar como PDF**. Ative **Gráficos de plano de fundo** na janela de impressão para preservar o cabeçalho escuro e os destaques da marca.
