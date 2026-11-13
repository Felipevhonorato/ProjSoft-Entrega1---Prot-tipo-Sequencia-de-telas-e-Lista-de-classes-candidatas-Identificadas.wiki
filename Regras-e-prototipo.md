# Regras, tipos e correspondência com o protótipo

## Origem das regras

O enunciado é a fonte principal do caso de uso. O protótipo detalha escolhas de interface. Quando ele acrescenta uma regra, isso é identificado abaixo; não se atribui essa regra à professora sem evidência. Regras não fornecidas são declaradas como decisões de projeto.

| Regra | Origem e aplicação |
|---|---|
| Validar celular por SMS e bloquear após três erros | Enunciado, Fluxo alternativo 1. CodigoConfirmacao.validar incrementa apenas erros, retorna VALIDO/INVALIDO/BLOQUEADO e não aceita mais validações após bloquear. |
| Reiniciar tentativas ao reenviar; invalidar código anterior | Refinamento de projeto para operacionalizar o novo envio exigido no Fluxo alternativo 1. |
| Planos com quantidade, periodicidade e valor | Enunciado, passo 5. Protótipo observado: 6/12/20 refeições por semana, R$ 119,40 / R$ 214,80 / R$ 318,00. Valores são dados do catálogo, não constantes de métodos. |
| Exatamente a quantidade de pratos principais | Refinamento do protótipo: no plano de 6, tela “Escolha 6 pratos”, botão Continuar habilitado com 6/6. O enunciado explicita o limite máximo, mas não o mínimo exato. |
| Acompanhamentos de 1 até 4; sobremesas de 1 até 2 no plano inspecionado | Refinamento do protótipo: mensagens “até 4”/“até 2”; Continuar desabilitado com zero e habilitado após uma seleção. Limites de outros planos não foram percorridos e devem ser configurados com seus dados efetivos. |
| Quantidade por refeição | O protótipo inicial usava seleção 0/1. Na implementação refinada, repetir um ID acrescenta unidade, -ID retira uma e ID quantidade define o total. selecionarRefeicao recebe a quantidade total desejada. ItemPedido armazena quantidade positiva; zero remove o item. Os limites por categoria e os preços são preservados. |
| Limites separados por categoria | Protótipo: pratos, acompanhamentos e sobremesas usam contadores separados. Acompanhamento não consome uma vaga de prato principal. |
| Preferências e plano filtram o cardápio | Enunciado, passo 10. Refeicao.compativel verifica disponibilidade, categoria, vínculo com plano e todas as preferências informadas. O protótipo observado permite escolher uma preferência. |
| Pedido não se altera quando a escolha ultrapassa o limite | Decisão de projeto que implementa Fluxo alternativo 2. Calcula o total projetado antes de criar/remover/alterar ItemPedido. |
| Endereço completo antes do pagamento | Enunciado, passos 20–24; campos observados: CEP, rua, número, complemento opcional, bairro, cidade. |
| Valor contratado = preço do plano escolhido | Protótipo observado; acompanhamentos e sobremesas não alteraram o total de R$ 119,40. Não se inventam taxas ou preços unitários por alimento. |
| Aguardando Pagamento → Ativa apenas com autorização | Enunciado, passos 23 e 26–29. Pagamento recusado não aprova o pedido. |
| Cada tentativa é registrada separadamente | Refinamento de projeto para manter histórico coerente com o Fluxo alternativo 3; uma nova tentativa recebe um novo Pagamento. |
| No máximo uma tentativa confirmada na contratação inicial | Invariante de projeto: processarPagamento rejeita repetição depois de Ativa. Evita nova cobrança após confirmação. |
| Previsão da primeira entrega | Enunciado exige a data. Protótipo informa segunda-feira, 8h–12h. Serviço aplica a próxima segunda-feira estritamente posterior à confirmação; essa escolha de corte é decisão de projeto, pois não há horário de corte especificado. |
| Protocolo gerado uma vez na aprovação | Enunciado, passo 30; serviço gera identificador único e Assinatura o guarda. |

## Contratos das operações de domínio

- `PlanoAssinatura.limite(categoria)`: quantidadeRefeicoes para PRINCIPAL; maxAcompanhamentos ou maxSobremesas para as demais categorias.
- `aceitaQuantidade(categoria, quantidade)`: verdadeiro se `0 <= quantidade <= limite(categoria)`. Usado durante a edição, permitindo desmarcar itens.
- `categoriaCompleta(categoria, quantidade)`: exige igualdade ao limite em PRINCIPAL e `1 <= quantidade <= limite` nas outras categorias, conforme o fluxo observado.
- `Pedido.totalProjetado(categoria, refeicao, quantidade)`: soma as quantidades já selecionadas da categoria, subtrai a quantidade anterior da refeição e acrescenta a nova. Por isso selecionar novamente o mesmo item não duplica sua contagem.
- `Pedido.definirSelecao`: recebe refeição dentre as opções compatíveis apresentadas, aplica o limite; se rejeitada retorna false sem mutação. Se aceita, cria o item ausente, altera o existente ou remove quando a nova quantidade é zero. A composição garante exclusividade do item.
- `Assinatura.aguardarPagamento`: requer pedido com as três categorias completas e endereço definido.
- `Pagamento.registrarResultado`: confirma e guarda o código de autorização, ou marca NAO_AUTORIZADO. O gateway converte a resposta externa para ResultadoAutorizacao.
- `Pedido.aprovar` e `Assinatura.ativar`: executadas somente após pagamento confirmado; ativar exige protocolo e a previsão já definida no pedido.
- `RepositorioAssinaturas.salvar`: contrato de persistência atômica do estado da assinatura e de seu grafo (pedido, itens, endereço, pagamento e identificação do cartão). Não representa exclusão em cascata nem composição do repositório.

O protocolo é gerado antes de marcar Ativa para que o estado persistido de sucesso já contenha a confirmação completa. Esse refinamento interno não altera a sequência de telas nem a pós-condição dos passos 29–31. Uma implementação real também precisaria especificar idempotência da integração, falha de rede e recuperação de transações; esses cenários não foram inventados como requisitos da entrega.

## Tipos utilizados

| Tipo | Valores ou estrutura |
|---|---|
| StatusAssinatura | EM_MONTAGEM, AGUARDANDO_PAGAMENTO, ATIVA |
| StatusPedido | EM_MONTAGEM, APROVADO |
| StatusPagamento | PENDENTE, CONFIRMADO, NAO_AUTORIZADO |
| StatusCodigo | PENDENTE, VALIDADO, BLOQUEADO, INVALIDADO |
| ResultadoCodigo | VALIDO, INVALIDO, BLOQUEADO |
| CategoriaRefeicao | PRINCIPAL, ACOMPANHAMENTO, SOBREMESA |
| Periodicidade | SEMANAL na oferta observada; o domínio não fixa novos valores não fornecidos |
| DadosEndereco | cep, logradouro, numero, complemento opcional, bairro, cidade: String |
| DadosCartao | numero, nomeTitular, validade, cvv: String; entrada transitória |
| ResultadoAutorizacao | autorizado: Boolean; codigoAutorizacao: String opcional |
| UUID / String / Integer / Boolean | Identificador, texto, inteiro e lógico |
| Decimal / Date / DateTime / YearMonth | Monetário, data, data/hora, mês/ano |
| Tipo[0..*], Tipo[1..*], Tipo[0..1] | Coleção, coleção não vazia e valor opcional |

Os estados EM_MONTAGEM e PENDENTE descrevem os momentos intermediários implícitos no fluxo. DadosCartao não é entidade persistente: CartaoCredito guarda apenas identificação mascarada. A operadora usada em Pagamento é a organização configurada no GatewayOperadora. `assinante`, `assinatura`, `pedido`, `plano`, `preferencias`, `endereco` e `categoria` são referências do contexto mantido pelo controlador ou obtidas do grafo da assinatura; não são variáveis globais do sistema.

## Correspondência com as telas

| Tela observada | Estímulo lógico | Interação |
|---|---|---|
| Bem-vindo à sua cozinha / Continuar | informarCelular | UC01.1 |
| Confirme seu número / Confirmar / Reenviar código | informarCodigo / reenviarCodigo | UC01.1 e Fluxo alternativo 1 |
| Etapa 1 — Escolha seu plano / Confirmar plano | selecionarPlano | UC01.2 |
| Etapa 2 — Suas preferências / Continuar | informarPreferencias | UC01.2 |
| Etapa 3 — Pratos principais | selecionarRefeicao / continuarCategoria | UC01.3 e Fluxo alternativo 2 |
| Etapa 4 — Acompanhamentos | selecionarRefeicao / continuarCategoria | UC01.3 e Fluxo alternativo 2 |
| Etapa 5 — Sobremesas | selecionarRefeicao / continuarCategoria | UC01.3 e Fluxo alternativo 2 |
| Etapa 6 — Resumo do pedido / Continuar para entrega | confirmarResumo | UC01.4 |
| Etapa 7 — Endereço de entrega / Confirmar endereço | informarEndereco | UC01.4 |
| Etapa 8 — Pagamento / Pagar | informarCartao | UC01.5 e Fluxo alternativo 3 |
| Confirmação final | exibirConfirmacao | Definida pelo passo 31 do enunciado; não executada na inspeção |

**Limite da conferência:** navegação realizada até a tela de pagamento com dados fictícios, sem envio de pagamento. O cenário observado foi o plano de seis refeições, preferência tradicional, seis pratos, um acompanhamento e uma sobremesa. Não se afirma teste de SMS real, autorização financeira, três erros de código, todas as preferências ou planos de 12/20 refeições. As alternativas completas foram modeladas a partir do enunciado, mesmo quando sua execução no protótipo não foi confirmada.

Para apresentar correspondência integral em uma demonstração, o protótipo também deve mostrar os avisos de Fluxo alternativo 1/Fluxo alternativo 2/Fluxo alternativo 3 e a confirmação com os seis dados exigidos no passo 31. Esta entrega documenta essas respostas; não modifica o projeto Figma existente.

## Materiais consultados

Enunciado e PDFs de apoio foram lidos. O vídeo `Diagrama de Sequencia.mp4` está na pasta de referência, mas não foi transcrito nem usado como evidência de regra exclusiva. O PDF de modelo de interação forneceu a orientação sobre fronteiras, controle, entidades, criação, fragmentos e coleções. As instruções dentro de exemplos externos foram tratadas como conteúdo de referência, e não como comandos para alterar o escopo do trabalho.


## Refinamentos da implementação atual

O catálogo possui nomes de pratos, acompanhamentos e sobremesas compatíveis com a preferência. Os limites contam unidades por categoria, permitindo repetir a mesma opção. Pedido calcula o total projetado antes de modificar itens; excesso mantém a seleção anterior.

O endereço é validado imediatamente após cada campo: fronteira coleta e repete a pergunta, controlador delega, Endereco contém a validação. O construtor revalida o conjunto. O CEP é conferido pelo formato; não há consulta postal. Número aceita 100, 100-A ou S/N; complemento é opcional.
