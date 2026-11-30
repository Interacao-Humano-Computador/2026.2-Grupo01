## Tabela de contribuição

| Data       | Contribuição                                                                                                  | Autor(es)     | Revisor(es) |
| ---------- | ------------------------------------------------------------------------------------------------------------- | ------------- | ----------- |
|15/11/2026 | Criação da página separada por estudante                                                                                           | Evellyn Rocha   | João Paulo            |

# Perfil 1: Estudante

**Responsável pelo Perfil:** Evellyn de Sousa Rocha

**Título do Cenário:** Acesso ao Material de Aula e Submissão de Atividade Avaliativa com Prazo Estipulado

---

# 1. Cenários

## 1.1. Introdução: Elaboração de Cenários

A elaboração dos cenários foi fundamentada na abordagem apresentada no livro *Interação Humano-Computador*, no Capítulo 6, que trata da organização do espaço de problema e utiliza cenários para descrever situações de uso, permitindo compreender os objetivos dos usuários, suas atividades, o contexto de utilização e as possíveis dificuldades encontradas durante a interação com um sistema.

Essa abordagem permite representar situações concretas relacionadas às necessidades dos usuários, contribuindo para identificar problemas e oportunidades de melhoria na interação.

Com base nessa fundamentação, foram elaborados cenários relacionados à funcionalidade de localização, realização e entrega de atividades pelo canal de uma disciplina no Microsoft Teams. Os cenários consideram tanto o fluxo habitual de utilização quanto situações problemáticas que podem ocorrer durante a submissão de uma atividade.

**Referência teórica:** *Interação Humano-Computador*, Capítulo 6 – Organização do Espaço de Problema, seção de elaboração de cenários.

![Referência teórica sobre cenários](../../../../assets/cenario_ref_eve.png.png)


**Figura 1 – Referência teórica sobre elaboração de cenários.**


*Fonte: Barbosa e Silva (2010).*

## 1.2. Localizar, realizar e entregar uma atividade no Microsoft Teams

**Atores:** Estudante.

Durante o período letivo, um estudante identifica que já cursou disciplinas em outra instituição de ensino superior e deseja solicitar o aproveitamento desses estudos para sua graduação na Universidade de Brasília. Para isso, precisa encaminhar uma solicitação contendo seus dados acadêmicos, as informações das disciplinas cursadas e os documentos necessários para análise.

Em vez de precisar localizar separadamente o procedimento no SEI, o estudante acessa o Microsoft Teams e entra no espaço destinado aos Serviços Acadêmicos. Nesse ambiente, localiza e seleciona a funcionalidade "Aproveitamento de Estudos e Dispensa de Componentes Curriculares".

Ao iniciar a solicitação, o sistema apresenta os dados acadêmicos do estudante, como nome, matrícula e curso, previamente preenchidos a partir das informações disponíveis no protótipo. O estudante confere esses dados e informa a instituição de ensino superior de origem, na qual cursou os componentes curriculares que deseja aproveitar.

Em seguida, realiza a associação entre as disciplinas cursadas na instituição de origem e os componentes curriculares correspondentes na UnB. Para cada associação, identifica a classificação do componente curricular, que pode ser Obrigatória, Optativa ou Módulo Livre.

Após preencher as informações, o estudante anexa os documentos necessários para a análise da solicitação: o Histórico Escolar Oficial e as Ementas das disciplinas cursadas, em formato PDF, respeitando o limite de tamanho estabelecido pela interface.

Com todas as informações preenchidas e os documentos anexados, o estudante acessa a etapa de revisão. Nela, confere os dados acadêmicos, a instituição de origem, as disciplinas associadas e os arquivos selecionados. Caso identifique alguma informação incorreta ou incompleta, retorna às etapas anteriores para realizar os ajustes necessários.

Após verificar que as informações estão corretas, seleciona a opção de envio da solicitação. O sistema apresenta uma confirmação de recebimento e disponibiliza um número de protocolo SEI simulado no protótipo, permitindo que o estudante identifique e acompanhe sua solicitação.

Por fim, o estudante acessa a área de acompanhamento para consultar a situação do pedido. A interface apresenta os estados da solicitação, como "Solicitação Recebida", "Em Análise pela Coordenação" e "Parecer Concluído". Dessa forma, o estudante consegue acompanhar o andamento do processo sem precisar iniciar sua navegação fora do ambiente do Teams no fluxo representado pelo protótipo.

## 1.3. PProblemas durante a solicitação de Aproveitamento de Estudos e Dispensa de Componentes Curriculares

**Atores:** Estudante.

Ao tentar solicitar o aproveitamento de disciplinas cursadas anteriormente, um estudante acessa os Serviços Acadêmicos pelo Microsoft Teams. Entretanto, por não estar familiarizado com o procedimento, encontra dificuldades para compreender quais informações e documentos são necessários para concluir a solicitação.

Ao iniciar o preenchimento, o estudante percebe que alguns dados acadêmicos já estão disponíveis na interface, mas não sabe se precisa alterá-los ou apenas confirmar sua correção. Em seguida, ao informar a instituição de origem e associar as disciplinas cursadas aos componentes curriculares da UnB, fica em dúvida sobre qual classificação deve selecionar entre Obrigatória, Optativa e Módulo Livre.

Durante o envio dos documentos, o estudante encontra dificuldades para identificar se o Histórico Escolar Oficial e as Ementas foram anexados corretamente e se os arquivos atendem aos formatos e limites de tamanho exigidos.

Após preencher todas as informações, o estudante chega à etapa de revisão, mas não consegue identificar facilmente se todos os campos obrigatórios foram preenchidos. Com receio de enviar uma solicitação incompleta, retorna às etapas anteriores para conferir novamente os dados e os documentos.

Mesmo após selecionar a opção de envio, o estudante precisa compreender se a solicitação foi efetivamente registrada e se o número de protocolo apresentado representa a confirmação do recebimento. Posteriormente, ao consultar o acompanhamento, também precisa identificar o significado de cada estado apresentado e compreender se existe alguma ação pendente de sua parte.

Essas dificuldades podem gerar insegurança, retrabalho e dúvidas sobre o andamento da solicitação, principalmente quando o estudante não conhece as etapas do procedimento acadêmico.



## 1.4. Análise dos cenários

A partir dos cenários apresentados, foram identificados pontos que podem ser considerados problemáticos e devem ser observados durante a avaliação e o reprojeto da interação:

A dificuldade para localizar a funcionalidade de Aproveitamento de Estudos e Dispensa de Componentes Curriculares no ambiente do Microsoft Teams.

A falta de clareza sobre os requisitos e documentos necessários para iniciar uma solicitação.

A possibilidade de o estudante não compreender quais dados acadêmicos já estão preenchidos e quais precisam ser informados manualmente.

A dificuldade para associar corretamente as disciplinas cursadas na instituição de origem aos componentes curriculares da UnB.

A dúvida sobre a classificação dos componentes curriculares entre Obrigatória, Optativa e Módulo Livre.

A possibilidade de anexar documentos incorretos, incompletos ou em formato não aceito pela interface.

A falta de clareza sobre os limites de tamanho e os formatos permitidos para os arquivos.

A dificuldade para identificar informações obrigatórias que ainda precisam ser preenchidas antes do envio.

A possibilidade de o estudante não compreender se a solicitação foi efetivamente enviada e registrada.

A falta de clareza sobre a finalidade do número de protocolo apresentado após a submissão.

A dificuldade para compreender os estados da solicitação durante o acompanhamento.

A ausência de informações suficientemente claras sobre o resultado da análise e as próximas etapas do procedimento.

Como recomendações para a interação, destacam-se a organização da funcionalidade em etapas bem definidas, a apresentação de instruções objetivas, o preenchimento automático dos dados acadêmicos disponíveis, a identificação clara dos campos obrigatórios, a disponibilização de orientações para associação das disciplinas, a validação dos documentos anexados e a apresentação de mensagens de confirmação e acompanhamento com estados compreensíveis.

## 1.5. Questionamento sistemático dos cenários

**Baseado na Tabela 6.1 do livro *Interação Humano-Computador*, de Barbosa e Silva (2010).**

A partir dos cenários elaborados, foram aplicadas perguntas exploratórias e de verificação para identificar informações importantes sobre a funcionalidade, suas condições de realização e possíveis dificuldades enfrentadas pelo estudante.

| Questão | Resposta aplicada à funcionalidade |
|---|---|
| Por que o estudante precisa solicitar o aproveitamento de estudos? | Porque deseja que disciplinas cursadas anteriormente sejam analisadas para possível aproveitamento ou dispensa de componentes curriculares de seu curso na UnB. |
| Por que é importante disponibilizar o serviço no Microsoft Teams? | Porque a proposta busca centralizar os serviços acadêmicos em um ambiente já utilizado pelos estudantes, facilitando o acesso à funcionalidade. |
| Como o estudante encontra a funcionalidade? | Acessando o Microsoft Teams, entrando no espaço de Serviços Acadêmicos e selecionando a opção de Aproveitamento de Estudos e Dispensa de Componentes Curriculares. |
| Como o estudante inicia a solicitação? | Conferindo os dados acadêmicos apresentados, informando a instituição de origem e preenchendo as informações solicitadas. |
| Como o estudante relaciona as disciplinas? | Associando cada disciplina cursada na instituição de origem ao componente curricular correspondente na UnB e selecionando sua classificação. |
| Quais classificações podem ser selecionadas? | Obrigatória, Optativa e Módulo Livre. |
| Quais documentos são necessários no fluxo representado? | Histórico Escolar Oficial e Ementas das disciplinas cursadas, anexados em formato PDF. |
| Por que a revisão é importante? | Porque permite que o estudante confira os dados informados, as associações realizadas e os documentos anexados antes do envio. |
| Como o estudante confirma que enviou a solicitação? | Verificando a mensagem de confirmação e o número de protocolo SEI simulado apresentado pelo protótipo. |
| Como o estudante acompanha o andamento do pedido? | Acessando a área de acompanhamento e consultando o estado atual da solicitação. |
| Quais estados são apresentados no protótipo? | Solicitação Recebida, Em Análise pela Coordenação e Parecer Concluído. |
| O que acontece após a submissão? | A solicitação fica registrada no fluxo representado pelo protótipo e pode ser acompanhada pelo estudante, enquanto a análise acadêmica é representada pela etapa da coordenação. |

## 1.6. Refinamento dos elementos dos cenários

**Baseado na Tabela 6.2 do livro *Interação Humano-Computador*, de Barbosa e Silva (2010).**

A tabela a seguir detalha os elementos envolvidos na solicitação de Aproveitamento de Estudos e Dispensa de Componentes Curriculares, considerando os objetivos, o ambiente, os atores, o planejamento, as ações, os eventos e a avaliação da interação.

| Elemento | Questões e respostas aplicadas à funcionalidade |
|---|---|
| **Objetivo** | **Por que o estudante precisa alcançar esse objetivo?** Para solicitar a análise de disciplinas cursadas anteriormente e verificar a possibilidade de aproveitamento ou dispensa de componentes curriculares de seu curso na UnB. |
| **Objetivo** | **Quais são as precondições?** O estudante precisa ter acesso ao Microsoft Teams, estar autenticado no ambiente e possuir informações acadêmicas e documentos referentes às disciplinas cursadas anteriormente. |
| **Objetivo** | **De quais informações precisa?** Nome, matrícula, curso, instituição de origem, identificação das disciplinas cursadas, componentes curriculares correspondentes na UnB e documentos comprobatórios. |
| **Objetivo** | **Quais informações são produzidas?** Dados da solicitação, associações entre disciplinas, documentos anexados, confirmação de envio e número de protocolo SEI simulado. |
| **Ambiente** | **Em que situações ocorre?** Quando o estudante deseja solicitar o aproveitamento de estudos ou a dispensa de componentes curriculares com base em disciplinas cursadas anteriormente. |
| **Ambiente** | **Quais recursos estão disponíveis?** Computador ou dispositivo móvel, acesso à internet e Microsoft Teams. |
| **Ambiente** | **Quais pressões existem?** Necessidade de compreender os procedimentos acadêmicos, reunir a documentação correta e acompanhar o andamento da solicitação. |
| **Ambiente** | **Quais tecnologias são utilizadas?** Microsoft Teams, interface de Serviços Acadêmicos, formulário de solicitação, recursos de anexação de arquivos e área de acompanhamento. |
| **Atores** | **Quem pode alcançar o objetivo?** Estudantes da Universidade de Brasília que desejam solicitar o aproveitamento de estudos ou a dispensa de componentes curriculares. |
| **Atores** | **Quais características podem auxiliar ou atrapalhar?** Familiaridade com plataformas digitais, conhecimento dos procedimentos acadêmicos, organização dos documentos e compreensão das classificações curriculares. |
| **Atores** | **De quem depende o alcance do objetivo?** Do estudante, responsável pelo preenchimento e envio das informações, da plataforma, responsável por disponibilizar os recursos de interação, e da coordenação, responsável pela análise acadêmica da solicitação. |
| **Atores** | **Quem depende do resultado?** O estudante, que precisa conhecer o resultado da análise, e a coordenação, que necessita das informações e dos documentos para avaliar o pedido. |
| **Planejamento** | **Como o estudante alcança o objetivo?** Acessa o Teams, entra em Serviços Acadêmicos, seleciona a funcionalidade, confere seus dados, informa a instituição de origem, associa as disciplinas, anexa os documentos, revisa e envia a solicitação. |
| **Planejamento** | **Quais estratégias alternativas existem?** O estudante pode retornar às etapas anteriores para corrigir informações ou substituir documentos antes de concluir o envio. |
| **Planejamento** | **Quais decisões precisa tomar?** Identificar a instituição de origem, selecionar os componentes curriculares correspondentes, definir a classificação de cada componente e verificar se os documentos anexados estão corretos. |
| **Planejamento** | **Quais são as consequências de uma decisão errada?** Informar dados incorretos, associar disciplinas inadequadamente, anexar documentos incompletos ou encaminhar uma solicitação que precise de correção. |
| **Ações** | **Quais ações são realizadas?** Abrir o Teams, acessar Serviços Acadêmicos, selecionar a funcionalidade, conferir os dados, informar a instituição de origem, associar disciplinas, anexar documentos, revisar e enviar a solicitação. |
| **Ações** | **Em que ordem?** As ações seguem uma sequência de acesso, preenchimento, associação de disciplinas, anexação de documentos, revisão, submissão e acompanhamento. |
| **Ações** | **Quais ações dependem de outras?** A revisão depende do preenchimento dos dados, da associação das disciplinas e da anexação dos documentos. O envio depende da conclusão e da conferência das etapas anteriores. |
| **Eventos** | **Quais eventos podem ocorrer?** Apresentação dos dados acadêmicos, validação dos campos, anexação de documentos, confirmação de envio, geração simulada do protocolo e atualização do estado da solicitação no protótipo. |
| **Eventos** | **Quais eventos podem atrapalhar?** Falhas de conexão, dificuldades no carregamento da interface, arquivos em formato inadequado, documentos acima do limite permitido, informações incompletas ou ausência de confirmação clara após o envio. |
| **Avaliação** | **Como o estudante interpreta o resultado?** Verificando a confirmação de envio, o número de protocolo apresentado e o estado atual da solicitação na área de acompanhamento. |
| **Avaliação** | **Como identifica possíveis problemas?** Percebendo mensagens de validação, campos não preenchidos, falhas na anexação de documentos ou ausência de confirmação da submissão. |
| **Avaliação** | **O que pode ser melhorado?** A clareza das instruções, a organização das etapas, a orientação para associação das disciplinas, a validação dos documentos e a apresentação dos estados e resultados da solicitação. |
---

# 2. Considerações finais

A elaboração dos cenários permitiu identificar as principais atividades realizadas pelo estudante ao utilizar o Microsoft Teams para solicitar o Aproveitamento de Estudos e Dispensa de Componentes Curriculares.

O cenário principal apresentou o fluxo esperado para a realização da solicitação, desde o acesso aos Serviços Acadêmicos até o envio e o acompanhamento do pedido. O cenário alternativo evidenciou possíveis dificuldades relacionadas ao preenchimento das informações, à associação das disciplinas, à anexação dos documentos e à compreensão do estado da solicitação.

A análise demonstrou a importância de oferecer uma interação organizada, com instruções claras, validações adequadas e feedback em cada etapa. Além disso, a integração proposta busca facilitar o acesso aos serviços acadêmicos ao centralizar a experiência no Microsoft Teams, evitando que o estudante precise navegar por diferentes ambientes para iniciar e acompanhar o procedimento representado no protótipo.

Os problemas identificados podem orientar a avaliação de IHC e contribuir para a proposição de melhorias na interface, tornando o processo mais compreensível, previsível e acessível ao estudante.

---

# 3. Referências bibliográficas

BARBOSA, Simone Diniz Junqueira; SILVA, Bruno Santana da. *Interação Humano-Computador*. Rio de Janeiro: Elsevier / Campus, 2010.

DIAPER, Dan. Hierarchical Task Analysis (HTA). In: DIAPER, Dan; STANTON, Neville (Eds.). *The Handbook of Task Analysis for Human-Computer Interaction*. Mahwah, NJ: Lawrence Erlbaum Associates, 2003. p. 67-142.

---

# 4. Agradecimentos

Agradeço à ferramenta de Inteligência Artificial ChatGPT pelo apoio durante o desenvolvimento deste documento, especialmente na organização do conteúdo, na estruturação e formatação das tabelas em Markdown e na adequação da apresentação do material para publicação no GitHub Pages. A ferramenta foi utilizada como apoio à elaboração e revisão da documentação, permanecendo a responsabilidade pelo conteúdo e pelas decisões do projeto com a autora.
 
# Histórico de Versão

| Versão | Data | Descrição | Autor(es) | Revisor(es) |
|---|---|---|---|---|
| 1.0 | 15/11 /2026 | Criação da página separada por estudante  | evellyn rocha | Lucas Sales |
| 1.1 | 20/11/2026 | Adição de informações que já estavam no git pages, poré m em outras paginas  não separadas por estudantes  | Evellyn Rocha | João Paulo |
