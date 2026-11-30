# Tabela de contribuição

| Data | Contribuição | Autor(es) | Revisor(es) |
|---|---|---|---|
| 15/11/2026 | Criação da página separada por estudante | Evellyn Rocha | João Paulo |
| 30/11/2026 | Adequação da modelagem CTT à funcionalidade de Aproveitamento de Estudos e Dispensa de Componentes Curriculares | Evellyn Rocha | João Paulo |

# Árvores de Tarefas Concorrentes (CTT – ConcurTaskTrees)

## 1. Introdução e Fundamentação Teórica

A modelagem em Árvores de Tarefas Concorrentes (CTT – ConcurTaskTrees) apoia a engenharia de Interação Humano-Computador (IHC) ao representar as tarefas realizadas pelos usuários e pelo sistema, identificando suas responsabilidades e as relações temporais entre as atividades.

Na análise da funcionalidade de Aproveitamento de Estudos e Dispensa de Componentes Curriculares, a modelagem CTT permite representar as etapas necessárias para que o estudante realize uma solicitação pelo Microsoft Teams, desde o acesso aos Serviços Acadêmicos até o envio e o acompanhamento do pedido.

A árvore de tarefas também permite identificar atividades sequenciais, tarefas que podem ser realizadas em qualquer ordem e operações executadas automaticamente pelo sistema, contribuindo para compreender a interação entre o estudante e a interface proposta.

## 2. Metodologia e Elementos do CTT

A metodologia utilizada nesta análise foi fundamentada no livro *Interação Humano-Computador*, de Barbosa e Silva (2010), e nos trabalhos de Fabio Paternò sobre modelagem de tarefas.

### 2.1. Categorias de Tarefas

No CTT, cada nó da árvore é classificado graficamente em uma das quatro categorias funcionais:

| Categoria | Descrição |
|---|---|
| **Tarefa Abstrata (Abstract Task)** | Representa um objetivo de alto nível ou um agrupamento hierárquico que engloba uma combinação de subtarefas de diferentes categorias. |
| **Tarefa do Usuário (User Task)** | Atividade cognitiva ou física realizada exclusivamente pela pessoa, sem interação direta com o sistema computacional. |
| **Tarefa Interativa (Interactive Task)** | Ação em que ocorre o diálogo direto e a troca de informações entre a pessoa e a interface do sistema. |
| **Tarefa do Sistema (System Task)** | Processamento ou ação executada automaticamente pelo próprio sistema, sem intervenção humana direta. |

### 2.2. Operadores Temporais (Notação de Paternò)

A relação temporal entre tarefas situadas no mesmo nível de decomposição é definida por operadores formais:

| Operador | Nome | Descrição | Exemplo |
|---|---|---|---|
| `>>` | Ativação Sequencial (Enabling) | A tarefa da direita só pode ser iniciada após a conclusão da tarefa da esquerda. | `T1 >> T2` |
| `[]>>` | Ativação com Passagem de Informação (Enabling with Information Passing) | A tarefa T2 inicia após o término de T1, recebendo as informações produzidas por T1. | `T1 []>> T2` |
| `[]` | Escolha Alternativa (Choice) | O usuário deve escolher entre T1 ou T2. O início da execução de uma desabilita imediatamente a outra. | `T1 [] T2` |
| `\|= \|` | Independência de Ordem (Order Independence) | Ambas as tarefas devem ser realizadas, mas podem ser executadas em qualquer sequência, sem interrupção mútua. | `T1 \|= \| T2` |
| `|||` | Tarefas Concorrentes (Interleaving) | As tarefas podem ser realizadas em paralelo ou com ações intercaladas, sem ordem fixa. | `T1 ||| T2` |
| `\|[]\|` | Tarefas Concorrentes Comunicantes (Synchronization) | As tarefas ocorrem concorrentemente e trocam informações em tempo real durante a execução. | `T1 \|[]\| T2` |
| `[>` | Desativação / Interrupção (Disabling) | A tarefa T1 é interrompida ou cancelada pela ativação da tarefa T2. | `T1 [> T2` |
| `\|>` | Suspensão e Retomada (Suspend / Resume) | A tarefa T1 é pausada por T2 e, ao término de T2, é retomada exatamente do ponto onde parou. | `T1 \|> T2` |

![Referência teórica sobre CTT](../../../../assets/ctt_ref_eve.png)

**Figura 1 – Referência teórica sobre Árvores de Tarefas Concorrentes (CTT).**

*Fonte: Barbosa e Silva (2010).*

## 3. Análise de Tarefas por Perfil de Usuário

### 3.1. Perfil: Estudante

**Responsável pelo perfil:** Evellyn de Sousa Rocha

**Tarefa analisada:** Solicitar Aproveitamento de Estudos e Dispensa de Componentes Curriculares pelo Microsoft Teams.

#### 3.1.1. Texto Explicativo e Contextualização

A tarefa analisada consiste em permitir que o estudante da Universidade de Brasília solicite o aproveitamento de disciplinas cursadas anteriormente e a possível dispensa de componentes curriculares de seu curso por meio de uma funcionalidade disponibilizada no Microsoft Teams.

Atualmente, o procedimento de solicitação é realizado por meio do Sistema Eletrônico de Informações (SEI). A proposta do projeto é disponibilizar o acesso a essa funcionalidade no canal UnB do Microsoft Teams, centralizando o serviço acadêmico em um ambiente já utilizado pelos estudantes.

Na abordagem CTT (ConcurTaskTrees), a atividade é representada por meio de tarefas abstratas, tarefas do usuário, tarefas interativas e tarefas do sistema.

Inicialmente, o estudante acessa o Microsoft Teams, entra no canal UnB e localiza a área de Serviços Acadêmicos. Em seguida, seleciona a funcionalidade de Aproveitamento de Estudos e Dispensa de Componentes Curriculares.

Ao iniciar a solicitação, o estudante confere seus dados acadêmicos apresentados pelo sistema, informa a instituição de origem e associa as disciplinas cursadas anteriormente aos componentes curriculares correspondentes na UnB. Para cada associação, pode selecionar uma das classificações disponíveis: Obrigatória, Optativa ou Módulo Livre.

Posteriormente, o estudante anexa os documentos necessários, representados pelo Histórico Escolar Oficial e pelas Ementas das disciplinas cursadas, em formato PDF. Após preencher as informações e anexar os documentos, realiza a revisão dos dados antes de solicitar o envio.

No fluxo representado pelo protótipo, o sistema apresenta uma confirmação de envio e um número de protocolo SEI simulado. O estudante também pode acessar a área de acompanhamento para consultar o andamento da solicitação, que apresenta os estados Solicitação Recebida, Em Análise pela Coordenação e Parecer Concluído.

As tarefas do usuário envolvem ações como acessar o canal, identificar a funcionalidade, informar a instituição de origem, selecionar os componentes curriculares e conferir os documentos. As tarefas interativas envolvem a utilização dos campos, seletores e recursos de anexação disponibilizados pela interface. Já as tarefas do sistema correspondem à apresentação dos dados acadêmicos, validação das informações, registro simulado do envio e exibição dos estados da solicitação.

É importante destacar que a geração do protocolo e o acompanhamento apresentados no protótipo são simulações da experiência proposta, não representando uma integração efetiva com o SEI.

#### 3.1.2. Relações Temporais e Categorização

**Nó raiz:** Solicitar Aproveitamento de Estudos e Dispensa de Componentes Curriculares pelo Microsoft Teams.

**Operadores utilizados:**

- `>>` (Ativação): indica que uma tarefa somente pode começar após a conclusão da tarefa anterior. É utilizado para representar a sequência de acesso ao Teams, localização da funcionalidade, preenchimento, revisão e envio da solicitação.
- `[]>>` (Ativação com passagem de informação): representa a passagem de informações produzidas em uma tarefa para a seguinte, como os dados acadêmicos e as informações das disciplinas utilizadas durante o preenchimento da solicitação.
- `[]` (Escolha alternativa): representa a seleção de uma classificação para o componente curricular, entre Obrigatória, Optativa e Módulo Livre.
- `|=|` (Independência de ordem): representa atividades que precisam ser realizadas, mas não possuem uma ordem obrigatória entre si, como anexar o Histórico Escolar Oficial e as Ementas.
- `|||` (Concorrência): pode representar atividades independentes que podem ocorrer de forma intercalada, sem uma ordem fixa, quando permitido pelo fluxo da interface.

**Principais tarefas do sistema:**

- Exibir o canal UnB e a área de Serviços Acadêmicos.
- Apresentar a funcionalidade de Aproveitamento de Estudos e Dispensa de Componentes Curriculares.
- Disponibilizar os dados acadêmicos do estudante.
- Apresentar os campos para informar a instituição de origem e associar as disciplinas.
- Validar as informações preenchidas.
- Disponibilizar os recursos para anexação dos documentos.
- Validar o formato e o tamanho dos arquivos anexados.
- Registrar o envio da solicitação no fluxo simulado pelo protótipo.
- Exibir a confirmação e o número de protocolo SEI simulado.
- Apresentar os estados de acompanhamento da solicitação.

#### 3.1.3. Estrutura de Decomposição e Operadores Temporais

A tarefa principal foi decomposta em seis etapas: acessar o serviço, iniciar a solicitação, preencher as informações acadêmicas, anexar os documentos, revisar e enviar a solicitação e acompanhar seu andamento.

**0. Solicitar Aproveitamento de Estudos e Dispensa de Componentes Curriculares pelo Microsoft Teams** — Tarefa Abstrata

- **1. Acessar o Serviço Acadêmico** — Tarefa Abstrata
  - 1.1. Abrir o Microsoft Teams — Tarefa do Usuário
  - 1.2. Acessar o canal UnB — Tarefa Interativa
  - 1.3. Acessar a área de Serviços Acadêmicos — Tarefa Interativa
  - 1.4. Exibir a funcionalidade de Aproveitamento de Estudos e Dispensa de Componentes Curriculares — Tarefa do Sistema
  - 1.5. Selecionar a funcionalidade desejada — Tarefa Interativa

- **2. Iniciar a Solicitação** — Tarefa Abstrata
  - 2.1. Apresentar os dados acadêmicos do estudante — Tarefa do Sistema
  - 2.2. Conferir nome, matrícula e curso — Tarefa do Usuário
  - 2.3. Informar a instituição de origem — Tarefa Interativa
  - 2.4. Confirmar os dados iniciais — Tarefa Interativa

- **3. Associar as Disciplinas** — Tarefa Abstrata
  - 3.1. Informar a disciplina cursada na instituição de origem — Tarefa Interativa
  - 3.2. Selecionar o componente curricular correspondente na UnB — Tarefa Interativa
  - 3.3. Selecionar a classificação do componente curricular — Tarefa Interativa
    - 3.3.1. Obrigatória — Alternativa
    - 3.3.2. Optativa — Alternativa
    - 3.3.3. Módulo Livre — Alternativa
  - 3.4. Conferir as associações realizadas — Tarefa do Usuário

- **4. Anexar os Documentos** — Tarefa Abstrata
  - 4.1. Anexar o Histórico Escolar Oficial em PDF — Tarefa Interativa
  - 4.2. Anexar as Ementas das disciplinas cursadas em PDF — Tarefa Interativa
  - 4.3. Validar o formato e o tamanho dos arquivos — Tarefa do Sistema
  - 4.4. Conferir os documentos anexados — Tarefa do Usuário

- **5. Revisar e Enviar a Solicitação** — Tarefa Abstrata
  - 5.1. Apresentar o resumo das informações preenchidas — Tarefa do Sistema
  - 5.2. Revisar os dados acadêmicos e as associações realizadas — Tarefa do Usuário
  - 5.3. Revisar os documentos anexados — Tarefa do Usuário
  - 5.4. Solicitar o envio da solicitação — Tarefa Interativa
  - 5.5. Registrar o envio no fluxo simulado pelo protótipo — Tarefa do Sistema
  - 5.6. Exibir a confirmação e o número de protocolo SEI simulado — Tarefa do Sistema

- **6. Acompanhar a Solicitação** — Tarefa Abstrata
  - 6.1. Acessar a área de acompanhamento — Tarefa Interativa
  - 6.2. Consultar o estado atual da solicitação — Tarefa Interativa
  - 6.3. Exibir o estado Solicitação Recebida — Tarefa do Sistema
  - 6.4. Exibir o estado Em Análise pela Coordenação — Tarefa do Sistema
  - 6.5. Exibir o estado Parecer Concluído — Tarefa do Sistema

As etapas principais seguem uma relação sequencial (`>>`), pois o estudante precisa concluir o acesso e o preenchimento das informações antes de revisar e enviar a solicitação.

Na etapa de associação das disciplinas, a classificação do componente curricular representa uma escolha alternativa (`[]`), pois o estudante seleciona a opção correspondente entre Obrigatória, Optativa e Módulo Livre.

Na etapa de anexação, o Histórico Escolar Oficial e as Ementas são documentos necessários. Como não existe uma ordem obrigatória para anexá-los, essas tarefas podem ser representadas pela independência de ordem (`|=|`).

Após o envio, o sistema apresenta a confirmação e o protocolo simulado. Posteriormente, o estudante pode consultar o andamento da solicitação na área de acompanhamento.

#### 3.1.4. Diagrama Gráfico CTT

O diagrama gráfico representa a decomposição hierárquica da tarefa principal e as relações temporais entre suas subtarefas, considerando as categorias de tarefas descritas anteriormente.

**Figura 2 – Árvore de Tarefas Concorrentes (CTT) da funcionalidade de Aproveitamento de Estudos e Dispensa de Componentes Curriculares.**

![Árvore CTT da funcionalidade de Aproveitamento de Estudos](../../../../assets/ctt_aproveitamento_eve.png)

*Fonte: Elaborado pela autora.*


## 4. Referências Bibliográficas

BARBOSA, Simone Diniz Junqueira; SILVA, Bruno Santana da. *Interação Humano-Computador*. Rio de Janeiro: Elsevier / Campus, 2010.

PATERNÒ, Fabio. *Model-Based Design and Evaluation of Interactive Applications*. London: Springer-Verlag, 1999.

PATERNÒ, Fabio. ConcurTaskTrees: An Engineered Notation for Task Models. In: DIAPER, Dan; STANTON, Neville (Eds.). *The Handbook of Task Analysis for Human-Computer Interaction*. Mahwah, NJ: Lawrence Erlbaum Associates, 2003. p. 483–503.

## 5. Agradecimentos à Inteligência Artificial

Agradeço ao ChatGPT pelo apoio na organização e formatação deste documento em Markdown, na estruturação das tabelas e na revisão textual. A ferramenta também auxiliou na elaboração da representação visual da árvore CTT e na adequação do conteúdo para publicação no GitHub Pages. A análise, as decisões de modelagem e a validação do conteúdo permanecem sob responsabilidade da autora.

# Histórico de Versão

| Versão | Data | Descrição | Autor(es) | Revisor(es) |
|---|---|---|---|---|
| 1.0 | 15/11/2026 | Criação da página separada por estudante | Evellyn Rocha | Lucas Sales |
| 1.1 | 20/11/2026 | Adição de informações que já estavam no GitHub Pages, porém em outras páginas não separadas por estudantes | Evellyn Rocha | João Paulo |
