# Entrega N2 — Diagramas de sequência e classes de projeto

**Sistema:** Minha Refeição  
**Caso de uso:** UC01 — Assinar Plano de Refeições  
**Disciplina:** Projeto de Software — Universidade Presbiteriana Mackenzie  
**Professora:** Ana Claudia Rossi  
**Integrantes:** Daniel Henrique Carvalho — RA 10736657; Felipe Sousa Vasques Honorato — RA 10735577.


## Organização

Este trabalho parte do [domínio corrigido](Entrega-2-Modelo-de-dominio-corrigido). O fluxo principal está dividido em cinco interações contínuas, seguido de três fluxos alternativos. **Cada interação tem seu diagrama de classes correspondente e sua tabela de mensagens.** Os mesmos objetos continuam entre partes: a assinatura e o pedido criados em UC01.2 não são recriados nas partes seguintes.


Ator principal: Assinante. Ator secundário: Operadora de Cartão de Crédito. Pré-condição: planos disponíveis e cardápio atualizado. Pós-condição de sucesso: dados validados, plano e periodicidade definidos, preferências e seleção registradas, endereço armazenado, pagamento confirmado, pedido aprovado e assinatura ativa.

## Diagramas por interação

| Página | Passos do enunciado | Conteúdo |
|---|---|---|
| [Identificação por SMS](UC01-01) | 1–5 | Celular informado e código correto. A validação incorreta é detalhada no Fluxo alternativo 1. |
| [Plano e preferências](UC01-02) | 6–9 | Selecionar oferta e registrar preferências. Cria Assinatura e Pedido uma única vez. |
| [Cardápio e seleção](UC01-03) | 10–19 | Pratos principais, acompanhamentos e sobremesas, nesta ordem; resumo final. Fluxo alternativo 2 detalha o excesso de quantidade. |
| [Resumo e endereço](UC01-04) | 19–24 | Confirmar resumo, informar endereço e passar a Aguardando Pagamento. |
| [Pagamento e confirmação](UC01-05) | 25–32 | Autorizar pela operadora, registrar resultado, ativar assinatura e aprovar pedido. Fluxo alternativo 3 trata recusa. |
| [Fluxo alternativo 1 — Código inválido](UC01-06) | Fluxo alternativo 1, vinculado a 3–4 | Permitir correção; no terceiro erro bloquear o desafio e solicitar novo código. Reenvio invalida o anterior e reinicia tentativas. |
| [Fluxo alternativo 2 — Quantidade acima do limite](UC01-07) | Fluxo alternativo 2, vinculado a 10–18 | Rejeitar a alteração antes de modificar o pedido, informar limite e permitir desmarcar/ajustar a seleção. |
| [Fluxo alternativo 3 — Pagamento recusado](UC01-08) | Fluxo alternativo 3, vinculado a 26–27 | Registrar cada recusa, permitir mesmo ou outro cartão; aprovação retorna ao principal e desistência encerra sem ativação. |


## Diagramas de sequência

As partes abaixo continuam a mesma contratação. Cada título leva à página com a tabela de mensagens e as classes correspondentes.

### 1. Identificação por SMS

![Identificação por SMS](https://github.com/user-attachments/assets/a6c94996-ac83-4d7b-a31e-aea674dca52a)

[Ampliar diagrama](https://github.com/user-attachments/assets/a6c94996-ac83-4d7b-a31e-aea674dca52a) · [Mensagens e classes correspondentes](UC01-01)

<details>
<summary>Ver diagrama de classes desta interação</summary>

![Classes — Identificação por SMS](https://github.com/user-attachments/assets/49249c0b-5c30-4fe0-8d7b-69555a9de9d5)

[Ampliar classes](https://github.com/user-attachments/assets/49249c0b-5c30-4fe0-8d7b-69555a9de9d5)

</details>

### 2. Plano e preferências

![Plano e preferências](https://github.com/user-attachments/assets/75828836-9cc3-405f-bf1e-3c299d562f74)

[Ampliar diagrama](https://github.com/user-attachments/assets/75828836-9cc3-405f-bf1e-3c299d562f74) · [Mensagens e classes correspondentes](UC01-02)

<details>
<summary>Ver diagrama de classes desta interação</summary>

![Classes — Plano e preferências](https://github.com/user-attachments/assets/a84052b2-9aad-475e-8b10-1da0aeee0d19)

[Ampliar classes](https://github.com/user-attachments/assets/a84052b2-9aad-475e-8b10-1da0aeee0d19)

</details>

### 3. Cardápio e seleção

![Cardápio e seleção](https://github.com/user-attachments/assets/4a39f71b-da3e-47db-8f25-0eeb59a3aafb)

[Ampliar diagrama](https://github.com/user-attachments/assets/4a39f71b-da3e-47db-8f25-0eeb59a3aafb) · [Mensagens e classes correspondentes](UC01-03)

<details>
<summary>Ver diagrama de classes desta interação</summary>

![Classes — Cardápio e seleção](https://github.com/user-attachments/assets/9ca1e01d-b485-42af-82af-795f57111bf3)

[Ampliar classes](https://github.com/user-attachments/assets/9ca1e01d-b485-42af-82af-795f57111bf3)

</details>

### 4. Resumo e endereço

![Resumo e endereço](https://github.com/user-attachments/assets/cb3fd135-4576-46b6-9703-516463c065c9)

[Ampliar diagrama](https://github.com/user-attachments/assets/cb3fd135-4576-46b6-9703-516463c065c9) · [Mensagens e classes correspondentes](UC01-04)

<details>
<summary>Ver diagrama de classes desta interação</summary>

![Classes — Resumo e endereço](https://github.com/user-attachments/assets/4ef39f44-4d04-453b-b6b7-c39eb54a19d4)

[Ampliar classes](https://github.com/user-attachments/assets/4ef39f44-4d04-453b-b6b7-c39eb54a19d4)

</details>

### 5. Pagamento e confirmação

![Pagamento e confirmação](https://github.com/user-attachments/assets/297b0fd8-386a-494a-be22-51227013b332)

[Ampliar diagrama](https://github.com/user-attachments/assets/297b0fd8-386a-494a-be22-51227013b332) · [Mensagens e classes correspondentes](UC01-05)

<details>
<summary>Ver diagrama de classes desta interação</summary>

![Classes — Pagamento e confirmação](https://github.com/user-attachments/assets/79febf2e-60ca-435c-95ba-5faa03f6cb5c)

[Ampliar classes](https://github.com/user-attachments/assets/79febf2e-60ca-435c-95ba-5faa03f6cb5c)

</details>

### 6. Fluxo alternativo 1 — Código inválido

![Fluxo alternativo 1 — Código inválido](https://github.com/user-attachments/assets/4dfa71ca-72ec-41e0-b08c-ad7790454b07)

[Ampliar diagrama](https://github.com/user-attachments/assets/4dfa71ca-72ec-41e0-b08c-ad7790454b07) · [Mensagens e classes correspondentes](UC01-06)

<details>
<summary>Ver diagrama de classes desta interação</summary>

![Classes — Fluxo alternativo 1 — Código inválido](https://github.com/user-attachments/assets/ffc76188-4734-4bbf-bc80-ce9fd9fb1fd5)

[Ampliar classes](https://github.com/user-attachments/assets/ffc76188-4734-4bbf-bc80-ce9fd9fb1fd5)

</details>

### 7. Fluxo alternativo 2 — Quantidade acima do limite

![Fluxo alternativo 2 — Quantidade acima do limite](https://github.com/user-attachments/assets/bcb3da83-c84a-4280-b40e-2df677336d1b)

[Ampliar diagrama](https://github.com/user-attachments/assets/bcb3da83-c84a-4280-b40e-2df677336d1b) · [Mensagens e classes correspondentes](UC01-07)

<details>
<summary>Ver diagrama de classes desta interação</summary>

![Classes — Fluxo alternativo 2 — Quantidade acima do limite](https://github.com/user-attachments/assets/dd975261-017e-43b9-9c2f-fc251e6fe566)

[Ampliar classes](https://github.com/user-attachments/assets/dd975261-017e-43b9-9c2f-fc251e6fe566)

</details>

### 8. Fluxo alternativo 3 — Pagamento recusado

![Fluxo alternativo 3 — Pagamento recusado](https://github.com/user-attachments/assets/1afc82ba-dd39-4939-8f42-f96991ad3dec)

[Ampliar diagrama](https://github.com/user-attachments/assets/1afc82ba-dd39-4939-8f42-f96991ad3dec) · [Mensagens e classes correspondentes](UC01-08)

<details>
<summary>Ver diagrama de classes desta interação</summary>

![Classes — Fluxo alternativo 3 — Pagamento recusado](https://github.com/user-attachments/assets/73f8c18d-70f8-43dd-b86b-0255b1964627)

[Ampliar classes](https://github.com/user-attachments/assets/73f8c18d-70f8-43dd-b86b-0255b1964627)

</details>

## Classes de projeto consolidadas

As vistas por interação mostram somente as operações relevantes àquela interação. A visão abaixo reúne todas as classes, atributos, operações, associações e dependências. Classes citadas por `ref` devem ser consultadas também na interação referenciada.

![Classes de projeto consolidadas](https://github.com/user-attachments/assets/6d0ed221-b1b1-4475-91d9-856869f5bc91)

[Ampliar imagem](https://github.com/user-attachments/assets/6d0ed221-b1b1-4475-91d9-856869f5bc91)

## Classes do domínio com métodos sem tipos

Visão complementar solicitada pelo grupo, com os nomes dos métodos e parâmetros, sem tipos de parâmetros ou retorno. O [modelo conceitual sem métodos](Entrega-2-Modelo-de-dominio-corrigido) continua disponível separadamente.

![Classes do domínio com métodos](https://github.com/user-attachments/assets/8e915319-e4a7-4459-89c5-0b27c0b7b0ea)

[Ampliar imagem](https://github.com/user-attachments/assets/8e915319-e4a7-4459-89c5-0b27c0b7b0ea) · [Detalhes da versão](Classes-do-dominio-com-metodos)

## Distribuição de responsabilidades

| Grupo | Classes | Responsabilidade |
|---|---|---|
| Fronteiras | TelaAssinatura, GatewaySMS, GatewayOperadora | Receber ações do assinante e encapsular comunicação externa. |
| Controle | ControladorAssinatura | Coordenar as etapas sem assumir regras que pertencem ao domínio. |
| Entidades | Assinante, PlanoAssinatura, Assinatura, Pedido, ItemPedido e demais classes de domínio; CodigoConfirmacao no projeto | Manter dados e executar regras sobre as informações que conhecem. |
| Coleções | RepositorioAssinantes, CatalogoPlanos, CatalogoRefeicoes, RepositorioAssinaturas | Localização, filtragem e armazenamento de conjuntos de objetos. |
| Serviço | ServicoConfirmacao | Gerar protocolo único e calcular previsão de entrega segundo a política de calendário. |

Não se adicionou uma classe `ColecaoItensPedido` sem responsabilidade própria. O Pedido detém sua composição de itens e a percorre, como mostrado no Fluxo alternativo 2; CatalogoRefeicoes percorre explicitamente os objetos Refeicao durante o filtro. Uma coleção não substitui a entidade sobre a qual a regra deve operar.

## Convenções UML

- Objetos: `nome : Classe`; atores separados dos objetos do sistema.
- Chamada síncrona: seta contínua; retorno: seta tracejada; criação: seta tracejada identificada por `«create»`, com a linha de vida iniciando na criação.
- `alt`: alternativas exclusivas; `opt`: comportamento opcional; `loop`: repetição; `ref`: interação detalhada em outra página.
- IDs como `03.08` identificam uma mensagem da interação 03. O rótulo usa os nomes dos argumentos; a classe e a tabela informam a assinatura completa com tipos e retorno.
- A comunicação textual com o ator Operadora é um protocolo externo, não um método de classe interna. O método interno correspondente é GatewayOperadora.autorizar.
- Associação contínua com ponta aberta no projeto representa navegação persistente; dependência tracejada representa uso temporário ou criação. O triângulo junto ao verbo indica somente **sentido de leitura**, não navegabilidade.
- O Pedido compõe seus itens. Repositórios e catálogos apenas indexam objetos, sem composição, pois não determinam a existência dos conceitos de negócio.
- Visibilidades no projeto: `+` operação pública; `-` atributo privado. Tipos de transferência e enumerados estão no [dicionário de tipos](Regras-e-prototipo).

## Critérios de avaliação e evidências

| Critério | Evidência |
|---|---|
| Estímulos do ator — 1,0 | Ações explícitas Assinante → TelaAssinatura em todas as etapas e alternativas; resposta da operadora no pagamento. |
| Objetos envolvidos — 2,0 | Linhas de vida nomeadas e agrupadas por responsabilidade; objetos novos nascem na mensagem de criação. |
| Distribuição dos estímulos — 2,0 | Tela encaminha ao controlador; entidades validam seus dados; coleções localizam/persistem; gateways encapsulam integrações. |
| Assinaturas de mensagens — 2,0 | [Matriz completa](Rastreabilidade) relaciona cada ID à classe receptora e à assinatura tipada. |
| Novas classes de projeto — 1,0 | Fronteiras, controlador, coleções, CodigoConfirmacao e ServicoConfirmacao identificados separadamente do domínio. |
| Métodos nas classes corretas — 1,0 | Tabelas de cada cenário e vistas de classes derivadas do mesmo registro de operações, com validação de correspondência. |
| Relacionamentos — 1,0 | Associações do domínio preservadas; navegação e dependências de uso/criação acrescentadas conforme as mensagens. |

## Referências

- Enunciado Projeto 2oSem2026, páginas 2–3: fluxo principal e Fluxo alternativo 1/Fluxo alternativo 2/Fluxo alternativo 3.
- Material de Apoio — Modelo de Interação — Diagrama de Sequencia, páginas 1–3 (responsabilidades), 4–6 (mensagens e criação), 7–10 (fragmentos e coleções).
- A04 — Diagrama de Classes e Associação, páginas 2, 6–10 e 15–27.
- A05 — Material de Apoio — Semana 08, páginas 1–2.
- Bibliografia citada no material: Bezerra (2015), Fowler (2005) e Page-Jones (2001). Não se afirma consulta integral aos livros.
