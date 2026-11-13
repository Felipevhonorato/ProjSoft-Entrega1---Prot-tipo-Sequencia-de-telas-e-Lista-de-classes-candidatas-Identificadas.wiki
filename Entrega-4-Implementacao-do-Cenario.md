# Entrega 4 — Implementação do Cenário

**Minha Refeição · Assinar Plano de Refeições**  
Daniel Henrique Carvalho e Felipe Sousa Vasques Honorato

[Projeto Java e instruções de execução](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/tree/main/entrega4) · [Correspondência UML e Java](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/blob/main/entrega4/docs/Rastreabilidade.md) · [Diagramas da N2](Entrega-N2-Modelagem-de-Projeto)

## Da sequência ao Java

| Trecho UML | Responsabilidade implementada |
|---|---|
| [Identificação](UC01-01) | TelaAssinatura recebe celular e código; ControladorAssinatura coordena GatewaySMS, CodigoConfirmacao e RepositorioAssinantes. |
| [Plano e preferências](UC01-02) | O controlador consulta CatalogoPlanos, cria Assinatura e Pedido e delega o registro de preferências ao Assinante. |
| [Cardápio e seleção](UC01-03) | Cardapio e CatalogoRefeicoes filtram as opções; Pedido calcula o total projetado e PlanoAssinatura valida os limites. |
| [Resumo e endereço](UC01-04) | A fronteira confirma o resumo, recebe o endereço e o controlador grava a assinatura aguardando pagamento. |
| [Pagamento](UC01-05) | GatewayOperadora simula a autorização; Pagamento registra o resultado; ServicoConfirmacao gera protocolo e previsão; Pedido e Assinatura mudam de estado. |

## Cenários exercitados

| Cenário | Resultado verificado |
|---|---|
| Principal | Assinatura ativa, pedido aprovado, endereço, itens, previsão e protocolo registrados. |
| [Fluxo alternativo 1](UC01-06) | Terceiro erro bloqueia o código; o reenvio invalida o anterior e permite confirmar o novo. |
| [Fluxo alternativo 2](UC01-07) | A seleção excedente é rejeitada sem modificar o pedido; desmarcar um prato permite corrigir a seleção. |
| [Fluxo alternativo 3](UC01-08) · repetir | Duas recusas e uma aprovação em tentativas distintas; o histórico guarda os três resultados. |
| [Fluxo alternativo 3](UC01-08) · desistir | A recusa permanece gravada, sem pedido aprovado nem protocolo. |

## Execução e persistência

Use JDK 17 ou superior. Na pasta entrega4, execute .\executar.ps1 no PowerShell. Para reproduzir os testes, use .\executar.ps1 -Testar. O [README](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/blob/main/entrega4/README.md) traz também os comandos para Linux e macOS.

Os repositórios gravam cadastros e assinaturas em TXT. Os testes relêem os arquivos e verificam itens, endereço, protocolo, estados e tentativas. O SMS e o pagamento são simulações; use os dados fictícios indicados no README.

## Coerência com as entregas anteriores

A Entrega 2 mantém o modelo de domínio; a N2 detalha os objetos de fronteira, controle, entidades e coleções; esta implementação realiza suas responsabilidades em Java. As cinco partes do fluxo principal representam a mesma contratação. Os três fluxos alternativos continuam sendo código inválido, limite de refeições e pagamento recusado.

Foram preservados os planos semanais de 6, 12 e 20 refeições, os preços de R$ 119,40, R$ 214,80 e R$ 318,00 e a seleção separada de pratos, acompanhamentos e sobremesas. A confirmação mostra plano, refeições, periodicidade, endereço, previsão e protocolo.

A [correspondência estrutural UML e Java](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/blob/main/entrega4/docs/Rastreabilidade.md#correspondência-estrutural-e-diferenças-de-representação) detalha as adaptações: identificadores locais de catálogo, enums, records, respostas devolvidas à fronteira e cartão fictício do simulador. O desenho descreve a integração de cartão; a demonstração não solicita número completo, titular, validade ou CVV.

Além dos cinco cenários pela interface, a verificação executa nove combinações de plano e preferência pelo controlador. Inclui um assinante já cadastrado, confirmação obrigatória da preferência em cada contratação, limites das três categorias, impedimento de avanço prematuro e releitura do TXT. Pedido e pagamentos possuem identificadores; cada tentativa também guarda data/hora.

## Localização das classes no código

Cada classe, record e enum possui seu próprio arquivo, com o mesmo nome. A tabela do [README — classes do modelo de domínio](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/blob/main/entrega4/README.md#onde-encontrar-as-classes-do-modelo-de-domínio) oferece um link direto para cada conceito do diagrama.

| Parte | Pasta no projeto |
|---|---|
| Entidades, valores e estados | [dominio](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/tree/main/entrega4/src/minharefeicao/dominio) |
| Tela e gateways | [fronteira](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/tree/main/entrega4/src/minharefeicao/fronteira) |
| Controlador | [controle](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/tree/main/entrega4/src/minharefeicao/controle) |
| Catálogos | [colecao](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/tree/main/entrega4/src/minharefeicao/colecao) |
| Repositórios e arquivos TXT | [persistencia](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/tree/main/entrega4/src/minharefeicao/persistencia) |
| Protocolo e previsão | [servico](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/tree/main/entrega4/src/minharefeicao/servico) |
| Dados de entrada e resposta | [dto](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/tree/main/entrega4/src/minharefeicao/dto) |

A leitura começa por `Main.java`, segue para `fronteira/TelaAssinatura.java` e depois `controle/ControladorAssinatura.java`.


## Cardápio e endereço na versão atual

As refeições agora têm nomes, como Frango grelhado com arroz e feijão, Arroz branco e Pudim de leite. Repetir `TP1` acrescenta unidade; `-TP1` retira uma; `TP1 3` define três unidades e `TP1 0` remove o prato. Repetições também valem para acompanhamentos e sobremesas. Os limites contam unidades por categoria, sem alterar o preço do plano.

O endereço é validado campo a campo. A tela repete apenas o campo inválido, o controlador coordena e Endereco contém as regras, também aplicadas no construtor. O teste `quantidades-e-endereco` exercita essas entradas pela fronteira e relê as quantidades e os nomes persistidos. São seis cenários pela tela e nove combinações pelo controlador.

### Executar no Bash do Codespaces

Na raiz do repositório atualizado:

```bash
cd entrega4
mkdir -p build
find src -name '*.java' > build/fontes.txt
javac --release 17 -encoding UTF-8 -d build @build/fontes.txt && java -cp build minharefeicao.Main dados
```

Se já estiver em entrega4, pule o primeiro comando. É necessário JDK 17 ou superior.
