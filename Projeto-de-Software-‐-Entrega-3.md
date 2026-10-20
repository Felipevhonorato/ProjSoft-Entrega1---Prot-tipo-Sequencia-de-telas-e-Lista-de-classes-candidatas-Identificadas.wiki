Sistema: Plataforma "Minha Refeição"

Cenário de Uso: Assinar Plano de Refeições

Disciplina: Projeto de Software (Ciência da Computação - Universidade Presbiteriana Mackenzie)

Professora: Ana Claudia Rossi

Integrantes:

Daniel Henrique Carvalho — RA: 10736657

Felipe Sousa Vasques Honorato  — RA: 10735577

# Minha Refeição — Diagramas de Sequência e Classes de Projeto

**Caso de uso:** Assinar Plano de Refeições  
**Disciplina:** Projeto de Software — Mackenzie

Esta modelagem do **fluxo principal** foi dividida em três diagramas de sequência, como no exemplo de organização de Wiki fornecido, para preservar a legibilidade. As partes são **contínuas**: objetos como `assinatura:Assinatura` e `pedido:Pedido` não são recriados nas partes seguintes. Mantém-se um `ControladorAssinatura` e classes `<<boundary>>`, `<<entity>>` e `<<collection>>`.

> O modelo foi criado a partir do enunciado e do material de apoio; a Wiki externa foi usada como **referência de organização e notação**, não como fonte das regras do negócio. Conferir as telas definitivas do protótipo antes da entrega.

## Fluxo principal dividido em três partes

### Parte 1 — Identificação, plano e preferências (passos 1–9)

[**Abrir imagem completa em SVG**](01_identificacao_plano_preferencias/sequencia.svg) · [Baixar PNG](01_identificacao_plano_preferencias/sequencia.png) · [Editar fonte PlantUML](01_identificacao_plano_preferencias/sequencia.puml) · [Classes desta etapa](01_identificacao_plano_preferencias/classes_projeto.svg)

[![Diagrama de sequência — Parte 1](01_identificacao_plano_preferencias/preview.png)](01_identificacao_plano_preferencias/sequencia.svg)

### Parte 2 — Cardápio, escolhas e endereço (passos 10–22)

[**Abrir imagem completa em SVG**](02_cardapio_pedido_endereco/sequencia.svg) · [Baixar PNG](02_cardapio_pedido_endereco/sequencia.png) · [Editar fonte PlantUML](02_cardapio_pedido_endereco/sequencia.puml) · [Classes desta etapa](02_cardapio_pedido_endereco/classes_projeto.svg)

[![Diagrama de sequência — Parte 2](02_cardapio_pedido_endereco/preview.png)](02_cardapio_pedido_endereco/sequencia.svg)

### Parte 3 — Pagamento e confirmação (passos 23–32)

[**Abrir imagem completa em SVG**](03_pagamento_confirmacao/sequencia.svg) · [Baixar PNG](03_pagamento_confirmacao/sequencia.png) · [Editar fonte PlantUML](03_pagamento_confirmacao/sequencia.puml) · [Classes desta etapa](03_pagamento_confirmacao/classes_projeto.svg)

[![Diagrama de sequência — Parte 3](03_pagamento_confirmacao/preview.png)](03_pagamento_confirmacao/sequencia.svg)

## Diagrama de classes de projeto — Consolidado

[**Abrir diagrama de classes completo (SVG)**](classes_projeto_consolidado.svg) · [PNG em alta resolução](classes_projeto_consolidado.png) · [Código Graphviz editável](classes_projeto_consolidado.dot)

Para leitura mais clara, cada uma das três partes também possui um diagrama de classes focalizado nos participantes da etapa. O consolidado inclui as classes de suporte `Plano`, `Refeicao`, `PratoPrincipal`, `Acompanhamento` e `Sobremesa`.

## Fluxos alternativos

Os fluxos alternativos **FA1 — Código inválido**, **FA2 — Limite de refeições** e **FA3 — Pagamento não autorizado** continuam como cenários de exceção separados na entrega original. Na sequência principal, as guardas indicam sua existência (`opt`, `loop`, `alt`), sem detalhar todas as tentativas ou correções.

## Convenções e escolhas

- Setas contínuas: chamada de operação. Setas tracejadas: retorno ou criação (identificada por `«create»`).
- `«boundary»`: interação com Assinante, gateway SMS e gateway da operadora. `«control»`: coordenação do caso de uso. `«entity»`: informações do domínio. `«collection»`: catálogo de planos, catálogo de refeições e coleção de itens do pedido.
- `opt` protege o fluxo de código validado. `loop` representa repetição de itens. `alt` diferencia autorização e recusa de pagamento. Os caminhos de erro completos pertencem aos seus cenários FA1/FA2/FA3.
- Os métodos aparecem sem tipos de parâmetros e retorno, conforme solicitado pelo grupo. Os **nomes e parâmetros** foram mantidos para relacionar mensagens e operações das classes.
- O enunciado não define precisamente a regra de contagem de acompanhamentos e sobremesas no limite. O método `validarLimite` foi mantido de forma genérica e requer confirmação pelo protótipo/regra de negócio.
- `CartaoCredito` nesta modelagem representa dados **temporários** para autorização, não armazenamento permanente de informações sensíveis.

## Referências

- Enunciado *Serviço de Assinatura de Marmitas* (páginas 1–3).
- Material de apoio *Mais sobre Diagrama de Sequência* (páginas 1–10).
- [Wiki de exemplo para referência visual e organização](https://github.com/GiovaniCestari/N2---Entrega-3-Diagrama-de-Sequencia-e-Diagrama-de-Classes-de-Projeto/wiki/Entrega-N2-%E2%80%90-Modelagem-de-Projeto).


