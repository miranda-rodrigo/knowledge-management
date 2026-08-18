Pesquisa aprofundada: Construir um sistema organizacional de conhecimento e contexto para o trabalho nativo de IA

Conduza uma investigação profunda e baseada em evidências sobre como as organizações devem capturar, estruturar, evoluir, recuperar e reutilizar o conhecimento gerado durante o trabalho humano + IA.

O contexto prático é um banco/fintech com cientistas de dados, analistas, engenheiros, especialistas de risco, product managers e times de negócio trabalhando em vários projetos simultâneos.

Não trate isso meramente como um problema de “sumarização de chat” ou de “memória de LLM”. Investigue-o como um problema de gestão de conhecimento organizacional e de engenharia de contexto para a era dos agentes de IA.

1. Defina o problema com precisão

Comece desenvolvendo um modelo conceitual claro do problema.

Considere um cientista de dados trabalhando por duas horas em um IDE habilitado para IA, como VS Code, Cursor, Claude Code, Codex ou ambientes semelhantes.

Durante essa sessão, a pessoa e a IA podem gerar:

* hipóteses;
* descobertas;
* regras de negócio;
* consultas SQL;
* tabelas e fontes de dados importantes;
* definições de features;
* premissas de modelo;
* definições de target;
* decisões arquiteturais;
* alternativas rejeitadas;
* experimentos;
* achados inesperados;
* interpretações dos dados;
* perguntas não resolvidas;
* informações sobre stakeholders;
* dependências;
* detalhes de implementação;
* ressalvas;
* decisões e seus racionais.

Grande parte desse conhecimento existe apenas dentro da conversa/janela de contexto e da memória de trabalho da pessoa.

Quando a sessão termina, conhecimento valioso pode desaparecer.

Investigue isso como o problema de primeiro nível:

Sessão → conhecimento persistente de projeto

Em seguida, investigue a amplificação organizacional:

Muitos funcionários × muitos projetos × muitas sessões × muitos agentes de IA.

A organização potencialmente possui um grande corpo distribuído de raciocínio e experiência, mas ele está fragmentado nas cabeças das pessoas, chats, sessões de IDE, notebooks, repositórios, Slack, documentos, tickets, SQL, dashboards e outros sistemas.

Um novo projeto pode se beneficiar enormemente do conhecimento gerado em projetos anteriores, mesmo quando esses projetos não eram idênticos.

Investigue o problema de segundo nível:

Conhecimento de projeto → conhecimento organizacional → contexto reutilizável para trabalho futuro

2. O conhecimento é temporal, não estático

Preste atenção especial ao fato de que o conhecimento organizacional muda.

Por exemplo:

Definição de target = bad30 MOB6

pode mais tarde se tornar:

Definição de target = ever30 MOB6

e depois:

Separar default do cliente, desligamento do emprego e não-repasses do empregador usando riscos concorrentes.

Simplesmente armazenar as três afirmações cria contradições.

O sistema precisa entender conceitos como:

* verdade atual;
* verdade histórica;
* decisões substituídas;
* datas de vigência;
* proveniência;
* confiança;
* conclusões conflitantes;
* racional para as mudanças;
* conhecimento específico de projeto versus conhecimento da organização.

Pesquise abordagens de grafos de conhecimento temporais, dados bitemporais, event sourcing, versionamento de conhecimento, proveniência, registros de decisão e memória temporal de agentes.

Explique quais conceitos são úteis e quais seriam complexidade desnecessária.

3. Desenvolva uma taxonomia do conhecimento organizacional

Determine que tipos de informação realmente devem ser capturados.

Considere categorias como:

Fatos

“A tabela X contém informações de folha de pagamento.”

Regras de negócio

“Contratos com a condição Y não podem ser refinanciados.”

Decisões

“Usaremos MOB6 como janela de performance.”

Racional

“MOB6 foi escolhido porque…”

Hipóteses

“O turnover do empregador pode prever default de crédito consignado.”

Experimentos

“Testamos X e obtivemos AUC Y.”

Abordagens que falharam

“O método X falhou porque…”

Consultas e código

“Use este SQL para construir a feature de histórico empregatício.”

Definições

“O que exatamente significa bad30?”

Linha de dados (lineage)

“A feature X vem da tabela Y por meio da transformação Z.”

Perguntas em aberto

“Ainda não sabemos se…”

Evidência externa

“O paper X sustenta a hipótese Y.”

Procedimentos

“Como reproduzir o experimento.”

Determine se tipos diferentes de conhecimento devem ter políticas diferentes de armazenamento, validação, expiração e recuperação.

4. Pesquise o estado da arte

Investigue o ecossistema atual em 2026.

Cubra pelo menos:

* engenharia de contexto;
* memória de agente;
* memória organizacional;
* gestão de conhecimento empresarial;
* RAG;
* GraphRAG;
* grafos de conhecimento;
* grafos de conhecimento temporais;
* busca semântica;
* bancos vetoriais;
* registros de decisão / ADRs;
* catálogos de dados;
* sistemas de metadados;
* lineage;
* event sourcing;
* proveniência do conhecimento;
* MCP;
* agent skills;
* agentes de IDE;
* memória de agentes de código;
* memória multiagente;
* memória institucional.

Pesquise ferramentas e arquiteturas concretas, incluindo quando for relevante:

* Mem0;
* Zep;
* Graphiti;
* Letta / MemGPT;
* LangMem / LangGraph;
* Microsoft GraphRAG;
* LlamaIndex;
* capacidades de agente/contexto da OpenAI;
* abordagens de memória/contexto do Anthropic Claude Code;
* Cursor;
* GitHub Copilot;
* Codex;
* servidores de memória baseados em MCP;
* sistemas de conhecimento no estilo Notion/Confluence;
* catálogos de dados como DataHub/OpenMetadata;
* startups emergentes e projetos open-source relevantes.

Não se limite a listar produtos.

Explique qual camada do problema cada produto resolve.

5. Investigue como organizações líderes estão abordando isso

Procure implementações reais, blogs de engenharia, pesquisa acadêmica, palestras em conferências, documentos de arquitetura e estudos de caso críveis.

Priorize:

1. fontes primárias;
2. papers acadêmicos;
3. documentação de engenharia;
4. estudos de caso técnicos críveis.

Investigue se as empresas estão começando a capturar traços de raciocínio e contexto de projeto, em vez de apenas documentos finais.

Olhe especialmente para engenharia de software, ciência de dados, bancos, serviços financeiros, consultorias, organizações de pesquisa e organizações que implantam um grande número de agentes de IA.

Separe práticas de produção demonstradas de ideias especulativas.

6. Projete uma arquitetura prática para um banco

Proponha uma arquitetura adequada a um banco/fintech regulado.

Não assuma que toda conversa deve se tornar automaticamente memória organizacional permanente.

Trate de:

* controle de acesso;
* PII;
* sigilo bancário;
* informação confidencial;
* permissões da fonte;
* auditabilidade;
* proveniência;
* alucinação;
* conclusões incorretas;
* retenção;
* exclusão;
* requisitos regulatórios;
* conhecimento gerado por modelo;
* validação humana.

Considere uma arquitetura como:

Trabalho humano + IA
→ captura da sessão
→ extração de conhecimento
→ classificação
→ validação
→ memória de projeto
→ camada de conhecimento organizacional
→ recuperação
→ construção de contexto
→ trabalho futuro humano/agente.

Determine se essa arquitetura é apropriada ou proponha uma melhor.

7. Resolva primeiro o problema de handoff da sessão

Projete o MVP mais simples que seja útil.

Fluxo de exemplo:

O desenvolvedor trabalha duas horas no IDE.

No fim:

/handoff

O sistema analisa a sessão e cria ou atualiza o conhecimento persistente de projeto.

Na manhã seguinte:

/resume

O agente reconstrói o contexto mínimo suficiente necessário para continuar.

Especifique exatamente o que /handoff deve extrair e o que /resume deve recuperar.

Avalie possíveis abordagens de armazenamento:

* Markdown;
* repositório Git;
* JSON/YAML;
* SQLite/Postgres;
* banco vetorial;
* grafo de conhecimento;
* combinações disso.

Prefira a arquitetura mais simples que funcione.

Mostre um exemplo de estrutura de diretórios e artefatos de exemplo.

8. Depois, escale da memória individual para a memória organizacional

Explique como o MVP poderia evoluir por estágios como:

Estágio 1

Handoff individual de sessão.

Estágio 2

Memória persistente de projeto.

Estágio 3

Busca no histórico do projeto.

Estágio 4

Recuperação de conhecimento entre projetos.

Estágio 5

Grafo de conhecimento organizacional.

Estágio 6

Agentes recebendo automaticamente contexto institucional relevante.

Conteste essa progressão se houver uma arquitetura melhor.

Para cada estágio, especifique:

* valor gerado;
* complexidade de implementação;
* infraestrutura necessária;
* implicações de governança;
* modos de falha;
* critérios para avançar ao próximo estágio.

9. Construção de contexto

Investigue como um agente futuro deveria receber conhecimento organizacional.

O objetivo NÃO deve ser:

“dar ao modelo tudo o que sabemos.”

Deve ser:

construir o menor contexto, de mais alta qualidade, necessário para a tarefa atual.

Pesquise técnicas de:

* recuperação semântica;
* travessia de grafo;
* recência;
* ponderação por autoridade;
* ponderação por proveniência;
* similaridade de projeto;
* filtragem temporal;
* sumários hierárquicos;
* compressão de contexto;
* alocação de orçamento de tokens;
* reranqueamento da recuperação.

Proponha um algoritmo prático de construção de contexto.

10. Exemplo bancário

Use um projeto realista de risco de crédito como exemplo contínuo.

Imagine que vários times já trabalharam em:

* crédito consignado;
* crédito pessoal;
* cartões de crédito;
* underwriting;
* cobrança;
* risco do empregador;
* fraude;
* modelos de PD;
* pricing;
* provisionamento.

Um novo cientista de dados começa um projeto de risco de crédito consignado.

Mostre como o sistema poderia descobrir conhecimento organizacional útil, como:

* definições anteriores de target;
* SQL relevante;
* fontes de dados;
* problemas conhecidos de leakage;
* achados de risco do empregador;
* experimentos de features;
* abordagens de modelagem que falharam;
* interpretações regulatórias;
* papers úteis;
* performance de modelos anteriores;
* decisões de stakeholders.

Mostre qual contexto realmente deveria ser entregue ao cientista de dados/agente.

11. Caso de negócio

Analise o valor econômico.

Possíveis benefícios incluem:

* redução de trabalho duplicado;
* onboarding mais rápido;
* ciclo de projeto mais curto;
* menos erros repetidos;
* preservação do conhecimento institucional;
* maior consistência;
* melhor performance dos agentes de IA;
* menor dependência de funcionários específicos;
* melhor auditabilidade;
* pesquisa mais rápida;
* melhor reuso de código e análise.

Proponha KPIs mensuráveis.

Por exemplo:

* tempo-até-contexto;
* tempo-até-o-primeiro-resultado-útil;
* percentual de conhecimento reutilizado;
* taxa de análise duplicada;
* taxa de erro repetido;
* tempo de onboarding;
* precisão da recuperação;
* percentual de conhecimento recuperado julgado útil;
* taxa de conhecimento obsoleto.

Discuta como estimar o ROI.

12. Modos de falha

Seja crítico.

Investigue riscos incluindo:

* acúmulo de lixo;
* conhecimento institucional alucinado;
* informação obsoleta;
* fatos contraditórios;
* documentação excessiva;
* preocupações com vigilância;
* funcionários mudando o comportamento porque tudo é capturado;
* vazamento de permissões;
* informação confidencial cruzando fronteiras de projeto;
* sobrecarga de contexto;
* recuperação de projetos superficialmente semelhantes, mas irrelevantes;
* sumários automatizados perdendo nuance importante;
* agentes reforçando erros organizacionais anteriores.

Explique como cada um deve ser mitigado.

13. Construir vs comprar

Determine o que provavelmente deve ser construído internamente versus comprado.

Para cada camada arquitetural, identifique produtos maduros, produtos emergentes e áreas em que uma implementação customizada pode criar valor estratégico.

Preste atenção especial a se o ativo proprietário valioso se torna o corpus estruturado da organização — de decisões, experimentos, regras de negócio, código, proveniência e contexto histórico — e não o banco vetorial ou o LLM subjacente.

14. Direção futura

Por fim, analise para onde esse campo provavelmente caminhará nos próximos 3–5 anos.

Considere um futuro em que um funcionário começa um projeto e um agente automaticamente diz:

“Três times investigaram problemas relacionados. Aqui estão as sete conclusões provavelmente relevantes, duas abordagens anteriores que falharam, as regras de negócio atuais, os datasets autoritativos, as pessoas que tomaram as decisões relevantes e quatro perguntas não resolvidas.”

Avalie o quão realista isso é.

Discuta se a infraestrutura de conhecimento organizacional poderia se tornar tão fundamental para empresas nativas de IA quanto:

* data warehouses;
* controle de versão;
* catálogos de dados;
* sistemas de documentação;
* busca empresarial.

Entregável final obrigatório

Produza um relatório prático estruturado como:

1. Sumário executivo
2. Definição precisa do problema
3. Framework conceitual
4. Taxonomia do conhecimento
5. Estado da arte em 2026
6. Paisagem tecnológica
7. Arquitetura de referência
8. MVP de handoff de sessão
9. Arquitetura de memória de projeto
10. Arquitetura de memória organizacional
11. Estudo de caso bancário
12. Governança e segurança
13. Caso de negócio e KPIs
14. Análise construir-vs-comprar
15. Roadmap de implementação: 30 dias / 90 dias / 1 ano
16. Modos de falha
17. Perspectiva futura
18. Recomendações concretas

Inclua diagramas de arquitetura quando forem úteis.

Para tecnologias e afirmações, distinga claramente entre:

* prática estabelecida;
* prática emergente;
* pesquisa experimental;
* especulação.

Cite fontes primárias sempre que possível e inclua links para os papers, repositórios, documentação técnica e produtos mais importantes.

O relatório deve, em última instância, responder:

Se eu fosse responsável por introduzir engenharia de contexto organizacional em um banco hoje, o que eu deveria construir nos próximos 30 dias, que arquitetura deveria preparar para o próximo ano, e o que eu deveria deliberadamente NÃO construir ainda?
