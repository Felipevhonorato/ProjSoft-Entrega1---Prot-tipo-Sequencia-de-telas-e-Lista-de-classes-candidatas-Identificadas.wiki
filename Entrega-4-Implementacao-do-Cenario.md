# Entrega 4 — Implementação do Cenário

**Minha Refeição · Assinar Plano de Refeições**  
**Disciplina:** Projeto de Software  
**Professora:** Profa. Ana Claudia Rossi

| Integrante | RA |
|---|---|
| Daniel Henrique Carvalho | 10736657 |
| Felipe Sousa Vasques Honorato | 10735577 |

[Projeto Java e instruções de execução](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/tree/main/entrega4) · [Correspondência UML e Java](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/blob/main/entrega4/docs/Rastreabilidade.md) · [Diagramas da N2](Entrega-N2-Modelagem-de-Projeto)

[Comandos para Windows, Linux, macOS e Codespaces](#como-executar-em-cada-ambiente)

## Vídeo de apresentação do grupo

[Assistir ao vídeo de explicação do projeto no YouTube](https://www.youtube.com/watch?v=sefnWrgGPCI)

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

## Como executar em cada ambiente

### Antes de começar

1. Abra o repositório do projeto, não o repositório da Wiki.
2. Use **JDK 17 ou superior**. É necessário ter tanto `java` quanto `javac` disponíveis no terminal. Não há Maven, Gradle ou bibliotecas externas.
3. Escolha somente o bloco correspondente ao terminal utilizado. Windows PowerShell e Prompt de Comando (CMD) têm comandos diferentes de Bash/Zsh.
4. No Windows, Linux ou macOS, os comandos abaixo partem da **raiz do repositório**, que contém a pasta `entrega4`. Se o terminal já estiver em `entrega4`, pule a linha `cd entrega4` ou `Set-Location entrega4`.

Confira o Java em qualquer ambiente:

```text
java -version
javac -version
```

As duas versões devem ser 17 ou superiores. `JAVA_HOME`, quando utilizado pelo script PowerShell, deve apontar para a pasta do JDK, não para sua subpasta `bin`. Nos comandos diretos, `java` e `javac` precisam estar no PATH; configurar apenas JAVA_HOME não basta.

| Ambiente / terminal | Seção |
|---|---|
| Windows PowerShell | [Windows: PowerShell](#windows-powershell) |
| Windows Prompt de Comando | [Windows: CMD](#windows-cmd) |
| Linux Bash ou macOS Zsh/Bash | [Linux e macOS](#linux-e-macos-bash-ou-zsh) |
| Terminal Bash do GitHub Codespaces | [Codespaces](#github-codespaces-bash) |

### Windows: PowerShell

**Iniciar o sistema:**

```powershell
Set-Location entrega4
.\executar.ps1
```

**Executar os testes**, já dentro de `entrega4`:

```powershell
.\executar.ps1 -Testar
```

Se a política local impedir a execução de `.ps1`, use os comandos diretos abaixo no PowerShell, dentro de `entrega4`. Eles dispensam o script e não exigem mudar a política de execução.

**Sistema sem script:**

```powershell
New-Item -ItemType Directory -Force build | Out-Null
javac --release 17 -encoding UTF-8 -d build -sourcepath src src/minharefeicao/Main.java
if ($LASTEXITCODE -eq 0) { java -cp build minharefeicao.Main dados }
```

**Testes sem script:**

```powershell
New-Item -ItemType Directory -Force build | Out-Null
javac --release 17 -encoding UTF-8 -d build -sourcepath "src;test" test/minharefeicao/Cenarios.java
if ($LASTEXITCODE -eq 0) { java -cp build minharefeicao.Cenarios evidencias }
```

### Windows: CMD

**Iniciar o sistema no Prompt de Comando:**

```bat
cd entrega4
if not exist build mkdir build
javac --release 17 -encoding UTF-8 -d build -sourcepath src src/minharefeicao/Main.java && java -cp build minharefeicao.Main dados
```

**Executar os testes**, já dentro de `entrega4`:

```bat
if not exist build mkdir build
javac --release 17 -encoding UTF-8 -d build -sourcepath "src;test" test/minharefeicao/Cenarios.java && java -cp build minharefeicao.Cenarios evidencias
```

### Linux e macOS: Bash ou Zsh

Os mesmos comandos funcionam em Linux e no terminal padrão do macOS. Use um JDK instalado e disponível no terminal.

**Iniciar o sistema:**

```bash
cd entrega4
mkdir -p build && javac --release 17 -encoding UTF-8 -d build -sourcepath src src/minharefeicao/Main.java && java -cp build minharefeicao.Main dados
```

**Executar os testes**, já dentro de `entrega4`:

```bash
mkdir -p build && javac --release 17 -encoding UTF-8 -d build -sourcepath "src:test" test/minharefeicao/Cenarios.java && java -cp build minharefeicao.Cenarios evidencias
```

No WSL, siga esta seção, utilizando o JDK do ambiente Linux. No Git Bash do Windows com JDK Windows, a aplicação usa a mesma linha acima, mas o teste deve usar `-sourcepath "src;test"`, com ponto e vírgula, pois quem interpreta o caminho é o JDK Windows.

### GitHub Codespaces: Bash

Abra o Codespace **do repositório do projeto** e depois um terminal Bash. Não é necessário abrir porta, acessar localhost ou instalar dependências de site: o programa roda no próprio terminal.

Os comandos abaixo encontram a pasta do projeto a partir de qualquer subpasta do repositório. Execute a navegação primeiro; se ela apresentar erro, confira o repositório aberto antes de continuar.

**Iniciar o sistema:**

```bash
cd "$(git rev-parse --show-toplevel)/entrega4"
java -version
javac -version
mkdir -p build && javac --release 17 -encoding UTF-8 -d build -sourcepath src src/minharefeicao/Main.java && java -cp build minharefeicao.Main dados
```

**Executar os testes:**

```bash
cd "$(git rev-parse --show-toplevel)/entrega4"
mkdir -p build && javac --release 17 -encoding UTF-8 -d build -sourcepath "src:test" test/minharefeicao/Cenarios.java && java -cp build minharefeicao.Cenarios evidencias
```

Se `java` ou `javac` não existir, ou estiver abaixo da versão 17, disponibilize um JDK 17 ou superior no Codespace antes de compilar. A compilação só inicia a aplicação quando `javac` termina sem erro, por causa do `&&`.

Para receber alterações recentes do projeto em um clone existente, execute `git pull --ff-only` e compile novamente. Se a atualização falhar, resolva a mensagem do Git antes de tentar rodar uma versão que ainda não foi atualizada.

### Como usar depois de iniciar

1. Informe um celular fictício, por exemplo `11999990000`.
2. Digite o código mostrado no SMS simulado no terminal; ele não é fixo.
3. Escolha plano `1` e preferência `TRADICIONAL`.
4. Selecione os pratos. Exemplo: `TP1 3` e `TP2 3` completam seis unidades. Repetir `TP1` soma uma; `-TP1` retira uma; `TP1 0` remove o item. Digite `continuar`.
5. Escolha `TA1` e `continuar`; depois `TS1` e `continuar`.
6. Digite `confirmar`, preencha o endereço e pressione Enter sem texto no complemento, se não houver. Um campo inválido é solicitado novamente imediatamente.
7. No pagamento, `1111` simula autorização e `0000` simula recusa. Após recusa, tente novamente ou digite `desistir`.

### Saídas, persistência e solução de erros

- Os testes devem apresentar **15 linhas iniciadas por `OK`**: seis cenários pela tela e nove combinações de plano e preferência pelo controlador.
- O sistema grava cadastros em `entrega4/dados/assinantes/` e contratações em `entrega4/dados/assinaturas/`. Os testes usam `entrega4/evidencias/`. Esses dados são locais.
- O SMS e a operadora de cartão são simulados. Nenhum código SMS nem dado completo de cartão é persistido. A retomada de uma contratação de outra sessão não faz parte deste cenário.

| Mensagem ou sintoma | Como conferir e corrigir |
|---|---|
| `java` ou `javac` não encontrado / não reconhecido | Instale ou disponibilize um JDK 17+ no ambiente e ajuste o PATH; abra novamente o terminal e confira as duas versões. |
| `release version 17 not supported` / `invalid source release: 17` | O `javac` selecionado é antigo. Use um JDK 17 ou superior. |
| `UnsupportedClassVersionError` | O `java` usado para executar é antigo. Confira se java e javac pertencem ao JDK adequado. |
| `file not found: src/minharefeicao/Main.java` | A pasta atual está errada ou o projeto não foi atualizado. Dentro de entrega4 deve existir src/minharefeicao/Main.java. |
| `cd: entrega4: No such file or directory` | Se já estiver em entrega4, não repita esse cd. Caso contrário, localize a raiz do projeto. No Codespaces, use a navegação pela raiz do Git indicada acima. |
| `Could not find or load main class minharefeicao.Main` | A compilação não terminou, ou o terminal saiu de entrega4. Refaça o bloco completo e confira se build/minharefeicao/Main.class foi gerado. |
| `package minharefeicao... does not exist` | Não compile Main.java isoladamente sem `-sourcepath src`. Use a linha completa desta página. |
| PowerShell bloqueia executar.ps1 | Use a seção “Sistema sem script” ou “Testes sem script”; não é necessário alterar a política. |
| A aplicação parece antiga | Atualize o clone e recompile os fontes antes de executar. O comando java sozinho não recompila o código. |

No Linux/macOS/Codespaces, confira a pasta com `pwd` e `ls`. No PowerShell, use `Get-Location` e `Get-ChildItem`; no CMD, `cd` e `dir`. Se persistir um erro, informe o terminal usado, o comando completo e a saída do erro.

## Coerência com as entregas anteriores

A Entrega 2 mantém o modelo de domínio; a N2 detalha os objetos de fronteira, controle, entidades e coleções; esta implementação realiza suas responsabilidades em Java. As cinco partes do fluxo principal representam a mesma contratação. Os três fluxos alternativos continuam sendo código inválido, limite de refeições e pagamento recusado.

Foram preservados os planos semanais de 6, 12 e 20 refeições, os preços de R$ 119,40, R$ 214,80 e R$ 318,00 e a seleção separada de pratos, acompanhamentos e sobremesas. A confirmação mostra plano, refeições, periodicidade, endereço, previsão e protocolo.

A [correspondência estrutural UML e Java](https://github.com/Felipevhonorato/ProjSoft-Entrega1---Prot-tipo-Sequencia-de-telas-e-Lista-de-classes-candidatas-Identificadas/blob/main/entrega4/docs/Rastreabilidade.md#correspondência-estrutural-e-diferenças-de-representação) detalha as adaptações: identificadores locais de catálogo, enums, records, respostas devolvidas à fronteira e cartão fictício do simulador. O desenho descreve a integração de cartão; a demonstração não solicita número completo, titular, validade ou CVV.

Além dos seis cenários pela interface, a verificação executa nove combinações de plano e preferência pelo controlador. Inclui um assinante já cadastrado, confirmação obrigatória da preferência em cada contratação, limites das três categorias, impedimento de avanço prematuro e releitura do TXT. Pedido e pagamentos possuem identificadores; cada tentativa também guarda data/hora.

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
