# Controle de Vendas

App simples de controle de vendas para usar no celular: clientes, vendas, valores a receber, pagamentos, lucro, custo das mercadorias, estoque, perdas e avisos.

É um app web instalável (PWA). Funciona sem internet depois de instalado, e os dados ficam guardados apenas no próprio celular (nada é enviado para servidor). Por isso, use o backup nas configurações de vez em quando.

## Instalar no Android

1. Abra o link do app no Chrome.
2. Toque no menu (⋮) e em "Adicionar à tela inicial" ou "Instalar app".
3. Abra pelo ícone "Vendas" na tela inicial.

## Arquivos

- `index.html`: o app inteiro (telas, cálculos e estilo)
- `manifest.json`: nome, cores e ícones do app instalado
- `sw.js`: guarda o app no celular para funcionar sem internet; ao publicar uma versão nova, aumente o número em `CACHE`
- `icons/`: ícones
