# Entrega 2 — Modelo de domínio corrigido

**Sistema:** Minha Refeição  
**Caso de uso:** UC01 — Assinar Plano de Refeições  
**Disciplina:** Projeto de Software — Universidade Presbiteriana Mackenzie  
**Professora:** Ana Claudia Rossi  
**Integrantes:** Daniel Henrique Carvalho — RA 10736657; Felipe Sousa Vasques Honorato — RA 10735577.


## Escopo e método

Modelo conceitual do cenário de contratação e da primeira entrega, incluindo as situações intermediárias e as tentativas de pagamento. Foram seguidas as etapas do roteiro A05: candidatos a classes, eliminação de termos técnicos ou redundantes, dicionário, atributos, associações, multiplicidades, relações todo-parte e refinamento.

`Sistema` é a plataforma inteira; não é uma classe do domínio. O antigo `Menu` foi substituído por `Cardapio`, conceito de oferta de alimentos, separado da interface de navegação e das escolhas que compõem o pedido. Não há telas, controladores, repositórios, métodos nem atributos de implementação do tipo lista neste modelo.

## Diagrama

![Modelo de domínio corrigido](https://github.com/user-attachments/assets/d939cbb6-56cc-486c-a3e3-d1b44b819300)

[Ampliar imagem](https://github.com/user-attachments/assets/d939cbb6-56cc-486c-a3e3-d1b44b819300)

## Correções relacionadas ao retorno da professora

| Observação | Correção e justificativa |
|---|---|
| Classes ausentes e classes de software indevidas | Inclusão de PlanoAssinatura, Pedido, ItemPedido, PreferenciaAlimentar, Cardapio, Pagamento e OperadoraCartaoCredito; retirada de Sistema e Menu como elementos de software. |
| Atributos concentrados em Assinatura/Menu | Quantidade, periodicidade e preço da oferta ficam em PlanoAssinatura; quantidade escolhida em ItemPedido; status e previsão de entrega em Pedido; valor, situação e autorização em Pagamento; endereço em Endereco. |
| Assinante–Assinatura restrita a 0..1 | Um assinante pode ter 0..* assinaturas, cada uma de exatamente um assinante. Não há restrição artificial de uma única contratação. |
| Assinante–Menu 1:1 | Removida. O cardápio é compartilhado; as escolhas do assinante aparecem no Pedido, por ItemPedido. |
| Sentido de leitura inconsistente | Associações com verbos, multiplicidades em ambas as pontas e triângulos de leitura. A tabela abaixo também explicita origem e destino de cada leitura. |
| Ausência de composição | Pedido compõe ItemPedido: cada item pertence exclusivamente a um pedido. Um pedido vazio em montagem é permitido; um pedido aprovado precisa atender às regras do plano. |
| Estrutura dos itens de cardápio inadequada | Refeicao representa cada opção concreta. ItemPedido liga a escolha à refeição e registra sua quantidade. Cardapio agrega refeições sem controlar sua existência independente. |
| Domínio confundido com projeto | Os métodos, fronteiras, controlador, coleções e serviços aparecem somente na entrega N2. |

## Dicionário das classes

| Classe | Conceito |
|---|---|
| Assinante | Pessoa identificada pelo celular que contrata planos e informa preferências. |
| PlanoAssinatura | Oferta de refeições, periodicidade, preço e limites de seleção. |
| Assinatura | Contratação de um plano por um assinante; conserva preço e periodicidade contratados. |
| PreferenciaAlimentar | Opção alimentar, como tradicional, vegetariana ou sem lactose. |
| Cardapio | Oferta vigente de refeições, independente das escolhas de um assinante. |
| Refeicao | Alimento oferecido: prato principal, acompanhamento ou sobremesa. |
| Pedido | Composição das refeições selecionadas para a primeira entrega. |
| ItemPedido | Seleção de uma refeição, com quantidade, pertencente exclusivamente a um pedido. |
| Endereco | Destino de entrega confirmado pelo assinante. |
| Pagamento | Tentativa de autorização; tentativas recusadas também são registradas. |
| CartaoCredito | Identificação do meio de pagamento; número completo e CVV são entrada transitória. |
| OperadoraCartaoCredito | Organização externa responsável pela autorização; representada conceitualmente no domínio. |

## Leitura das associações e multiplicidades

| Leitura (origem → destino) | Destinos por origem | Origens por destino | Tipo |
|---|---|---|---|
| Assinante contrata Assinatura | 0..* | 1 | Associação simples |
| Assinatura seleciona PlanoAssinatura | 1 | 0..* | Associação simples |
| Assinante informa PreferenciaAlimentar | 0..* | 0..* | Associação simples |
| Assinatura origina Pedido inicial | 1 | 1 | Associação simples |
| Assinatura entrega em Endereco | 0..1 | 0..* | Associação simples |
| Pedido contém ItemPedido | 0..* | 1 | Composição, losango em Pedido |
| ItemPedido seleciona Refeicao | 1 | 0..* | Associação simples |
| Cardapio oferece Refeicao | 0..* | 0..* | Agregação compartilhada, losango em Cardapio |
| PlanoAssinatura permite Refeicao | 0..* | 0..* | Associação simples |
| Refeicao atende PreferenciaAlimentar | 0..* | 0..* | Associação simples |
| Assinatura registra tentativas de Pagamento | 0..* | 1 | Associação simples |
| Pagamento utiliza CartaoCredito | 1 | 0..* | Associação simples |
| Pagamento é processado por OperadoraCartaoCredito | 1 | 0..* | Associação simples |

O endereço é opcional apenas durante a montagem; torna-se obrigatório antes de aguardar pagamento. Preferências podem estar vazias antes da etapa própria, mas pelo menos uma deve ser informada para prosseguir. O cardápio e os planos podem ser cadastrados antes da oferta; a pré-condição do caso de uso exige planos disponíveis e cardápio atualizado. A associação PlanoAssinatura–Refeicao materializa a disponibilidade por plano pedida no passo 10, sem inventar quais alimentos pertencem a cada oferta.

A associação 1:1 Assinatura–Pedido está explicitamente restrita ao **pedido inicial deste caso de uso**. O projeto não modela pedidos de ciclos posteriores. Cobranças recorrentes, cancelamento e manutenção do cardápio também ficam fora do cenário solicitado.

`ItemPedido` é uma classe de ligação reificada com quantidade e propriedade exclusiva de Pedido. Não é apresentada com a notação UML de classe associativa ligada por linha tracejada, nem duplicada como associação direta Pedido–Refeicao. Não se usa herança apenas para cumprir uma lista de símbolos: prato principal, acompanhamento e sobremesa são valores de `CategoriaRefeicao`, pois o cenário não descreve atributos ou comportamentos específicos que justifiquem subclasses. A mesma decisão é mantida em todos os diagramas.

`OperadoraCartaoCredito` é uma organização conceitual do negócio. Na sequência ela exerce o papel de ator externo; no projeto o `GatewayOperadora` representa a fronteira de comunicação. Esses três papéis não são confundidos.

## Tipos e invariantes

Ver [Regras e correspondência com o protótipo](Regras-e-prototipo). O diagrama usa atributos de negócio, sem repetir relacionamentos como chaves estrangeiras. UUID é apenas um identificador tipado; Decimal representa valor monetário sem arredondamento binário. Protocolo foi mantido como atributo opcional de Assinatura, porque o cenário só exige seu número.

## Referências

- Enunciado Projeto 2oSem2026, páginas 1–3, fornecido pelo grupo.
- A05 — Material de Apoio — Semana 08, páginas 1–2: método de construção.
- A04 — Diagrama de Classes e Associação, especialmente páginas 2, 6–10 e 20–27.
- Materiais de conceitos OO, objetos/classes e generalização/especialização fornecidos pelo grupo.
- Retorno da professora transcrito pelo grupo.
