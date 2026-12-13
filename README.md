# Cesta

App pessoal de compras da casa.

- Compras planejadas por dia, com itens adicionados aos poucos
- Modo mercado: marque o carrinho e registre quanto pagou
- Histórico de preços por produto, com o último preço pago já na lista
- Modelo de churrasco com quantidades por convidado
- Leitura do QR Code da nota fiscal (NFC-e)
- Leitura de etiqueta e de itens da nota por foto, com a sua chave de API (Resumo › Ajustes)
- Instalável como app (PWA) e funciona sem internet

Os dados ficam salvos no navegador do aparelho (localStorage). Use sempre o mesmo navegador.
A chave de API também fica só no aparelho e nunca vai para este repositório.

## Publicar no GitHub Pages

Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/ (root)` → Save.
O endereço fica `https://renanrapp-dev.github.io/cesta/`.
