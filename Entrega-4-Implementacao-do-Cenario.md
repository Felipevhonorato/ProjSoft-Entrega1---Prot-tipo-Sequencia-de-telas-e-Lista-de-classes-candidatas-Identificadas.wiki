# Entrega 4 — Implementação do Cenário

**Minha Refeição · Assinar Plano de Refeições**  
Daniel Henrique Carvalho e Felipe Sousa Vasques Honorato

[Projeto Java e instruções de execução](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/tree/main/entrega4) · [Correspondência UML e Java](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/blob/main/entrega4/docs/Rastreabilidade.md) · [Diagramas da N2](Entrega-N2-Modelagem-de-Projeto)

## Vídeo demonstrativo

Duração: 2 min 11 s. Explicação em português nos quadros e legendas, com os diagramas, trechos de código e saídas reais da interface de terminal durante os testes.

https://github.com/user-attachments/assets/d2245575-7483-45f8-8f67-14be6e86b61a

[Arquivo MP4 no repositório](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/blob/main/entrega4/docs/demonstracao.mp4)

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
