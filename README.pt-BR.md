# BoltUtil — API de pagamentos USDT / USDC

[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [Français](README.fr.md) · [हिन्दी](README.hi.md)

[**Participe da comunidade de desenvolvedores BoltUtil no Telegram**](https://t.me/boltutil_developers)

## Pagamentos em USDT e USDC, direto para sua carteira.

[![Loja de demonstração](.github/demo/pt-BR.svg)](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=pt-BR_website)

A navegação é gratuita. Os pagamentos usam fundos reais.

[Começar grátis](https://boltutil.com/pt/auth/register?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=pt-BR_start) · [Documentação API](https://boltutil.com/pt/developer-docs?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=pt-BR_docs) · [Preços](https://boltutil.com/pt/pricing?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=pt-BR_pricing)

BoltUtil é uma API de pagamentos em stablecoins com checkout hospedado e sem custódia para sites, SaaS e lojas WooCommerce. Seu servidor cria o pedido, e o cliente paga à carteira do comerciante. O serviço verifica a transferência e as confirmações antes de enviar um Webhook assinado. Não solicita chaves privadas ou frases de recuperação.

[↓ BoltUtil API · EN · 26 s (MP4)](https://raw.githubusercontent.com/boltutil/boltutil/main/assets/BoltUtil-API-EN-720p.mp4)

<details>
<summary>USDT · Pagar com carteira / Transferência manual</summary>

**Pedido simulado. Não envie fundos.**

| Pagar com carteira | Transferência manual |
|:---:|:---:|
| [![Pagar com carteira](assets/screenshot-3.jpg)](assets/screenshot-3.jpg) | [![Transferência manual](assets/screenshot-4.jpg)](assets/screenshot-4.jpg) |

| Confirmando | Pagamento confirmado |
|:---:|:---:|
| [![Confirmando](assets/screenshot-5.jpg)](assets/screenshot-5.jpg) | [![Pagamento confirmado](assets/screenshot-6.jpg)](assets/screenshot-6.jpg) |

</details>

[**Explore o checkout com USDT e USDC na loja de demonstração ↗**](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=pt-BR_website) · A navegação é gratuita. Os pagamentos usam fundos reais.

## Redes e novidades

Uma integração cobre seis redes e onze combinações de ativo/rede. TRON aceita USDT. Ethereum, Polygon PoS e Solana aceitam USDT e USDC nativo. BNB Smart Chain aceita USDT e Binance-Peg USDC. Base aceita Bridged USDT e USDC nativo. As rotas precisam estar ativadas pelo serviço e ter uma carteira receptora ativa. Tokens nativos, bridged e vinculados não são intercambiáveis; use o contrato ou mint do pedido. Base usa confirmação L2 por padrão e atualiza o pedido quando os requisitos configurados são atendidos. O modo estrito aguarda a finalidade L1. O tempo depende da rede e do serviço; não há prazo fixo garantido.

## Carteira conectada ou transferência manual

O checkout preenche endereço, rede e valor exato. O cliente conecta a carteira, confere e confirma. Transferência manual, QR e cópia de endereço continuam disponíveis. As opções incluem MetaMask, OKX Wallet, Trust Wallet, Phantom, TronLink, Bitget Wallet, Binance Wallet, TokenPocket, SafePal e Coinbase Wallet, conforme rede e dispositivo. Algumas abrem o pedido no navegador do aplicativo; nem todas oferecem pareamento remoto por QR. Conectar não envia fundos. O primeiro uso pode exigir desbloqueio, autorização ou troca de rede, além de moeda nativa para taxas.

## Comece a integrar

1. Crie a conta, ative endereços de recebimento e gere uma API Key LIVE.
2. Configure um Webhook HTTPS na mesma conta; mantenha o segredo no servidor.
3. Crie o pedido e redirecione para o `checkoutUrl` retornado.
4. Exiba `payment.amount` sem arredondar. O valor pode mudar ligeiramente para distinguir pedidos simultâneos.
5. Valide assinatura, timestamp, pedido, token, rede e estado confirmado. A entrega deve ser idempotente.

A API aceita valores a partir de 1 com até seis casas decimais. Os exemplos em Node.js, Python, PHP, Go, Java e C# mantêm USDT como padrão; adapte a combinação autorizada. OpenAPI e Postman estão disponíveis.

## WooCommerce, planos e suporte

O plugin v0.6.3 está publicado no diretório do [WordPress.org](https://wordpress.org/plugins/boltutil-payments-for-woocommerce/). Requer WordPress 7.0+, PHP 7.4+, WooCommerce 11.1+, HTTPS, loja em USD e conta BoltUtil. Permite escolher moeda e rede e verifica o Webhook assinado e o status antes de concluir o pedido; retornar à loja não comprova o pagamento. Não oferece cotação de câmbio em tempo real. Instale pelo WordPress.org ou pelo ZIP versionado do GitHub Releases. As compras da demonstração usam dinheiro real.

O pagamento de faturas, o checkout clássico e o Checkout Blocks compartilham o cartão BoltUtil, os ícones originais e o seletor USDT/USDC.

Há uma cota gratuita diária e planos sem limite diário de pedidos. Consulte os limites, benefícios e preços atuais no site oficial; taxas de rede são separadas. Pagamentos insuficientes, tardios ou ambíguos precisam de análise. BoltUtil não é uma exchange nem converte automaticamente para moeda fiduciária.

Este repositório contém documentação e exemplos sob MIT; a plataforma de produção é proprietária. O plugin usa GPLv2 ou posterior. Marcas não representam endosso. A documentação inglesa e a referência API são a base técnica. Não publique credenciais; siga SECURITY.md para vulnerabilidades.

[Guia USDC](https://boltutil.com/pt/docs/usdc-integration?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=pt-BR_readme) · [Guia Base](https://boltutil.com/pt/docs/base-integration?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=pt-BR_readme) · [Plugin WooCommerce](https://github.com/boltutil/boltutil-payments-for-woocommerce) · [Demo ao vivo](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=pt-BR_website)

[Suporte e exemplos](examples/README.md) · [OpenAPI](openapi.yaml) · [Postman](postman/BoltUtil.postman_collection.json) · [Discussions](https://github.com/boltutil/boltutil/discussions) · [support@boltutil.com](mailto:support@boltutil.com) · [X: @heyharryzhang](https://x.com/heyharryzhang) · [English](README.md)
