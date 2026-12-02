# Pesquisa sobre a Jornada Telefônica do Seguro-Desemprego na URA da Caixa (0800 726 0207) — Versão 2

**Data de referência:** 14 de novembro de 2026

**Status metodológico:** Versão revisada após auditoria documental (v1 $\rightarrow$ v2)

**Recorte operacional:** Atendimento telefônico pelo canal **0800 726 0207 (CAIXA Cidadão)** para acompanhamento do **Seguro-Desemprego na modalidade trabalhador formal** (e empregado doméstico onde o fluxo ordinário é compartilhado), com distinção explícita entre eventos administrativos, financeiros e lacunas técnicas em aberto.

## Sumário Executivo e Delimitação do Recorte

A Caixa Econômica Federal divulga oficialmente o telefone **0800 726 0207** (CAIXA Cidadão) como canal de consulta sobre a situação das parcelas do Seguro-Desemprego, informando janelas distintas para o atendimento eletrônico e para o atendimento humano. Essa premissa constitui o núcleo factual comprovado da investigação.

Para eliminar generalizações indevidas identificadas na auditoria da versão anterior, esta v2 adota três diretrizes metodológicas rigorosas:

1. **Delimitação de modalidade:** O estudo assume expressamente o **trabalhador formal** como recorte operacional principal. As demais modalidades previstas no art. 3º da Resolução CODEFAT nº 957/2022 (empregado doméstico, pescador profissional artesanal em período de defeso, trabalhador resgatado de condição análoga à de escravo e bolsa de qualificação profissional) são tratadas apenas como contexto normativo, uma vez que não há evidência pública de que todas compartilhem a mesma árvore de menu, chaves de autenticação ou fluxo de consulta no 0800 726 0207.

2. **Separação de três eventos distintos da jornada:** Ao longo de todo o relatório, distinguem-se três marcos que não se confundem:

   * **Evento 1 — Decisão / Habilitação:** Análise administrativa da elegibilidade e deferimento do benefício (competência do Ministério do Trabalho e Emprego — MTE).

   * **Evento 2 — Emissão da parcela:** Geração e envio dos lotes de pagamento ao agente pagador (competência do MTE, com transmissão institucional à Caixa).

   * **Evento 3 — Recebimento (crédito ou saque):** Liquidação financeira em conta ou disponibilização presencial (competência operacional da Caixa Econômica Federal).

3. **Fronteira explícita entre evidência documental e lacunas em aberto:** Informações não sustentadas por normativos vigentes ou páginas oficiais da Caixa (como a árvore exata de teclas da URA, os campos de validação por voz, as regras internas de transbordo e a arquitetura de integração em tempo real) são explicitamente classificadas como **questões em aberto**.

## Matriz de Rastreabilidade e Resposta Individual à Auditoria (Itens 01 a 27)

Em cumprimento às diretrizes de revisão, a tabela abaixo apresenta o tratamento individualizado de cada um dos **27 apontamentos da auditoria**, indicando expressamente a opção metodológica adotada — **(a) Corrigido com texto novo**, **(b) Defendido com argumento contrário e evidência**, ou **(c) Marcado explicitamente como pendente / em aberto** — e a seção onde a alteração foi implementada nesta v2.

| Item | Falha Apontada na Auditoria | Decisão Adotada | Justificativa Técnica e Localização na v2 | 
| ----- | ----- | ----- | ----- | 
| **01** | Dispositivo errado para identificar o agente pagador (`art. 18, § 1º` em vez de `art. 64, § 1º`) | **(a) Corrigido com texto novo** | Substituída a remissão pelo **art. 64, § 1º, da Res. CODEFAT nº 957/2022** e art. 15 da Lei nº 7.998/1990; separada a função de pagamento da função consultiva telefônica (**Seção 1.1**). | 
| **02** | Recorte reúne cinco modalidades sem verificar cobertura na URA | **(a) Corrigido com texto novo** | Assumido expressamente o **trabalhador formal** como recorte operacional principal, tratando as demais modalidades apenas como contexto normativo (**Sumário Executivo e Seção 1.2**). | 
| **03** | Generalização sobre quem recebe, processa e paga em todas as modalidades (omissão do legado INSS/defeso e ritos específicos) | **(a) Corrigido com texto novo** | Delimitado o fluxo ordinário do art. 5º ao trabalhador formal e incluídas as exceções do Seguro-Defeso (marco de 1º/11/2025, legado INSS em 2026, MTE e Lei nº 15.399/2026), resgatado e bolsa de qualificação (**Seção 1.2**). | 
| **04** | Legislação desatualizada para recorte multimodal (uso apenas do texto original de 2022) | **(a) Corrigido com texto novo** | Referenciada a versão consolidada/anotada da Res. nº 957/2022 com os atos modificadores (**Res. nº 987/2023, nº 1.027/2025 e nº 1.043/2026**) e ressalva quanto à data de publicação no DOU (**Seção 1.1**). | 
| **05** | Bases da habilitação e capacidade de correção descritas de forma incompleta | **(a) Corrigido com texto novo** | Explicitadas todas as bases do **art. 4º, § 1º** (CNIS, GFIP, eSocial, guia FGTS e documento judicial), o efeito do § 2º na habilitação automática e os papéis do empregador, MTE e Judiciário (**Seção 1.3**). | 
| **06** | Informação por telefone tratada como notificação formal vinculante | **(a) Corrigido com texto novo** | Separada a consulta/orientação telefônica (0800 e 158) da notificação formal vinculante disciplinada nos **arts. 8º e 27, §§ 3º e 4º**, da Res. nº 957/2022 (**Seção 2.2**). | 
| **07** | Defesa (30 dias), recurso (120 dias) e divergência cadastral agrupados como um só caminho | **(a) Corrigido com texto novo** | Separada a defesa prévia de 30 dias (arts. 23, § 4º e 24) do recurso de 120 dias da notificação (art. 27, § 2º e Carta Gov.br de set/2026), registrando explicitamente a divergência com a FAQ que cita 2 anos (**Seção 1.3**). | 
| **08** | Prazo de 30 dias confundido exclusivamente com demora de análise | **(a) Corrigido com texto novo** | Alinhado ao FAQ da Caixa e ao art. 12 da Res. nº 957/2022, separando os três eventos possíveis após 30 dias: decisão pendente, parcela emitida e crédito falho (**Sumário Executivo e Seção 2.3**). | 
| **09** | Disponibilidade do número 0800 confundida com disponibilidade do serviço em cada camada | **(a) Corrigido com texto novo** + **(c) Em aberto** | **(a)** Rotuladas separadamente a disponibilidade 24/7 do número, as janelas humanas e a divulgação da consulta no FAQ; **(c)** mantidas **em aberto** a entrega exata de datas por voz e o acesso do operador humano (**Seção 2.1**). | 
| **10** | Teclas e identificação inferidas por fontes inadequadas (vídeo sem data, blogs de Cartão Cidadão e regras do 158) | **(a) Corrigido com texto novo** + **(c) Em aberto** | **(a)** Descartadas inferências de blogs de Cartão Cidadão e do 158; **(c)** sequência de teclas e campos de identificação mantidos **explicitamente em aberto**, preservando o vídeo apenas como hipótese histórica não verificada (**Seção 2.1**). | 
| **11** | Transferência e término da ligação apresentados com alcance maior que as fontes | **(a) Corrigido com texto novo** + **(c) Em aberto** | **(a)** Os quatro desfechos passam a ser tratados como cenários analíticos não exaustivos, sem afirmar transferência telefônica direta ao MTE; **(c)** regras de transbordo e mensagens de encerramento mantidas **em aberto** (**Seção 2.1**). | 
| **12** | Causa da ausência de documentação, abrangência de rodapés, uso de celular e origem de blog sem base suficiente | **(a) Corrigido com texto novo** | Removidas todas as afirmações causais e generalizações não comprovadas; declarado objetivamente o que a busca localizou, o que permanece sem confirmação e quais documentos são necessários (**Seção 2.5**). | 
| **13** | Canais digitais agrupados para demandas diferentes | **(a) Corrigido com texto novo** | Reestruturada a matriz associando cada canal digital/presencial apenas aos atos jurídicos e modalidades comprovadas (**Seção 2.4**). | 
| **14** | Acessibilidade sustentada por fontes de outros serviços e diretório privado | **(a) Corrigido com texto novo** + **(c) Em aberto** | **(a)** Substituído diretório privado pela página oficial de Libras da Caixa (`caixa.gov.br/libras`); **(c)** cobertura específica da fila de Seguro-Desemprego no Libras e no `0800 726 2492` mantida **em aberto** (**Seção 2.4**). | 
| **15** | Dois horários oficiais divergentes para a Central 158 (7h–19h vs. 7h–22h) | **(c) Marcado explicitamente como pendente / em aberto** | Registradas lado a lado ambas as páginas oficiais do MTE (Acesso à Informação vs. Ouvidoria) e a notícia de jul/2026, mantendo a divergência **em aberto** sem adotar nenhum horário como premissa fechada (**Seção 2.4**). | 
| **16** | Ordem de crédito apresentada como transcrição da norma e alternativas de saque incompletas | **(a) Corrigido com texto novo** | Atribuída a sequência operacional à Carta Gov.br e ao FAQ da Caixa (distinguindo-a do texto genérico do art. 20), detalhando saque por Cartão Cidadão, agência, código CAIXA Tem e oposição à Poupança Social Digital (**Seção 3.1**). | 
| **17** | Falta de percurso para parcela emitida e não recebida | **(a) Corrigido com texto novo** | Incorporados os fluxos de devolução ao FAT/reemissão (**art. 21, § 2º**), contestação de parcela paga não recebida na agência Caixa/MTE (**art. 20, § 5º** e FAQ MTE q. 26) e decisão judicial (**Seção 3.2**). | 
| **18** | SAC, Ouvidoria, Canal de Denúncias e Banco Central tratados como opções equivalentes | **(a) Corrigido com texto novo** + **(c) Em aberto** | **(a)** Diferenciadas as competências de SAC, Ouvidoria, Canal de Denúncias (`0800 721 0738`), BCB e MTE; **(c)** mantida **em aberto** a validade operacional do número secundário de denúncia ainda exibido na página do SIC (**Seção 3.4**). | 
| **19** | Fala.BR usado como rota atual de pedidos de informação (LAI) | **(a) Corrigido com texto novo** | Atualizada a rota de pedidos de informação documental para a plataforma **Informa.BR** (vigente desde 30/06/2026 conforme CGU e SIC Caixa), mantendo o Fala.BR para ouvidoria (**Seção 3.4**). | 
| **20** | Incidente de 45.335 parcelas com fonte jornalística quando há fonte primária | **(a) Corrigido com texto novo** | Substituída a citação jornalística pela fonte primária oficial (*Relatório da Ouvidoria do MTE, 2º quadrimestre de 2023, p. 9*), delimitando o episódio à liquidação TED em 16/05/2023 e 23/05/2023 (**Seção 3.3**). | 
| **21** | Competência do CODEFAT e efeito das mudanças normativas ampliados sem base (Tema 1.136 e devolução vs. restituição) | **(a) Corrigido com texto novo** | Corrigido o fundamento da competência do CODEFAT para o **art. 19** da Lei nº 7.998/1990, delimitado o STJ Tema 1.136 ao prazo de requerimento do trabalhador formal e separada devolução não sacada de restituição indevida (**Seção 1.1**). | 
| **22** | Transferência institucional de dados subexplorada | **(a) Corrigido com texto novo** + **(c) Em aberto** | **(a)** Incorporado o fluxo de lotes e ateste dos **arts. 64–67 da Res. nº 957/2022**; **(c)** mantida **em aberto** a integração técnica em tempo real da URA (**Seção 4.1**). | 
| **23** | Dataprev, autenticação e bases da Caixa tratadas como cadeia única confirmada | **(a) Corrigido com texto novo** + **(c) Em aberto** | **(a)** Reconhecida a conta Gov.br e a atuação da Dataprev no Facilita/MTE; **(c)** mantida **em aberto** a arquitetura de autenticação e bases consultadas internamente pela fila telefônica da Caixa (**Seção 4.2**). | 
| **24** | Contratos históricos não identificam operadores atuais e deixam papel interno sem resposta | **(a) Corrigido com texto novo** + **(c) Em aberto** | **(a)** Separados atendente humano, área interna, operador de pessoal e fornecedor de tecnologia, rebaixando contratos de 2019 e fev/2024 a histórico sem vínculo comprovado com a fila; **(c)** gestor interno e operadores atuais mantidos **em aberto** (**Seção 4.3**). | 
| **25** | Exemplos de fiscalização geral tratados como vínculo direto; atores agrupados | **(a) Corrigido com texto novo** | Reclassificados FAT (fundo contábil), CODEFAT/MTE (governança), TCU/CGU (controle institucional geral), Aliant (canal de denúncias) e separados agências, lotéricas, correspondentes, bancos e SINE (**Seções 1.1 e 4.4**). | 
| **26** | Atores de modalidades específicas omitidos e falta da agência Caixa no saque assistido | **(a) Corrigido com texto novo** | Incluídos Inspeção do Trabalho/Auditor-Fiscal (resgatado), INSS (legado defeso), negociação coletiva (bolsa qualificação) e agência da Caixa (saque assistido e contestação de pagamento) (**Seções 1.2, 3.1, 3.2 e 4.4**). | 
| **27** | Referências sem vínculo verificável com afirmações centrais e divergência entre FAQs da Caixa | **(a) Corrigido com texto novo** | Removidas fontes genéricas/impertinentes, vinculadas URLs, dispositivos e páginas específicas às afirmações e registrada a divergência entre a FAQ antiga da Caixa e o fluxo vigente (**Seções 1.2 e 5**). | 

### Fundamentação dos itens 18 a 27

A matriz acima indica o tratamento dado a cada apontamento. Este quadro reúne a fundamentação dos itens 18 a 27 perto da matriz. As seções indicadas desenvolvem a análise e registram as lacunas.

**18 — Reclamação, denúncia, supervisão e recurso (§ 3.4).** O SAC recebe reclamações sobre o atendimento da Caixa. A Ouvidoria da Caixa trata demandas que os canais anteriores não solucionaram. O Canal de Denúncias trata indícios de irregularidade, e o Banco Central recebe reclamações sobre serviços financeiros regulados. O MTE analisa recursos sobre o benefício pelos canais próprios. O número de denúncia adotado no relatório é o do diretório de atendimento da Caixa. A validade operacional de outro contato fica em aberto. [Atendimento da Caixa](https://www.caixa.gov.br/atendimento/Paginas/default.aspx) · [Banco Central](https://www.bcb.gov.br/meubc/registrar_reclamacao) · [Carta de recurso do MTE](https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego)

**19 — Pedidos de informação e ouvidoria (§ 3.4).** A CGU orienta que pedidos de acesso à informação sejam registrados no Informa.BR desde 30/06/2026. Manifestações de ouvidoria continuam no Fala.BR. O Informa.BR é a via para pedir documentos sobre a operação da URA. [CGU — migração para o Informa.BR](https://falabr.cgu.gov.br/web/cidadao/novo-informa-br)

**20 — Incidente de maio de 2023 (§ 3.3).** O relatório da Ouvidoria do MTE, p. 9, registra a devolução de 45.335 parcelas programadas para 16/05/2023 por indisponibilidade na operação TED e o pagamento em 23/05/2023. O episódio documenta uma falha na rota interbancária de pagamento. [Relatório da Ouvidoria do MTE, p. 9](https://www.gov.br/trabalho-e-emprego/pt-br/canais_atendimento/ouvidoria/relatorios/relatorio-de-atividades-21-de-abil-a-31-de-agosto-ii-relatorio-quadrimestral-da-ouvidoria-do-mte.pdf#page=9)

**21 — CODEFAT e devolução de valores (§§ 1.1 e 3.2).** O art. 19 da Lei nº 7.998/1990 fundamenta a competência do CODEFAT. O Tema 1.136 trata do prazo máximo infralegal para o trabalhador formal requerer o benefício. No pagamento, o art. 21 da resolução disciplina a devolução ao FAT da parcela não sacada. Os arts. 25–26 tratam da restituição ou compensação de valores recebidos indevidamente. O efeito de uma mudança normativa sobre o conteúdo da URA depende de evidência específica. [Lei nº 7.998/1990, arts. 19 e 25-A](https://www.planalto.gov.br/ccivil_03/leis/l7998compilado.htm) · [STJ, Tema 1.136](https://scon.stj.jus.br/SCON/pesquisar.jsp?b=ACOR&livre=1961072) · [Resolução nº 957/2022, arts. 21 e 25–26](https://portalfat.trabalho.gov.br/wp-content/uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf)

**22 — Troca de dados entre o MTE e a Caixa (§ 4.1).** O art. 65 da resolução documenta a emissão e a entrega dos lotes pelo MTE, o retorno da informação sobre pagamentos pelo agente pagador e o ateste pelo Ministério. A participação do agente pagador na devolução de valores não sacados consta do art. 21. A fonte, a interface e a frequência de atualização dos dados usados na URA permanecem em aberto. [Resolução nº 957/2022, arts. 21 e 64–67](https://portalfat.trabalho.gov.br/wp-content/uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf)

**23 — Dataprev e identidade digital (§ 4.2).** O MTE informa que a Dataprev desenvolveu a plataforma Facilita e que os protocolos usam autenticação pela conta Gov.br. A autenticação e as bases consultadas na ligação para a Caixa ficam em aberto. [Facilita — MTE](https://www.gov.br/trabalho-e-emprego/pt-br/servicos/facilita)

**24 — Operadores do atendimento (§ 4.3).** A Caixa divulga atendimento humano na central. A área gestora da fila, o fornecedor técnico da URA e a eventual terceirização dessa consulta permanecem em aberto. As referências históricas precisam de contrato, objeto, vigência e vínculo com a fila para sustentar a identificação de um operador. [Telefones da Caixa](https://www.caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx) · [Planilha contratual da Caixa, fevereiro de 2024](https://www.caixa.gov.br/Downloads/caixa-documentacao-basica-21/Execucao_Contratual_fev_2024.xlsx)

**25 — Rede de atendimento e controle institucional (§ 4.4).** O FAT é o fundo de custeio. O CODEFAT estabelece regras e o MTE gere a execução institucional. O SINE aparece na recepção do requerimento, o banco destinatário na rota de crédito e agências, lotéricas e correspondentes nas rotas de saque. A atuação do TCU e da CGU descrita no relatório é institucional. A eventual atuação de prestador no canal de denúncias fica restrita àquele serviço e depende de documentação própria. [Lei nº 7.998/1990, arts. 10 e 19](https://www.planalto.gov.br/ccivil_03/leis/l7998compilado.htm) · [Carta de serviço de Seguro-Desemprego](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)

**26 — Atores por modalidade (§§ 1.2, 3.1, 3.2 e 4.4).** No recorte formal, a agência da Caixa aparece como via de saque assistido e de orientação quando o recebimento não é localizado. Fora desse recorte, o resgatado envolve a Inspeção do Trabalho e o Auditor-Fiscal, o defeso tem processos legados no INSS e a bolsa de qualificação depende de instrumento coletivo envolvendo empregador e representação dos trabalhadores. [Resolução nº 957/2022, arts. 49 e 53–55](https://portalfat.trabalho.gov.br/wp-content/uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf) · [Carta do Seguro-Defeso](https://www.gov.br/pt-br/servicos/solicitar-seguro-defeso-pescador-artesanal) · [FAQ do MTE, questão 26](https://www.gov.br/pt-br/temas/perguntas-frequentes-seguro-desemprego)

**27 — Rastreabilidade e divergência sobre agências (§§ 1.2, 4.3 e 5).** A FAQ antiga da Caixa menciona agências credenciadas para solicitar o benefício. Para o fluxo formal vigente, a análise adota o art. 5º da resolução e a carta Gov.br, que documentam as vias de solicitação digital e presencial. Para identificar empresa operadora da fila, falta demonstrar no documento contratual a linha ou cláusula, o objeto, a vigência e a relação com o 0800. [FAQ antiga da Caixa](https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/perguntas-frequentes.aspx) · [Carta Gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego) · [Resolução nº 957/2022, art. 5º](https://portalfat.trabalho.gov.br/wp-content/uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf)

## 1. Marco Normativo, Competências e Regimes por Modalidade

### 1.1. Base legal atualizada e divisão institucional de papéis

O Programa do Seguro-Desemprego é regido pela **Lei nº 7.998/1990** e regulamentado pelo Conselho Deliberativo do Fundo de Amparo ao Trabalhador (**CODEFAT**), cuja competência normativa decorre do **art. 19 da Lei nº 7.998/1990** (enquanto o art. 18 trata da instituição e composição do Conselho). O **Fundo de Amparo ao Trabalhador (FAT)**, instituído pelo art. 10 da mesma lei, possui natureza de fundo contábil e financeiro de custeio, não atuando como órgão decisório ou operador de atendimento.

A norma infralegal estruturante é a **Resolução CODEFAT nº 957, de 21 de setembro de 2022** (conforme versão consolidada/anotada disponibilizada no Portal FAT, cuja data de publicação oficial deve ser conferida no Diário Oficial da União). Para refletir o regime vigente até a data de referência desta pesquisa, incorporam-se seus atos modificadores relevantes por modalidade:

* **Resolução CODEFAT nº 987/2023:** altera regras da bolsa de qualificação profissional;

* **Resolução CODEFAT nº 1.027/2025:** altera dispositivos aplicáveis ao Seguro-Defeso do pescador artesanal;

* **Resolução CODEFAT nº 1.043/2026:** atualiza regras relativas às parcelas do trabalhador resgatado.

No plano da execução institucional, a **Lei nº 7.998/1990 (art. 15)** atribui o pagamento das despesas do programa aos bancos oficiais federais, conforme normas expedidas pelos gestores do FAT. A designação expressa da **Caixa Econômica Federal como agente pagador** consta do **art. 64, § 1º, da Resolução CODEFAT nº 957/2022** (corrigindo a remissão equivocada da v1 ao art. 18, § 1º, dispositivo que trata apenas do salário mínimo de referência e não possui parágrafo primeiro).

| Dimensão Funcional | Órgão / Entidade Competente | Fundamento Normativo / Documental | Alcance e Limites | 
| ----- | ----- | ----- | ----- | 
| **Custeio financeiro** | Fundo de Amparo ao Trabalhador (FAT) | Lei nº 7.998/1990, art. 10 | Fundo contábil; não toma decisões administrativas nem opera canais. | 
| **Regulamentação do programa** | CODEFAT | Lei nº 7.998/1990, art. 19; STJ Tema 1.136 (prazo de requerimento) | Fixa regras operacionais e prazos infralegais; nem toda alteração afeta a URA. | 
| **Gestão, habilitação, emissão de lotes e recursos** | Ministério do Trabalho e Emprego (MTE) | Res. CODEFAT nº 957/2022, arts. 4º, 5º, 27 e 64–67 | Decide mérito, processa requerimentos, emite lotes e julga recursos. | 
| **Pagamento e liquidação financeira** | Caixa Econômica Federal (Agente Pagador) | Lei nº 7.998/1990, art. 15; Res. CODEFAT nº 957/2022, art. 64, § 1º | Executa créditos em conta, saques e devolução de valores não pagos ao FAT. | 
| **Atendimento consultivo telefônico (0800 726 0207)** | Caixa Econômica Federal (CAIXA Cidadão) | Páginas oficiais da Caixa (FAQ SD e Telefones) | Presta informação sobre situação de parcelas; não decide mérito nem defere benefício. | 

### 1.2. Fluxo ordinário (trabalhador formal) e regimes específicos das demais modalidades

No recorte principal do **trabalhador formal** (art. 5º da Resolução nº 957/2022), o requerimento é recepcionado e processado pelo MTE por meio da Carteira de Trabalho Digital, do Portal Gov.br / Emprega Brasil ou presencialmente nas Superintendências Regionais do Trabalho e Emprego (SRTEs) e postos conveniados do Sistema Nacional de Emprego (SINE). Nota-se que uma página histórica de FAQ da Caixa ainda menciona "agências credenciadas" na solicitação formal, divergindo da orientação vigente da Carta de Serviços Gov.br e do art. 5º da Resolução nº 957/2022, que concentram a recepção nas vias digitais e na rede do MTE/SINE.

As demais modalidades possuem fluxos e atores próprios que impedem a generalização do itinerário do trabalhador formal:

* **Pescador profissional artesanal (Seguro-Defeso):** A Carta de Serviços oficial distingue os **processos legados sob responsabilidade do INSS** (que documentou pagamentos residuais em 2026) dos **novos pedidos, acompanhamento e recursos geridos pelo MTE**, aplicando-se a transição aos períodos de defeso iniciados a partir de **1º de novembro de 2025**, além das regras supervenientes fixadas pela **Lei nº 15.399/2026** e pela Resolução CODEFAT nº 1.027/2025.

* **Trabalhador resgatado:** Possui rito próprio disciplinado na Resolução nº 957/2022 (arts. 49 e seguintes, atualizados pela Resolução nº 1.043/2026), com atuação direta da **Inspeção do Trabalho e do Auditor-Fiscal do Trabalho** na identificação e encaminhamento.

* **Bolsa de qualificação profissional:** Exige suspensão contratual vinculada a curso de qualificação e previsão em convenção ou acordo coletivo de trabalho (Resolução nº 957/2022, arts. 53–54, alterada pela Resolução nº 987/2023).

### 1.3. Bases de habilitação automática, inconsistências e meios de impugnação

Nos termos do **art. 4º, § 1º, da Resolução CODEFAT nº 957/2022**, a habilitação ao Seguro-Desemprego realiza-se por meio de batimento eletrônico em bases governamentais: Cadastro Nacional de Informações Sociais (**CNIS**), Guia de Recolhimento do FGTS e de Informações à Previdência Social (**GFIP**), Sistema de Escrituração Digital das Obrigações Fiscais, Previdenciárias e Trabalhistas (**eSocial**), guia de recolhimento do FGTS e documento judicial, quando aplicável.

Conforme o **art. 4º, § 2º**, inconsistências cadastrais ou de vínculos impedem a **habilitação automática** do requerimento, exigindo revisão administrativa via recurso. Essa regra não implica que toda inconsistência bloqueie automaticamente uma parcela já emitida, tampouco comprova que o trabalhador acione necessariamente o 0800 da Caixa. A cadeia de correção envolve três instâncias distintas:

1. **Empregador na origem:** responsável pelo envio e eventual retificação das informações trabalhistas/previdenciárias no eSocial/GFIP;

2. **Análise administrativa pelo MTE:** competente para examinar documentos comprobatórios e julgar pedidos de revisão/recurso;

3. **Poder Judiciário:** em caráter excepcional, quando houver decisão judicial determinando habilitação, alteração de dados ou reemissão.

Quando há controvérsia administrativa, a norma distingue caminhos jurídicos específicos que não devem ser agrupados como procedimento único:

* **Defesa prévia (30 dias):** Aplicável especificamente à hipótese do **art. 23, § 4º**, conforme prazo estabelecido no **art. 24 da Resolução nº 957/2022**;

* **Recurso administrativo (120 dias):** Previsto no **art. 27, caput e § 2º, da Resolução nº 957/2022**, contado da data da notificação, abrangendo indeferimento (inciso I), deferimento quanto ao montante/parcelas (inciso II), suspensão e cancelamento. A Carta de Serviços oficial do MTE ("Cadastrar recurso relativo ao Seguro-Desemprego", atualizada em setembro de 2026) confirma o prazo de **120 dias** para revisão por indeferimento nas modalidades formal e doméstico.

* **Divergência documental registrada:** Registra-se explicitamente que uma página temática de FAQ governamental (`gov.br/pt-br/temas/perguntas-frequentes-seguro-desemprego`) menciona o prazo de até **dois anos** contados da dispensa para interposição de recurso. Para fins operacionais, prevalece o prazo normativo de **120 dias da notificação** fixado no art. 27, § 2º, da Resolução nº 957/2022 e na Carta de Serviços específica de recursos.

## 2. Anatomia da Jornada Telefônica (0800 726 0207): Evidências e Lacunas Abertas

### 2.1. Distinção entre disponibilidade do número, consulta do serviço e camadas internas da URA

A análise documental exige separar rigorosamente o que está comprovado nas páginas oficiais da Caixa do que constitui inferência não verificada sobre o funcionamento interno da Unidade de Resposta Audível (URA):

* **Camada 1 — Disponibilidade do número 0800 726 0207 (Comprovada):** A página oficial *Telefones da Caixa* informa que o **CAIXA Cidadão (0800 726 0207)** possui atendimento eletrônico **24 horas por dia, 7 dias por semana**, e atendimento humano de **segunda a sexta-feira, das 8h às 21h**, e aos **sábados, das 10h às 16h** (horário de Brasília).

* **Camada 2 — Indicação do canal para consulta de parcela (Comprovada):** O *FAQ de Seguro-Desemprego da Caixa* orienta o trabalhador a consultar a situação da parcela pelo telefone **0800 726 0207** (além dos canais digitais).

* **Camada 3 — Conteúdo detalhado da resposta por voz, árvore de teclas, validação de identidade e regras de transbordo (Em Aberto):** As fontes oficiais da Caixa **não publicam** o roteiro da URA. Portanto, permanecem **explicitamente em aberto**:

  1. Se a resposta automatizada informa exatamente a data de emissão, a data de crédito ou apenas o status genérico da parcela;

  2. Se a consulta automatizada de Seguro-Desemprego permanece ativa durante toda a janela 24/7 ou sofre janelas de manutenção;

  3. Qual é a sequência atual de teclas do menu (a menção à sequência *"Opção 5* $\rightarrow$ *Opção 2* $\rightarrow$ *CPF e data de nascimento"* oriunda de vídeo não datado de usuário mantém-se apenas como **hipótese histórica não verificada**, sendo descartadas inferências baseadas em blogs sobre Cartão do Cidadão ou nas regras de identificação do Alô Trabalho 158);

  4. Quais eventos exatos (erro de digitação, falha de validação cadastral ou seleção de opção) disparam o transbordo para a fila humana, e se o operador humano do CAIXA Cidadão visualiza os mesmos campos de parcela ou limita-se a orientações gerais;

  5. Qual mensagem é reproduzida fora do horário do atendimento humano ou quando há encaminhamento externo ao MTE.

Em consequência, os **quatro desfechos mapeados para a ligação** — *(i) consulta concluída no autoatendimento eletrônico; (ii) transbordo para atendente humano dentro da janela operacional; (iii) encerramento por indisponibilidade humana fora do horário divulgado; e (iv) orientação para busca dos canais do MTE quando a demanda envolve habilitação ou mérito* — são apresentados como **cenários analíticos possíveis**, sem caráter exaustivo e sem afirmação de transferência telefônica direta entre a central da Caixa e os sistemas do MTE.

### 2.2. Natureza jurídica do atendimento telefônico vs. notificação administrativa

O atendimento prestado por telefone — tanto no **0800 726 0207 (Caixa)** quanto na **Central Alô Trabalho 158 (MTE)** — possui natureza estritamente **informativa e orientativa**, não constituindo notificação formal com efeito vinculante sobre prazos recursais. Nos termos do **art. 8º e do art. 27, §§ 3º e 4º, da Resolução CODEFAT nº 957/2022**, as notificações administrativas formais ocorrem por meio eletrônico (Carteira de Trabalho Digital / Portal Gov.br, mediante cadastro e anuência do trabalhador) ou por ciência formal nos autos/unidades de atendimento habilitadas, conforme regras próprias.

### 2.3. Separação entre atraso na decisão (30 dias) e eventos de emissão ou crédito

O *FAQ de Seguro-Desemprego da Caixa* orienta o trabalhador que requereu o benefício há mais de 30 dias e ainda não teve liberação a verificar a situação do pedido. Esse marco não significa que todo atraso decorra de "demora de análise" no mesmo estágio. O **art. 12 da Resolução CODEFAT nº 957/2022** disciplina os prazos de disponibilização da primeira parcela a partir da data da dispensa ou do requerimento conforme a modalidade. Quando a parcela não está disponível após 30 dias, a ocorrência pode situar-se em qualquer um dos três eventos distintos:

* **Decisão pendente (Evento 1):** Requerimento ainda em processamento ou retido por exigência documental no MTE;

* **Parcela emitida (Evento 2):** Benefício deferido e lote gerado pelo MTE, aguardando processamento bancário;

* **Crédito falho ou devolvido (Evento 3):** Parcela enviada à Caixa, mas não creditada por divergência bancária, oposição à conta digital ou pendência de saque presencial.

### 2.4. Matriz de canais digitais, presenciais e acessibilidade por ato jurídico

Para evitar o agrupamento indevido de canais com finalidades distintas, a tabela abaixo associa cada canal apenas às funções comprovadas nas fontes oficiais do MTE e da Caixa:

| Canal / Plataforma | Órgão Gestor | Ato Jurídico / Função Comprovada | Limites e Observações Documentais | 
| ----- | ----- | ----- | ----- | 
| **App Carteira de Trabalho Digital / Portal Emprega Brasil (Gov.br)** | MTE | Protocolo de requerimento, consulta de habilitação, notificações digitais e interposição de recurso | Requer autenticação via **conta Gov.br**; abrange modalidades formais e domésticas no fluxo ordinário. | 
| **Sistema Facilita** | MTE (desenvolvido pela Dataprev) | Protocolo remoto de atendimento trabalhista com autenticação Gov.br | Não comprova que todos os e-mails regionais ou unidades físicas aceitem indistintamente todos os atos sem triagem. | 
| **SAAWeb / Postos SINE / SRTEs** | MTE / Rede Conveniada | Agendamento, atendimento presencial e recepção documental conforme competência local | Sujeito à disponibilidade de agenda e competência territorial da unidade. | 
| **Central Alô Trabalho 158** | MTE | Informação e orientação telefônica sobre Seguro-Desemprego (e agendamento em contextos documentados) | **Divergência oficial de horário:** página de Acesso à Informação (2020) informa seg–sex, **7h às 19h**; página da Ouvidoria informa seg–sáb, **7h às 22h** (Brasília). Notícia do MTE de jul/2026 confirma o número sem resolver o horário. | 
| **App Benefícios Sociais CAIXA / Portal Cidadão** | Caixa | Consulta de calendário, situação de parcelas e informações de pagamento | Exige credenciais próprias da Caixa; não substitui a CTPS Digital para protocolo de recurso. | 
| **App CAIXA Tem** | Caixa | Movimentação financeira de parcelas creditadas em Poupança Social Digital e geração de código para saque sem cartão | Finalidade estritamente transacional/bancária vinculada à conta digital. | 
| **Atendimento em Libras Caixa** | Caixa | Atendimento acessível por videochamada em Língua Brasileira de Sinais (`caixa.gov.br/libras`) | Confirmado para atendimento geral da Caixa; cobertura específica da fila de Seguro-Desemprego em aberto. | 
| **Telefone 0800 726 2492** | Caixa | Canal telefônico acessível divulgado em materiais da Caixa/FGTS (24/7) | Mantido apenas como **alternativa potencial**; sem comprovação documental de que execute a consulta específica de Seguro-Desemprego. | 

### 2.5. Auditoria de disponibilidade documental (o que foi encontrado vs. o que permanece sem confirmação)

Uma busca estruturada nas páginas institucionais da Caixa Econômica Federal localizou apenas orientações de nível cidadão (FAQ de Seguro-Desemprego, FAQ de Poupança Social Digital e diretório geral de telefones), não tendo sido encontrados manuais internos de operação da URA, fluxogramas de árvore de voz ou especificações técnicas de atendimento do 0800 726 0207.

Para evitar extrapolações não sustentadas por evidência, delimita-se estritamente o alcance dos achados:

* **Não confirmado — Causa da lacuna:** O posicionamento institucional da Caixa sobre sua Carta de Serviços (`caixa.gov.br/acesso-a-informacao/Paginas/acoes-e-programas.aspx`) não demonstra o motivo administrativo pelo qual o roteiro da URA não é publicado.

* **Não confirmado — Abrangência de rodapés:** A presença do número 0800 726 0207 foi verificada na amostra de páginas consultadas de benefícios, não sendo possível afirmar sua presença em "todos os rodapés" do portal da Caixa.

* **Não confirmado — Perfil atual de chamadas por celular:** O *Relatório de Gestão da Caixa de 2018* registra a possibilidade de acesso ao canal por telefone fixo ou celular à época, mas não fornece medição atual de tráfego móvel nem esgota as condições tarifárias vigentes.

* **Não confirmado — Origem de textos de terceiros:** A semelhança entre descrições de blogs não oficiais e regras do Alô Trabalho 158 não permite afirmar a origem editorial da transcrição de terceiros.

* **Documentos necessários para verificação:** Somente o acesso ao roteiro vigente da URA, ao caderno de especificações de atendimento do CAIXA Cidadão ou ao contrato/anexo técnico de operação da central (via pedido de Acesso à Informação) permitiria confirmar as camadas internas da chamada.

## 3. Fluxo Financeiro, Pagamento, Incidentes e Canais de Controle

### 3.1. Ordem operacional de crédito, modalidades de saque e oposição à conta digital

Enquanto o **art. 20 da Resolução CODEFAT nº 957/2022** estabelece de forma geral o pagamento em conta de titularidade do trabalhador (conta corrente, poupança, conta digital ou outros meios na impossibilidade), o detalhamento operacional da sequência de crédito decorre da **Carta de Serviços Gov.br** e do **FAQ de Poupança Social Digital da Caixa**:

1. **Conta indicada no requerimento:** Crédito efetuado na conta corrente ou poupança informada pelo trabalhador (na Caixa ou em outra instituição financeira);

2. **Conta existente na Caixa:** Na ausência de indicação válida, verificação de conta poupança ou conta fácil pré-existente de titularidade do beneficiário na Caixa;

3. **Poupança Social Digital (CAIXA Tem):** Abertura automática e crédito em conta digital gratuita;

4. **Saque presencial / sem conta:** Disponibilização para saque presencial quando não houver crédito em conta.

Quanto às formas de saque e restrições operacionais, distinguem-se três percursos comprovados:

* **Saque com Cartão Cidadão e senha:** Realizado em terminais de autoatendimento da Caixa, unidades lotéricas e correspondentes **Caixa Aqui** (observados os limites operacionais de cada canal);

* **Saque presencial em agência da Caixa:** Realizado no caixa humano mediante apresentação de documento oficial de identificação com foto e número do PIS/NIS, aplicável quando o trabalhador não possui Cartão Cidadão ou enfrenta impedimento no autoatendimento;

* **Saque sem cartão via CAIXA Tem:** Quando o valor é creditado na Poupança Social Digital, o saque em terminais ou lotéricas ocorre mediante geração de código autorizador diretamente no aplicativo CAIXA Tem, distinguindo-se do saque tradicional vinculado ao Cartão Cidadão.

* **Oposição à abertura/crédito em Poupança Social Digital:** Conforme o *FAQ de Poupança Social Digital da Caixa*, o trabalhador pode manifestar oposição ao crédito/abertura da conta digital pelos canais específicos indicados pela instituição (com antecedência ao processamento do pagamento, observadas as condições e prazos operacionais da Caixa), regra aplicável especificamente à Poupança Social Digital e não extensível indistintamente a qualquer modalidade de conta bancária.

### 3.2. Percursos para parcela emitida e não recebida

Quando o Evento 2 (emissão da parcela) ocorreu, mas o Evento 3 (recebimento) falhou, o tratamento institucional varia conforme a natureza da ocorrência:

* **Parcela não sacada e devolvida ao FAT (Reemissão administrativa):** Conforme o **art. 21, § 2º, da Resolução nº 957/2022**, parcelas disponibilizadas e não sacadas dentro do prazo regulamentar retornam ao FAT, exigindo solicitação de reemissão perante o MTE (via canais digitais ou rede de atendimento).

* **Parcela registrada como paga, mas não recebida / contestada:** Conforme o **art. 20, § 5º, da Resolução nº 957/2022** e a **questão 26 do FAQ do MTE**, caso o sistema indique pagamento não reconhecido pelo trabalhador, a apuração envolve o comparecimento a uma **agência/unidade pagadora da Caixa** para verificação da liquidação bancária e eventual formalização de contestação/reclamação administrativa junto ao MTE.

* **Reemissão por determinação judicial:** Hipótese excepcional em que o **Poder Judiciário** determina o desbloqueio ou reemissão de parcela após controvérsia administrativa.

### 3.3. Evidência histórica de dependência na liquidação interbancária (episódio de maio de 2023)

O *II Relatório Quadrimestral da Ouvidoria do MTE (21 de abril a 31 de agosto de 2023, p. 9)* documenta oficialmente que **45.335 parcelas** de Seguro-Desemprego programadas para pagamento em **16 de maio de 2023** foram devolvidas em razão de indisponibilidade operacional na liquidação via **TED** (Transferência Eletrônica Disponível), tendo sido regularizadas e pagas em **23 de maio de 2023**.

Esse registro primário comprova a interdependência entre o agente pagador (Caixa) e a infraestrutura do Sistema de Pagamentos Brasileiro (regulado pelo Banco Central) na etapa de transferência interbancária para contas de outros bancos. Contudo, o episódio não autoriza inferir que o Banco Central opere a URA telefônica ou intervenha nas etapas internas de consulta por voz.

### 3.4. Diferenciação entre canais de atendimento, ouvidoria, denúncia, supervisão e LAI

Os canais de escalonamento e controle possuem competências jurídicas distintas e não intercambiáveis:

| Canal / Instância | Natureza e Competência Efetiva | Quando Acionar | 
| ----- | ----- | ----- | 
| **SAC Caixa (0800 726 0101)** | Serviço de Atendimento ao Consumidor (1ª instância de reclamação bancária) | Falhas de atendimento bancário, problemas de crédito ou saque na Caixa. Não há evidência de que seja o gestor técnico da URA. | 
| **Ouvidoria Caixa (0800 725 7474)** | Instância recursal interna de atendimento (2ª instância) | Demandas não solucionadas satisfatoriamente pelo SAC ou agências da Caixa (exige protocolo prévio). | 
| **Canal de Denúncias da Caixa** | Apuração de indícios de fraude, corrupção ou ilícitos internos/externos | **Número confirmado:** **0800 721 0738** (página *Atendimento da Caixa* e *Relatório de Integridade/CORED 2025*). *Nota em aberto:* a página do SIC da Caixa ainda exibe um segundo número (`0800 721 0738` vs. numeração anterior divulgada no SIC), cuja validade operacional permanece sem confirmação. | 
| **Banco Central do Brasil (BCB)** | Regulador e supervisor do Sistema Financeiro Nacional | Registro de reclamação sobre serviços financeiros regulados (encaminhada à Caixa para resposta e usada para supervisão). Não decide mérito de Seguro-Desemprego. | 
| **Ouvidoria do MTE** | Canal de manifestações sobre o serviço | Reclamações sobre demora ou falha no atendimento, pelo Fala.BR. |
| **Canais de recurso do MTE** | Vias de impugnação administrativa | Revisão das decisões previstas no art. 27 da Resolução nº 957/2022, pelos canais próprios. | 
| **Plataforma Informa.BR (CGU)** | Pedidos de Acesso à Informação (Lei nº 12.527/2011 — LAI) | **Rota vigente desde 30/06/2026** (conforme comunicado da CGU e página do SIC da Caixa) para solicitar documentos públicos (como roteiro da URA, contratos ou especificações técnicas). O **Fala.BR** permanece ativo para manifestações de ouvidoria. | 

## 4. Ecossistema de Atores, Troca de Dados e Governança

### 4.1. Fluxo institucional de dados documentado vs. integração técnica em aberto

Os **arts. 64 a 67 da Resolução CODEFAT nº 957/2022** estabelecem formalmente o ciclo institucional de troca de informações entre o MTE e a Caixa na execução do pagamento:

1. O **MTE** habilita os beneficiários, emite e entrega os lotes de Documentos de Seguro-Desemprego à Caixa (**art. 65, caput**). Os recursos chegam à Caixa na qualidade de agente pagador (**art. 64**).
2. A **Caixa** executa o pagamento, informa ao sistema as parcelas pagas e não pagas (**art. 65, § 4º**) e devolve ao FAT os valores de parcelas disponibilizadas para saque e não sacadas no prazo (**art. 21 e art. 65, § 3º**).
3. O **MTE** gerencia a execução dos lotes e atesta os serviços (**art. 65, § 4º**). O **art. 66** disciplina a remuneração dos serviços bancários, e o **art. 67** prevê o relatório final de execução da Caixa ao Ministério.

**Questão técnica mantida em aberto:** Embora o fluxo em lote entre MTE e Caixa esteja normativamente comprovado, **não há documentação pública** que detalhe a arquitetura tecnológica da URA do 0800 726 0207 — especificamente, qual base interna da Caixa a URA consulta durante a chamada, se há atualização em tempo real ou apenas reflexo dos lotes processados, e qual interface conecta a telefonia aos sistemas bancários.

### 4.2. Papel da Dataprev e serviços de autenticação

A **Dataprev** atua como empresa pública de tecnologia da informação da Previdência e do Trabalho, desenvolvendo soluções para o MTE — a exemplo do sistema **Facilita** (`gov.br/trabalho-e-emprego/pt-br/servicos/facilita`), cujos protocolos digitais são autenticados por meio da **conta Gov.br**. Nos percursos digitais comprovados do Seguro-Desemprego (Carteira de Trabalho Digital, Emprega Brasil e Facilita), a **conta Gov.br** é o serviço oficial de identidade digital.

Por outro lado, não há evidência documental de que a Dataprev opere a infraestrutura telefônica da Caixa ou realize autenticação direta durante a chamada ao 0800 726 0207. Da mesma forma, distingue-se o uso do cadastro NIS/PIS e do Cartão Cidadão em serviços bancários/sociais gerais da Caixa das bases efetivamente consultadas pela fila telefônica do Seguro-Desemprego, cuja arquitetura permanece em aberto.

### 4.3. Separação estrutural dos atores da operação telefônica e contratos históricos

Para evitar a mistura entre atores comprovados e hipóteses contratuais, a governança operacional da chamada é decomposta em quatro papéis distintos:

1. **Atendente humano do CAIXA Cidadão (Confirmado):** Previsto na página oficial *Telefones da Caixa* dentro das janelas divulgadas de atendimento humano.

2. **Área interna gestora do serviço na Caixa (Em Aberto):** A estrutura organizacional interna da Caixa responsável pela gestão operacional e atualização da URA do 0800 726 0207 não é identificada nas páginas públicas consultadas.

3. **Eventual operador terceirizado de contact center (Em Aberto):** Registros históricos consultados — como a menção à empresa Plansul no *Contrato nº 7751/2019* e referências às empresas Atento Brasil S/A e Sollo Brasil Contact Center na *Planilha de Execução Contratual da Caixa (fevereiro de 2024)* — documentam relações contratuais pretéritas de telesserviços/atendimento com a Caixa naqueles períodos, mas **não comprovam** vigência em novembro de 2026 nem vinculação específica à fila de Seguro-Desemprego do 0800 726 0207.

4. **Eventual fornecedor de tecnologia/plataforma de URA (Em Aberto):** Não há evidência pública que identifique o provedor tecnológico da URA do CAIXA Cidadão.

### 4.4. Reclassificação dos atores institucionais, rede de pagamento e controle externo

Por fim, delimita-se com precisão a função de cada ator periférico ou institucional mencionado na jornada:

* **Agências da Caixa:** Atuam no saque presencial assistido (sem Cartão Cidadão) e na verificação/contestação de parcela registrada como paga e não recebida.

* **Unidades Lotéricas e Correspondentes Caixa Aqui:** Atuam exclusivamente como canais físicos de saque (mediante Cartão Cidadão e senha ou código do CAIXA Tem, dentro dos limites de valor estabelecidos), sem competência para análise administrativa do benefício.

* **Bancos destinatários (outras instituições financeiras):** Atuam exclusivamente na recepção do crédito quando o trabalhador indica conta de sua titularidade fora da Caixa.

* **Postos SINE e SRTEs:** Atuam na recepção de requerimentos, triagem documental e orientação administrativa vinculada ao MTE, sem operação sobre a liquidação bancária.

* **Aliant (canal de ética/denúncias):** Conforme documentação institucional de integridade da Caixa, relaciona-se à operação tecnológica do canal de denúncias de ilícitos, sem vínculo com a URA de benefícios.

* **TCU e CGU:** Exercem, respectivamente, o controle externo contábil/operacional sobre a administração pública federal e o controle interno/institucional (incluindo recursos de Acesso à Informação, como o Parecer CGU nº 1431/2014). Seu vínculo com a URA do 0800 726 0207 é meramente **institucional/geral**, não havendo acórdão ou relatório específico auditando a árvore de voz desta fila nas fontes verificadas.

## 5. Referências Verificadas e Vinculadas

### 5.1. Legislação e Atos Normativos

* **Lei nº 7.998, de 11 de janeiro de 1990** (arts. 10, 15, 18, 19 e 25-A — custeio pelo FAT, pagamento pelos bancos oficiais federais e competência normativa do CODEFAT): `https://www.planalto.gov.br/ccivil_03/leis/l7998compilado.htm`

* **Resolução CODEFAT nº 957, de 21 de setembro de 2022 (Versão Consolidada/Anotada)** (arts. 3º, 4º, 5º, 8º, 12, 18, 20, 21, 23, 24, 25–26, 27–31, 49, 53–54 e 64–67 — modalidades, habilitação automática, canais de requerimento, notificação eletrônica, prazos de disponibilização, ordem de pagamento, devolução de parcelas, defesa de 30 dias, recurso de 120 dias e designação expressa da Caixa no art. 64, § 1º): `https://portalfat.trabalho.gov.br/wp-content/uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf`

* **Índice de Resoluções CODEFAT por Assunto — Seguro-Desemprego** (atos modificadores: Resoluções nº 987/2023, nº 1.027/2025 e nº 1.043/2026): `https://portalfat.trabalho.gov.br/resolucoes-2/resolucoes-por-assunto/seguro-desemprego/`

* **Superior Tribunal de Justiça (STJ) — Tema Repetitivo 1.136** (legalidade da fixação infralegal de prazo máximo para requerimento do Seguro-Desemprego formal): `https://scon.stj.jus.br/SCON/pesquisar.jsp?b=ACOR&livre=1961072`

* **Governo Federal — Publicação da Lei nº 15.399/2026** (novas regras aplicáveis à concessão do Seguro-Defeso ao pescador artesanal): `https://www.gov.br/secom/pt-br/acompanhe-a-secom/noticias/2026/05/publicada-lei-que-fixa-novas-regras-para-concessao-do-seguro-desemprego-a-pescadores-no-periodo-do-defeso`

### 5.2. Portais Oficiais do Ministério do Trabalho e Emprego (MTE) e Gov.br

* **Carta de Serviços Gov.br — Solicitar o Seguro-Desemprego** (fluxo vigente, canais digitais/presenciais e ordem operacional de pagamento): `https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego`

* **Carta de Serviços Gov.br — Cadastrar recurso relativo ao Seguro-Desemprego** (atualizada em setembro de 2026; confirma prazo de 120 dias para revisão por indeferimento nas modalidades formal e doméstico): `https://www.gov.br/pt-br/servicos/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego`

* **FAQ Governamental — Seguro-Desemprego** (questão 26 sobre contestação de parcela paga não recebida e registro da divergência textual de prazo recursal): `https://www.gov.br/pt-br/temas/perguntas-frequentes-seguro-desemprego`

* **Carta de Serviços Gov.br — Solicitar Seguro-Defeso (Pescador Artesanal)** (distinção entre legado INSS e novos pedidos/recursos MTE a partir de 1º/11/2025): `https://www.gov.br/pt-br/servicos/solicitar-seguro-defeso-pescador-artesanal`

* **INSS — Pagamento de último lote legado do Seguro-Defeso (2026)**: `https://www.gov.br/inss/pt-br/assuntos/inss-paga-ultimo-lote-do-seguro-defeso-a-partir-desta-sexta-feira-23`

* **Sistema Facilita — MTE e Dataprev** (protocolo remoto autenticado via conta Gov.br): `https://www.gov.br/trabalho-e-emprego/pt-br/servicos/facilita`

* **Central Alô Trabalho 158 — Página de Acesso à Informação** (horário divulgado de seg a sex, 7h às 19h): `https://www.gov.br/trabalho-e-emprego/pt-br/assuntos/inspecao-do-trabalho/acesso-a-informacao/central-alo-trabalho-158`

* **Ouvidoria do MTE — Formas de Acesso** (horário divulgado para o 158 de seg a sáb, 7h às 22h): `https://www.gov.br/trabalho-e-emprego/pt-br/canais_atendimento/ouvidoria/ouvidoria/formas-de-acesso`

* **MTE — Notícia sobre canais de atendimento (julho de 2026)**: `https://www.gov.br/trabalho-e-emprego/pt-br/noticias-e-conteudo/2026/julho/saiba-como-acessar-os-canais-de-atendimento-do-ministerio-do-trabalho-e-emprego/`

* **Relatório de Atividades da Ouvidoria do MTE (2º Quadrimestre de 2023, p. 9)** (comprovação oficial da devolução de 45.335 parcelas por falha TED em 16/05/2023 e pagamento em 23/05/2023): `https://www.gov.br/trabalho-e-emprego/pt-br/canais_atendimento/ouvidoria/relatorios/relatorio-de-atividades-21-de-abil-a-31-de-agosto-ii-relatorio-quadrimestral-da-ouvidoria-do-mte.pdf`

### 5.3. Portais Oficiais da Caixa Econômica Federal, Controle Externo e LAI

* **Caixa — Telefones e Aplicativos** (divulgação do 0800 726 0207, atendimento eletrônico 24/7 e janelas humanas seg–sex 8h–21h e sáb 10h–16h): `https://www.caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx`

* **Caixa — FAQ de Seguro-Desemprego** (indicação do 0800 726 0207 para consulta de parcela e orientação para casos acima de 30 dias sem liberação): `https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx`

* **Caixa — FAQ Antiga de Seguro-Desemprego** (registrada apenas para evidenciar divergência documental sobre agências credenciadas na solicitação): `https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/perguntas-frequentes.aspx`

* **Caixa — FAQ de Poupança Social Digital no Seguro-Desemprego** (regras de crédito automático, movimentação CAIXA Tem e oposição à abertura/crédito): `https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes-poupanca-social-digital/Paginas/default.aspx`

* **Caixa — Canais de Atendimento Gerais** (SAC 0800 726 0101, Ouvidoria 0800 725 7474 e Canal de Denúncias 0800 721 0738): `https://www.caixa.gov.br/atendimento/Paginas/default.aspx`

* **Caixa — Atendimento em Libras**: `https://www.caixa.gov.br/libras`

* **Caixa — Serviço de Informação ao Cidadão (SIC)** (indicação do Informa.BR para pedidos LAI e registro da divergência de número de denúncia): `https://www.caixa.gov.br/acesso-a-informacao/Paginas/sic.aspx`

* **Caixa — Relatório de Gestão CORED / Integridade 2025** (confirmação do canal de denúncias 0800 721 0738): `https://www.caixa.gov.br/Downloads/caixa-integridade/relatorio-gestao-cored-2025.pdf`

* **Caixa — Relatório de Gestão 2018** (referência histórica de acesso fixo/móvel sem medição atual): `https://www.caixa.gov.br/Downloads/Caixa-Processo-de-Contas-Anuais-2018/Relatorio_de_gestao_2018.pdf`

* **Caixa — Planilha de Execução Contratual (Fevereiro de 2024)** (registro histórico sem comprovação de vigência ou vínculo direto com a fila estudada): `https://www.caixa.gov.br/Downloads/caixa-documentacao-basica-21/Execucao_Contratual_fev_2024.xlsx`

* **CGU — Migração de Pedidos de Informação para o Informa.BR (30/06/2026)**: `https://falabr.cgu.gov.br/web/cidadao/novo-informa-br`

* **Carta de Serviços Gov.br — Acessar informações de órgãos públicos (Informa.BR)**: `https://www.gov.br/pt-br/servicos/acessar-informacoes-de-orgaos-publicos`

* **Banco Central do Brasil — Registrar Reclamação contra Instituição Financeira**: `https://www.bcb.gov.br/meubc/registrar_reclamacao?nonamp=1%2F`

* **Parecer CGU nº 1431/2014 (Recurso LAI envolvendo a Caixa)** (evidência de controle institucional geral de transparência): `https://www.gov.br/acessoainformacao/pt-br/assuntos/recursos/recursos-a-cgu/mf/pa14312014.pdf`
