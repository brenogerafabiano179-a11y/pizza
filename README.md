# Nonna Brasa — site modelo de pizzaria

Site de demonstração para apresentar a pizzarias e restaurantes. Arquivo único (`index.html`) + fotos em `img/`. Não precisa de build: publique a pasta como site estático (Vercel, Hostinger, Netlify).

## O que tem
- Topo imersivo (pizza girando, brasas, animações com GSAP)
- Cardápio estilo app de delivery: destaques, monte sua pizza por tamanho, até 2 sabores com busca, borda, adicionais e observação
- Carrinho com cupom, checkout em 3 etapas (entrega/retirada, dados, pagamento) e taxa por bairro
- Acompanhamento do pedido com linha do tempo e entregador
- Área da equipe em `#admin`, cada pessoa com seu PIN e sua tela:
  - Dono (`1234`): tudo + resumo do dia com tempo por etapa, equipe, metas, cardápio, promoções, bairros e loja
  - Atendente Paula (`1111`): aceitar/recusar pedidos, confirmar Pix, despachar entregas
  - Cozinha Rafa (`2222`): tela da cozinha com cronômetro e meta por etapa
  - Entregadores Carlos (`3333`), Juliana (`4444`), Pedro (`5555`): app para pegar pedidos, cobrar e marcar entregue
- Fluxo do pedido: recebido → confirmado → no forno → pronto → saiu para entrega → entregue (cada etapa registra hora e quem fez)

## Observações
- Nome, preços, bairros e pedidos iniciais são de exemplo.
- Os dados ficam no navegador (localStorage). Para uso real com um cliente, ligar a um banco (ex.: Supabase) e a um meio de pagamento.
- Imagens: Freepik (crédito no rodapé).
