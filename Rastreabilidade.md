# Matriz completa de rastreabilidade

[Índice N2](Entrega-N2-Modelagem-de-Projeto)

Cada chamada interna e estímulo de interface tem uma operação da classe receptora. Retornos, notas, fragmentos e comunicação com ator externo não são operações adicionais.

| ID | Diagrama | Classe receptora | Assinatura |
|---|---|---|
| 01.01 | [UC01-01](UC01-01) | TelaAssinatura | `informarCelular(celular: String): void` |
| 01.02 | [UC01-01](UC01-01) | ControladorAssinatura | `solicitarCodigo(celular: String): void` |
| 01.03 | [UC01-01](UC01-01) | CodigoConfirmacao | `CodigoConfirmacao(celular: String): CodigoConfirmacao` |
| 01.04 | [UC01-01](UC01-01) | GatewaySMS | `enviar(celular: String, codigo: String): void` |
| 01.05 | [UC01-01](UC01-01) | TelaAssinatura | `exibirCodigoEnviado(): void` |
| 01.06 | [UC01-01](UC01-01) | TelaAssinatura | `informarCodigo(codigo: String): void` |
| 01.07 | [UC01-01](UC01-01) | ControladorAssinatura | `validarCodigo(codigo: String): void` |
| 01.08 | [UC01-01](UC01-01) | CodigoConfirmacao | `validar(codigo: String): ResultadoCodigo` |
| 01.09 | [UC01-01](UC01-01) | RepositorioAssinantes | `obterOuCadastrar(celular: String): Assinante` |
| 01.10 | [UC01-01](UC01-01) | Assinante | `confirmarCelular(): void` |
| 01.11 | [UC01-01](UC01-01) | RepositorioAssinantes | `salvar(assinante: Assinante): void` |
| 01.12 | [UC01-01](UC01-01) | CatalogoPlanos | `listarDisponiveis(): PlanoAssinatura[0..*]` |
| 01.13 | [UC01-01](UC01-01) | TelaAssinatura | `exibirPlanos(planos: PlanoAssinatura[0..*]): void` |
| 02.01 | [UC01-02](UC01-02) | TelaAssinatura | `selecionarPlano(idPlano: UUID): void` |
| 02.02 | [UC01-02](UC01-02) | ControladorAssinatura | `selecionarPlano(idPlano: UUID): void` |
| 02.03 | [UC01-02](UC01-02) | CatalogoPlanos | `obter(idPlano: UUID): PlanoAssinatura` |
| 02.04 | [UC01-02](UC01-02) | Assinatura | `Assinatura(assinante: Assinante, plano: PlanoAssinatura): Assinatura` |
| 02.05 | [UC01-02](UC01-02) | Pedido | `Pedido(): Pedido` |
| 02.06 | [UC01-02](UC01-02) | Assinatura | `vincularPedido(pedido: Pedido): void` |
| 02.07 | [UC01-02](UC01-02) | RepositorioAssinaturas | `salvar(assinatura: Assinatura): void` |
| 02.08 | [UC01-02](UC01-02) | TelaAssinatura | `solicitarPreferencias(): void` |
| 02.09 | [UC01-02](UC01-02) | TelaAssinatura | `informarPreferencias(preferencias: PreferenciaAlimentar[1..*]): void` |
| 02.10 | [UC01-02](UC01-02) | ControladorAssinatura | `registrarPreferencias(preferencias: PreferenciaAlimentar[1..*]): void` |
| 02.11 | [UC01-02](UC01-02) | Assinante | `registrarPreferencias(preferencias: PreferenciaAlimentar[1..*]): void` |
| 02.12 | [UC01-02](UC01-02) | RepositorioAssinantes | `salvar(assinante: Assinante): void` |
| 03.01 | [UC01-03](UC01-03) | Cardapio | `listarCompativeis(plano: PlanoAssinatura, preferencias: PreferenciaAlimentar[1..*], categoria: CategoriaRefeicao): Refeicao[0..*]` |
| 03.02 | [UC01-03](UC01-03) | CatalogoRefeicoes | `filtrar(plano: PlanoAssinatura, preferencias: PreferenciaAlimentar[1..*], categoria: CategoriaRefeicao): Refeicao[0..*]` |
| 03.03 | [UC01-03](UC01-03) | Refeicao | `compativel(plano: PlanoAssinatura, preferencias: PreferenciaAlimentar[1..*], categoria: CategoriaRefeicao): Boolean` |
| 03.04 | [UC01-03](UC01-03) | TelaAssinatura | `exibirRefeicoes(refeicoes: Refeicao[0..*], categoria: CategoriaRefeicao): void` |
| 03.05 | [UC01-03](UC01-03) | TelaAssinatura | `selecionarRefeicao(idRefeicao: UUID, quantidade: Integer): void` |
| 03.06 | [UC01-03](UC01-03) | ControladorAssinatura | `selecionarRefeicao(idRefeicao: UUID, quantidade: Integer): void` |
| 03.07 | [UC01-03](UC01-03) | CatalogoRefeicoes | `obter(idRefeicao: UUID): Refeicao` |
| 03.08 | [UC01-03](UC01-03) | Pedido | `definirSelecao(refeicao: Refeicao, quantidade: Integer, plano: PlanoAssinatura): Boolean` |
| 03.09 | [UC01-03](UC01-03) | Pedido | `totalProjetado(categoria: CategoriaRefeicao, refeicao: Refeicao, quantidade: Integer): Integer` |
| 03.10 | [UC01-03](UC01-03) | PlanoAssinatura | `aceitaQuantidade(categoria: CategoriaRefeicao, quantidade: Integer): Boolean` |
| 03.11 | [UC01-03](UC01-03) | ItemPedido | `ItemPedido(refeicao: Refeicao, quantidade: Integer): ItemPedido` |
| 03.12 | [UC01-03](UC01-03) | ItemPedido | `alterarQuantidade(quantidade: Integer): void` |
| 03.13 | [UC01-03](UC01-03) | RepositorioAssinaturas | `salvar(assinatura: Assinatura): void` |
| 03.14 | [UC01-03](UC01-03) | Pedido | `obterItens(): ItemPedido[0..*]` |
| 03.15 | [UC01-03](UC01-03) | TelaAssinatura | `exibirSelecao(itens: ItemPedido[0..*]): void` |
| 03.16 | [UC01-03](UC01-03) | TelaAssinatura | `continuarCategoria(): void` |
| 03.17 | [UC01-03](UC01-03) | ControladorAssinatura | `continuarCategoria(): void` |
| 03.18 | [UC01-03](UC01-03) | Pedido | `quantidadeSelecionada(categoria: CategoriaRefeicao): Integer` |
| 03.19 | [UC01-03](UC01-03) | PlanoAssinatura | `categoriaCompleta(categoria: CategoriaRefeicao, quantidade: Integer): Boolean` |
| 03.20 | [UC01-03](UC01-03) | TelaAssinatura | `exibirResumo(assinatura: Assinatura): void` |
| 04.01 | [UC01-04](UC01-04) | TelaAssinatura | `confirmarResumo(): void` |
| 04.02 | [UC01-04](UC01-04) | ControladorAssinatura | `confirmarResumo(): void` |
| 04.03 | [UC01-04](UC01-04) | TelaAssinatura | `solicitarEndereco(): void` |
| 04.04 | [UC01-04](UC01-04) | TelaAssinatura | `informarEndereco(dados: DadosEndereco): void` |
| 04.05 | [UC01-04](UC01-04) | ControladorAssinatura | `definirEndereco(dados: DadosEndereco): void` |
| 04.06 | [UC01-04](UC01-04) | Endereco | `Endereco(dados: DadosEndereco): Endereco` |
| 04.07 | [UC01-04](UC01-04) | Assinatura | `definirEndereco(endereco: Endereco): void` |
| 04.08 | [UC01-04](UC01-04) | Assinatura | `aguardarPagamento(): void` |
| 04.09 | [UC01-04](UC01-04) | RepositorioAssinaturas | `salvar(assinatura: Assinatura): void` |
| 04.10 | [UC01-04](UC01-04) | Assinatura | `obterValor(): Decimal` |
| 04.11 | [UC01-04](UC01-04) | TelaAssinatura | `exibirPagamento(valor: Decimal): void` |
| 05.01 | [UC01-05](UC01-05) | TelaAssinatura | `informarCartao(dados: DadosCartao): void` |
| 05.02 | [UC01-05](UC01-05) | ControladorAssinatura | `processarPagamento(dados: DadosCartao): void` |
| 05.03 | [UC01-05](UC01-05) | Assinatura | `obterValor(): Decimal` |
| 05.04 | [UC01-05](UC01-05) | CartaoCredito | `CartaoCredito(dados: DadosCartao): CartaoCredito` |
| 05.05 | [UC01-05](UC01-05) | Pagamento | `Pagamento(valor: Decimal, cartao: CartaoCredito, operadora: OperadoraCartaoCredito): Pagamento` |
| 05.06 | [UC01-05](UC01-05) | Assinatura | `registrarTentativa(pagamento: Pagamento): void` |
| 05.07 | [UC01-05](UC01-05) | GatewayOperadora | `autorizar(pagamento: Pagamento, dados: DadosCartao): ResultadoAutorizacao` |
| 05.08 | [UC01-05](UC01-05) | Pagamento | `registrarResultado(resultado: ResultadoAutorizacao): void` |
| 05.09 | [UC01-05](UC01-05) | ServicoConfirmacao | `gerarProtocolo(): String` |
| 05.10 | [UC01-05](UC01-05) | ServicoConfirmacao | `preverPrimeiraEntrega(endereco: Endereco, periodicidade: Periodicidade): Date` |
| 05.11 | [UC01-05](UC01-05) | Pedido | `definirPrevisao(data: Date): void` |
| 05.12 | [UC01-05](UC01-05) | Pedido | `aprovar(): void` |
| 05.13 | [UC01-05](UC01-05) | Assinatura | `ativar(protocolo: String): void` |
| 05.14 | [UC01-05](UC01-05) | RepositorioAssinaturas | `salvar(assinatura: Assinatura): void` |
| 05.15 | [UC01-05](UC01-05) | TelaAssinatura | `exibirConfirmacao(assinatura: Assinatura): void` |
| 05.16 | [UC01-05](UC01-05) | RepositorioAssinaturas | `salvar(assinatura: Assinatura): void` |
| 06.01 | [UC01-06](UC01-06) | TelaAssinatura | `informarCodigo(codigo: String): void` |
| 06.02 | [UC01-06](UC01-06) | ControladorAssinatura | `validarCodigo(codigo: String): void` |
| 06.03 | [UC01-06](UC01-06) | CodigoConfirmacao | `validar(codigo: String): ResultadoCodigo` |
| 06.04 | [UC01-06](UC01-06) | TelaAssinatura | `exibirErroCodigo(restantes: Integer): void` |
| 06.05 | [UC01-06](UC01-06) | TelaAssinatura | `solicitarNovoCodigo(): void` |
| 06.06 | [UC01-06](UC01-06) | TelaAssinatura | `reenviarCodigo(): void` |
| 06.07 | [UC01-06](UC01-06) | ControladorAssinatura | `solicitarCodigo(celular: String): void` |
| 06.08 | [UC01-06](UC01-06) | CodigoConfirmacao | `invalidar(): void` |
| 06.09 | [UC01-06](UC01-06) | CodigoConfirmacao | `CodigoConfirmacao(celular: String): CodigoConfirmacao` |
| 06.10 | [UC01-06](UC01-06) | GatewaySMS | `enviar(celular: String, codigo: String): void` |
| 06.11 | [UC01-06](UC01-06) | TelaAssinatura | `exibirCodigoEnviado(): void` |
| 07.01 | [UC01-07](UC01-07) | TelaAssinatura | `selecionarRefeicao(idRefeicao: UUID, quantidade: Integer): void` |
| 07.02 | [UC01-07](UC01-07) | ControladorAssinatura | `selecionarRefeicao(idRefeicao: UUID, quantidade: Integer): void` |
| 07.03 | [UC01-07](UC01-07) | CatalogoRefeicoes | `obter(idRefeicao: UUID): Refeicao` |
| 07.04 | [UC01-07](UC01-07) | Pedido | `definirSelecao(refeicao: Refeicao, quantidade: Integer, plano: PlanoAssinatura): Boolean` |
| 07.05 | [UC01-07](UC01-07) | Pedido | `totalProjetado(categoria: CategoriaRefeicao, refeicao: Refeicao, quantidade: Integer): Integer` |
| 07.06 | [UC01-07](UC01-07) | ItemPedido | `obterQuantidade(): Integer` |
| 07.07 | [UC01-07](UC01-07) | PlanoAssinatura | `aceitaQuantidade(categoria: CategoriaRefeicao, quantidade: Integer): Boolean` |
| 07.08 | [UC01-07](UC01-07) | PlanoAssinatura | `limite(categoria: CategoriaRefeicao): Integer` |
| 07.09 | [UC01-07](UC01-07) | TelaAssinatura | `exibirLimite(limite: Integer): void` |
| 07.10 | [UC01-07](UC01-07) | TelaAssinatura | `selecionarRefeicao(idRefeicao: UUID, quantidade: Integer): void` |
| 07.11 | [UC01-07](UC01-07) | ControladorAssinatura | `selecionarRefeicao(idRefeicao: UUID, quantidade: Integer): void` |
| 07.12 | [UC01-07](UC01-07) | CatalogoRefeicoes | `obter(idRefeicao: UUID): Refeicao` |
| 07.13 | [UC01-07](UC01-07) | Pedido | `definirSelecao(refeicao: Refeicao, quantidade: Integer, plano: PlanoAssinatura): Boolean` |
| 07.14 | [UC01-07](UC01-07) | RepositorioAssinaturas | `salvar(assinatura: Assinatura): void` |
| 07.15 | [UC01-07](UC01-07) | Pedido | `obterItens(): ItemPedido[0..*]` |
| 07.16 | [UC01-07](UC01-07) | TelaAssinatura | `exibirSelecao(itens: ItemPedido[0..*]): void` |
| 08.01 | [UC01-08](UC01-08) | TelaAssinatura | `exibirRecusa(): void` |
| 08.02 | [UC01-08](UC01-08) | TelaAssinatura | `informarCartao(dados: DadosCartao): void` |
| 08.03 | [UC01-08](UC01-08) | ControladorAssinatura | `processarPagamento(dados: DadosCartao): void` |
| 08.04 | [UC01-08](UC01-08) | TelaAssinatura | `exibirRecusa(): void` |
| 08.05 | [UC01-08](UC01-08) | TelaAssinatura | `desistir(): void` |
| 08.06 | [UC01-08](UC01-08) | ControladorAssinatura | `encerrarSemAtivacao(): void` |
| 08.07 | [UC01-08](UC01-08) | TelaAssinatura | `exibirEncerramento(): void` |

## Relacionamentos derivados das mensagens

| Evidência | Relacionamento de projeto |
|---|---|
| Tela encaminha ações ao mesmo controlador | Associação navegável TelaAssinatura → ControladorAssinatura |
| Controlador mantém o contexto entre telas | Referências para Assinante, Assinatura e CodigoConfirmacao |
| Controlador solicita consultas e persistência | Associações para catálogos/repositórios |
| Cardápio usa coleção; coleção chama cada refeição | Cardapio → CatalogoRefeicoes → Refeicao |
| Pedido cria e detém ItemPedido | Composição Pedido–ItemPedido preservada do domínio |
| Pedido consulta regras do plano recebido como parâmetro | Dependência Pedido → PlanoAssinatura |
| Controlador cria Endereco, CartaoCredito e Pagamento | Dependências de criação; as referências duráveis pertencem às entidades |
| Gateway solicita autorização ao ator | GatewayOperadora vinculado à organização OperadoraCartaoCredito |
| Controlador solicita protocolo e previsão | Associação para ServicoConfirmacao |
