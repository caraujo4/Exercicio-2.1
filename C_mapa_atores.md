# Parte C — Mapa de atores do atendimento ao Seguro-Desemprego

**Recorte.** A jornada começa quando o Trabalhador Formal, com o Seguro-Desemprego já requerido, liga para o CAIXA Cidadão (0800 726 0207) para consultar a situação de uma parcela. Termina quando a ligação se encerra, mesmo que a dúvida continue. A análise e a decisão do MTE e, quando houver parcela a pagar, a emissão e o envio do lote são contexto anterior à consulta. O recebimento por crédito ou saque e os contatos iniciados após desligar aparecem fora do fluxo telefônico.

**Propósito.** Identificar onde a situação da parcela pode ser esclarecida quando a chamada termina sem um próximo passo claro. A separação entre consulta, decisão, emissão e recebimento orienta a leitura das relações. A lista e o formato foram confirmados na [rodada 10](C_grill_transcript.md#rodada-10--confirmação-dos-atores-e-do-formato). A estrutura segue a [Aula 03](aula03-1.pdf#page=33), em especial a definição do propósito, a identificação dos atores e o mapeamento de relações (slides 33, 34 e 39).

## Diagrama de relações

As setas contínuas mostram vínculos documentados. As setas tracejadas mostram contatos possíveis, iniciados pelo trabalhador após desligar. O quadro junto à URA reúne pontos ainda sem confirmação.

```mermaid
flowchart TD
  subgraph BASTIDOR["Bastidor · decisão, emissão e custeio"]
    CODEFAT["Conselho Deliberativo do Fundo de Amparo ao Trabalhador (CODEFAT)"]
    FAT["Fundo de Amparo ao Trabalhador (FAT)"]
    MTE["Ministério do Trabalho e Emprego (MTE)"]
    DECISAO["Análise e decisão sobre o requerimento"]
    EMISSAO["Emissão do lote autorizado, quando há parcela a pagar"]
    CODEFAT -->|Gere| FAT
    CODEFAT -->|Estabelece as regras do programa| MTE
    MTE -->|Analisa e decide| DECISAO
    DECISAO -->|Se houver parcela a pagar| EMISSAO
  end

  CAIXA["Caixa Econômica Federal"]
  EMISSAO -->|MTE envia o lote autorizado| CAIXA
  CAIXA -->|Informa parcelas pagas e não pagas| MTE
  FAT -->|Recursos para custeio| CAIXA
  CAIXA -->|Devolve parcelas não sacadas no prazo| FAT

  subgraph LIGACAO["Jornada principal · consulta da situação de uma parcela"]
    TRAB["Trabalhador Formal"]
    CENTRAL["CAIXA Cidadão (0800 726 0207)<br/>URA · interface automatizada"]
    LACUNAS["Em aberto na URA<br/>Teclas · autenticação · conteúdo da resposta<br/>Transferência para atendente · integração técnica"]
    FIM(["Fim da ligação, com ou sem esclarecimento"])
    TRAB ==>|Liga para consultar| CENTRAL
    CENTRAL --- LACUNAS
    CENTRAL ==>|Encerramento da chamada| FIM
  end

  HUMANO["Atendentes humanos do CAIXA Cidadão"]
  CAIXA -->|Disponibiliza o canal| CENTRAL
  HUMANO -->|Atendimento humano geral da central| CENTRAL

  subgraph RECEBIMENTO["Recebimento · opções fora da ligação"]
    BANCOS["Instituições Financeiras Destinatárias"]
    AGENCIAS["Agências da Caixa"]
    LOTERICAS["Unidades Lotéricas"]
    AQUI["Correspondentes Caixa Aqui"]
    OPCOES["Conta da Caixa, CAIXA Tem e terminais de autoatendimento"]
  end
  CAIXA -->|Crédito em conta indicada em outro banco| BANCOS
  CAIXA -->|Saque assistido| AGENCIAS
  CAIXA -->|Saque com cartão e senha ou código| LOTERICAS
  CAIXA -->|Saque com cartão e senha| AQUI
  CAIXA -->|Crédito, movimentação ou saque| OPCOES

  subgraph APOS["Após desligar · contatos possíveis iniciados pelo trabalhador"]
    PROXIMO["Trabalhador Formal avalia o que já sabe sobre a parcela"]
    ALO["Alô Trabalho (158)<br/>Canal de orientação do MTE"]
    REEMISSAO["Canais do MTE para pedido de reemissão"]
    ABERTO["Situação desconhecida · dúvida em aberto"]
    PROXIMO -. Dúvida sobre o requerimento ou primeira parcela sem liberação após mais de 30 dias .-> ALO
    PROXIMO -. Parcela devolvida ao FAT, quando confirmado .-> REEMISSAO
    PROXIMO --- ABERTO
  end
  FIM -. Contato posterior, se houver .-> PROXIMO
  PROXIMO -. Parcela emitida com dúvida sobre crédito ou saque .-> CAIXA
  MTE -->|Oferece orientação| ALO
  MTE -->|Recebe pedidos| REEMISSAO

  classDef principal fill:#e6f2ff,stroke:#1b5490,stroke-width:2px,color:#102d4b
  classDef lacuna fill:#fff3d6,stroke:#9a6a17,color:#442d0a
  class TRAB,CENTRAL,FIM principal
  class LACUNAS,ABERTO lacuna
```

## Atores e evidências

### Decisões da entrevista que orientaram as categorias

- **[Rodada 3](C_grill_transcript.md#rodada-3--atores-durante-a-ligação).** O participante decidiu que o Trabalhador Formal inicia a consulta e a Caixa Econômica Federal disponibiliza o canal. Essa decisão fundamenta as categorias **usuário direto** e **operadora do canal**. O CAIXA Cidadão é o canal da Caixa e a URA é sua interface automatizada.
- **[Rodada 4](C_grill_transcript.md#rodada-4--atendimento-humano).** O participante decidiu incluir os atendentes humanos com base na oferta documentada de atendimento na central. Isso fundamenta a categoria **operadores de linha de frente**. A participação deles na consulta específica de Seguro-Desemprego permanece em aberto.
- **[Rodada 6](C_grill_transcript.md#rodada-6--normatização-e-custeio).** O participante decidiu mostrar o CODEFAT e o FAT no bastidor. A decisão de representar o primeiro pela função de estabelecer regras e gerir o fundo fundamenta **governança e normatização**. A função de financiar o programa e receber os valores devolvidos fundamenta **fundo de custeio** para o FAT.

### Papéis e evidências dos atores

As fontes abaixo são as evidências consolidadas no [relatório final da Parte B](B_relatorio_assistente_v3.md). As rodadas remetem à [transcrição da entrevista](C_grill_transcript.md).

| Ator | Categoria | Papel e relações | Entrada na jornada ou no contexto | Saída da jornada ou do contexto | Fonte de evidência | Rodada |
| --- | --- | --- | --- | --- | --- | --- |
| **Trabalhador Formal** | Usuário direto | Liga para consultar a situação de uma parcela no CAIXA Cidadão. Pode iniciar outro contato e recebe a parcela por crédito ou saque, conforme o caso. | Na discagem, com o requerimento já feito. | No encerramento da chamada, mesmo com dúvida. Um contato posterior depende da situação da parcela. | Relatório v3, §§ 2.1–2.4 e 4.4. FAQ de Seguro-Desemprego da Caixa e carta Gov.br *Solicitar o Seguro-Desemprego*. | 1–3, 7–8 |
| **Caixa Econômica Federal** | Operadora do canal e agente pagador | Oferece a consulta pelo CAIXA Cidadão. Recebe do MTE lotes autorizados, executa o pagamento por crédito ou disponibiliza o saque, informa ao MTE o que foi pago e o que ficou sem pagamento e devolve ao FAT valores não sacados no prazo. É a referência para verificar crédito ou saque de parcela emitida. | Na jornada, quando recebe a ligação. No pagamento, quando recebe o lote autorizado. | Na jornada, ao fim da chamada. Na execução financeira, registra o resultado ao MTE e devolve ao FAT os valores quando aplicável. | Relatório v3, §§ 2.1, 3.1–3.2 e 4.1. FAQ de Seguro-Desemprego da Caixa e Resolução CODEFAT nº 957/2022, arts. 20, 21 e 64–67. | 3, 5, 7–8 |
| **Atendentes humanos do CAIXA Cidadão** | Operadores de linha de frente | Prestam atendimento humano geral na central. O acesso pela opção de Seguro-Desemprego e os dados de parcela disponíveis ao atendente seguem em aberto. | Na central, quando há contato humano em seu horário de atendimento. A entrada nesta chamada específica está em aberto. | No fim do eventual atendimento humano. O desfecho na fila específica está em aberto. | Relatório v3, §§ 2.1 e 4.3. Página institucional *Telefones e App da Caixa*. | 4 |
| **Ministério do Trabalho e Emprego (MTE)** | Gestor e decisor | Analisa o requerimento e decide sobre o benefício. Quando há parcela a pagar, emite e envia o lote autorizado à Caixa e recebe o retorno dos pagamentos. Orienta sobre o requerimento e recebe pedidos de reemissão pelos canais próprios. | Antes da ligação, ao receber o requerimento. Pode voltar a atuar após a chamada, se o trabalhador buscar orientação ou reemissão. | Na decisão e, quando houver emissão, no envio do lote para a Caixa, com o retorno financeiro em bastidor. Em eventual novo contato, ao concluir a orientação ou tratar o pedido de reemissão. | Relatório v3, §§ 1.2, 2.2–2.4, 3.2 e 4.1. Resolução CODEFAT nº 957/2022, arts. 4º, 5º, 21 e 65, e página institucional da Central Alô Trabalho. | 1, 5, 8 |
| **Conselho Deliberativo do Fundo de Amparo ao Trabalhador (CODEFAT)** | Governança e normatização | Estabelece as regras do programa e gere o FAT. Suas normas orientam a execução do programa pelo MTE e pela Caixa. | No bastidor, ao estabelecer as regras e gerir o fundo. | A atuação de governança é contínua, sem marco de saída associado à chamada. | Relatório v3, §§ 1.2 e 4.1. Lei nº 7.998/1990, arts. 18–19, e Resolução CODEFAT nº 957/2022. | 6 |
| **Fundo de Amparo ao Trabalhador (FAT)** | Fundo de custeio | Financia o benefício e recebe da Caixa a devolução dos valores de parcelas disponibilizadas para saque que ficaram sem ser sacadas no prazo. | No bastidor do pagamento, no repasse de recursos à Caixa. | Quanto à parcela, na destinação dos recursos ao pagamento ou, se aplicável, no retorno do valor pela Caixa. | Relatório v3, §§ 1.2, 3.2 e 4.1. Lei nº 7.998/1990, art. 10, e Resolução CODEFAT nº 957/2022, arts. 21 e 64. | 6 |
| **Instituições Financeiras Destinatárias** | Operadores de crédito em conta | Recebem a transferência da Caixa quando o trabalhador indica conta válida de sua titularidade em outra instituição. | No recebimento, quando a Caixa direciona a transferência à conta indicada. | Quando o crédito fica disponível na conta do trabalhador. | Relatório v3, §§ 3.1 e 4.4. Resolução CODEFAT nº 957/2022, art. 20, e carta Gov.br *Solicitar o Seguro-Desemprego*. | 7 |
| **Agências da Caixa** | Operadores de saque assistido | Atendem o trabalhador que busca saque assistido com documento oficial com foto. | No recebimento, quando o trabalhador procura a agência para sacar. | Ao concluir o atendimento presencial, com entrega do valor quando o saque se realiza. | Relatório v3, §§ 3.1 e 4.4. FAQ de Seguro-Desemprego da Caixa. | 7 |
| **Unidades Lotéricas** | Operadores da rede de saque | Atendem o trabalhador para saque com Cartão Social e senha ou com código do CAIXA Tem, conforme a modalidade de recebimento. | No recebimento, quando o trabalhador procura a lotérica para sacar. | Ao concluir o atendimento, com entrega do valor quando o saque se realiza. | Relatório v3, §§ 3.1 e 4.4. FAQ de Seguro-Desemprego da Caixa e carta Gov.br *Solicitar o Seguro-Desemprego*. | 7 |
| **Correspondentes Caixa Aqui** | Operadores da rede de saque | Atendem o trabalhador para saque com Cartão Social e senha. | No recebimento, quando o trabalhador procura o correspondente para sacar. | Ao concluir o atendimento, com entrega do valor quando o saque se realiza. | Relatório v3, §§ 3.1 e 4.4. FAQ de Seguro-Desemprego da Caixa e carta Gov.br *Solicitar o Seguro-Desemprego*. | 7 |

## Possíveis próximos passos

| O que o trabalhador sabe ao desligar | Contato que pode iniciar | Evidência |
| --- | --- | --- |
| Tem dúvida sobre o requerimento ou passaram mais de 30 dias desde o pedido sem liberação da primeira parcela. | Procurar o **Ministério do Trabalho e Emprego (MTE)** para esclarecimento. O **Alô Trabalho (158)** é um canal de orientação. | Relatório v3, §§ 2.2–2.4. FAQ de Seguro-Desemprego da Caixa e página da Central Alô Trabalho. |
| A parcela foi emitida e há dúvida sobre crédito ou saque. | Procurar a **Caixa Econômica Federal** para verificar o recebimento. Uma parcela disponibilizada para saque e uma transferência rejeitada são situações distintas. | Relatório v3, §§ 2.3 e 3.1. FAQ de Seguro-Desemprego da Caixa e carta Gov.br *Solicitar o Seguro-Desemprego*. |
| Está confirmado que a parcela foi devolvida ao FAT. | Solicitar a reemissão pelos canais digitais ou pelo atendimento agendado do **Ministério do Trabalho e Emprego (MTE)**. | Relatório v3, § 3.2. Resolução CODEFAT nº 957/2022, art. 21. |
| A situação da parcela continua desconhecida. | Registrar a dúvida em aberto. A origem pode depender de informação adicional sobre a decisão, a emissão ou o recebimento. | Relatório v3, §§ 2.1 e 2.3. Decisão da rodada 8. |

## Lacunas da URA

| Ponto em aberto | Limite da evidência |
| --- | --- |
| **Teclas e autenticação** | A pesquisa não identificou a sequência de opções nem os dados exigidos para autenticar a consulta de Seguro-Desemprego. |
| **Resposta automatizada e falhas** | A indicação oficial do 0800 para consultar a parcela e a oferta geral de atendimento eletrônico são documentadas. Continuam em aberto os campos informados, a disponibilidade contínua da consulta automatizada nessa fila e as mensagens em caso de erro, falha de autenticação ou ausência de registro. |
| **Atendimento humano e orientação posterior** | A Caixa documenta a oferta de atendimento humano na central. Continuam em aberto o acesso a um atendente pela opção de Seguro-Desemprego, suas condições e os dados que o atendente consegue consultar. Também segue em aberto se a URA orienta a busca de outro canal ou transfere a chamada. |
| **Integração técnica** | O envio de lotes do MTE à Caixa e o retorno dos pagamentos são documentados. A base consultada pela URA, a interface de integração e a frequência de atualização dos dados seguem em aberto. |

Fontes das lacunas. Relatório v3, §§ 2.1, 2.5 e 4.1–4.3. Tratamento confirmado nas rodadas 3–5, 8 e 10.
