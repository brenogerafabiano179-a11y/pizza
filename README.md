# Nonna Brasa — site modelo de pizzaria

Site de demonstração para apresentar a pizzarias e restaurantes. Arquivo único (`index.html`) + fotos em `img/`. Não precisa de build: publique a pasta como site estático (Vercel, Hostinger, Netlify).

## O que tem
- Topo imersivo (pizza girando, brasas, animações com GSAP)
- Cardápio estilo app de delivery: destaques, monte sua pizza por tamanho, até 2 sabores com busca, borda, adicionais e observação
- Carrinho com cupom, checkout em 3 etapas (entrega/retirada, dados, pagamento) e taxa por bairro
- Acompanhamento do pedido com linha do tempo e entregador
- Painel do lojista em `#admin` (PIN de demonstração: `1234`): pedidos, resumo do dia, cardápio, promoções, entrega e loja

## Observações
- Nome, preços, bairros e pedidos iniciais são de exemplo.
- Os dados ficam no navegador (localStorage). Para uso real com um cliente, ligar a um banco (ex.: Supabase) e a um meio de pagamento.
- Imagens: Freepik (crédito no rodapé).
