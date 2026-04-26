# miniguia-estudos-notebooklm


# 📚 Caderno Temático de SQL: Do Básico ao Avançado (via NotebookLM)
Este repositório contém a documentação e os resultados do meu projeto prático para a plataforma DIO, utilizando o Google NotebookLM como um assistente de estudos guiado por IA para dominar a linguagem SQL.
## 🎯 1. Contexto e Objetivos
**Assunto Escolhido:** SQL (Structured Query Language) - Foco em Análise de Dados.
**Contexto:** O SQL é a espinha dorsal da manipulação e extração de dados. A proposta deste caderno temático é utilizar o NotebookLM não apenas como um buscador, mas como um tutor interativo capaz de sintetizar conceitos complexos, comparar funções e gerar casos de uso práticos baseados em documentações oficiais e guias de mercado.
**Objetivos de Estudo:**
 * Consolidar o entendimento da sintaxe básica de consultas (filtros, agregações e ordenação).
 * Dominar o relacionamento de tabelas utilizando diferentes tipos de JOINs.
 * Avançar para técnicas complexas de análise, como CTEs (Common Table Expressions) e Window Functions (Funções de Janelamento).
 * Explorar o comportamento da IA (NotebookLM) na interpretação de documentações técnicas, documentando o processo de Engenharia de Prompts.
## 📂 2. Curadoria de Fontes
Para garantir que o NotebookLM gerasse respostas precisas e livres de "alucinações", alimentei a ferramenta com materiais de alta qualidade e com foco em diferentes dialetos e otimizações (arquivos anexados no projeto do NotebookLM em formato PDF/Texto):
 1. **PostgreSQL Official Documentation (Capítulos 2, 3 e 7):** A documentação oficial do Postgres, servindo como a "fonte da verdade" para a sintaxe rigorosa e funções avançadas. Link para a documentação
 2. **Mode Analytics - The SQL Tutorial for Data Analysis:** Um dos melhores guias práticos do mercado, excelente para trazer o contexto de negócios e resolução de problemas reais. Link para o tutorial
 3. **Use The Index, Luke! (Trechos selecionados):** Um guia focado em performance de banco de dados e indexação, utilizado para a parte avançada do estudo. Link para o site
 4. **SQL Style Guide (por Simon Holywell):** Utilizado para ensinar à IA as melhores práticas de formatação e legibilidade de código. Link para o guia
## 🛠️ 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)
Ao longo do estudo, percebi que perguntas genéricas geravam respostas rasas. Abaixo, documento a evolução dos meus prompts e as "cicatrizes" do processo.
### Cenário A: Entendendo JOINs
 * **Prompt Inicial (Ruim):** *"Me explique os tipos de joins em SQL."*
 * **O que a IA entregou:** Um texto genérico de dicionário, sem exemplos práticos, apenas dizendo que INNER JOIN junta tabelas.
 * **A "Cicatriz" (Dificuldade):** A resposta não me ajudava a visualizar como as tabelas se comportavam na prática ou como lidar com dados nulos.
 * **Prompt Refinado (Estratégico):** *"Aja como um analista de dados sênior. Usando as fontes fornecidas, explique a diferença entre INNER JOIN, LEFT JOIN e FULL OUTER JOIN. Para cada um, crie um exemplo prático usando duas tabelas hipotéticas: 'Clientes' e 'Pedidos'. Mostre como a tabela final ficaria após cada JOIN."*
 * **Resultado Final:** O NotebookLM gerou tabelas em markdown mostrando exatamente onde os valores NULL apareceriam em um LEFT JOIN quando um cliente não tem pedidos.
### Cenário B: Avançando para Window Functions
 * **Prompt Inicial (Ruim):** *"Como uso PARTITION BY?"*
 * **O que a IA entregou:** Um bloco de código complexo sem explicar a lógica por trás da divisão dos dados, confundindo com o GROUP BY.
 * **A "Cicatriz" (Dificuldade):** A IA assumiu que eu já sabia o conceito de *Window Functions* e pulou a parte didática.
 * **Prompt Refinado (Estratégico):** *"Com base no material do Mode Analytics, explique a diferença conceitual entre GROUP BY e as Window Functions (OVER (PARTITION BY)). Por que eu usaria uma Window Function em vez de um GROUP BY se eu quiser manter o detalhamento das linhas originais na minha consulta final? Cite a fonte."*
 * **Resultado Final:** Uma explicação brilhante sobre como o GROUP BY colapsa as linhas em uma única saída agregada, enquanto o PARTITION BY anexa o valor agregado a cada linha individual, mantendo a granularidade da tabela.
## 🎓 4. Miniguia de Estudo (Entrega Final)
### Resumos Estruturados
**1. O Básico: Seleção e Filtros**
 * **SELECT e FROM:** A base de tudo. Determinam *o que* você quer ver e *de onde* os dados virão.
 * **WHERE:** O filtro a nível de linha. Usado para excluir dados antes de qualquer cálculo acontecer.
 * **ORDER BY:** Organiza o resultado final (ASC para crescente, DESC para decrescente).
**2. Intermediário: Agregações e Relacionamentos**
 * **GROUP BY:** Agrupa linhas que têm os mesmos valores em linhas de resumo (ex: total de vendas por mês).
 * **HAVING:** O "WHERE" das agregações. Filtra os dados *depois* que eles foram agrupados (ex: mostrar apenas meses com total de vendas > 1000).
 * **JOINs:** Combinam colunas de uma ou mais tabelas baseadas em valores comuns. O LEFT JOIN é o mais seguro para análises, pois garante que você não perca os dados da sua tabela principal (tabela da esquerda) mesmo que não haja correspondência na tabela secundária.
**3. Avançado: Análise Complexa**
 * **CTEs (WITH):** Tabelas temporárias que existem apenas durante a execução da query. Excelentes para organizar queries longas, permitindo ler o código de cima para baixo.
 * **Window Functions:** Permitem fazer cálculos ao longo de um conjunto de linhas relacionadas à linha atual, sem colapsar os resultados. Essenciais para calcular "Soma Acumulada", "Média Móvel" e "Rankings" (RANK(), ROW_NUMBER()).
### Glossário de Conceitos
 * **Query:** Uma solicitação formal de informação ao banco de dados escrita em SQL.
 * **Primary Key (Chave Primária):** Uma coluna (ou conjunto de colunas) que identifica de forma única cada linha em uma tabela.
 * **Foreign Key (Chave Estrangeira):** Uma coluna que cria um link entre os dados de duas tabelas, referenciando a Primary Key de outra tabela.
 * **Schema (Esquema):** A estrutura lógica e organizacional do banco de dados (como as tabelas se conectam e seus tipos de dados).
 * **Null:** Representa a ausência de um valor em um banco de dados. Não é zero, nem um espaço em branco; é "desconhecido".
### 💡 Prompts Reutilizáveis para Revisão
Guarde estes prompts para usar no NotebookLM (ou no ChatGPT/Gemini) quando precisar revisar conceitos de SQL no futuro:
 1. **Revisão de Erros de Sintaxe:**
   > *"Estou recebendo um erro na minha query abaixo. Identifique o erro de sintaxe, corrija o código e me explique de forma didática o que eu fiz de errado, citando boas práticas: [COLE SUA QUERY AQUI]"*
   > 
 2. **Tradução de Lógica de Negócios:**
   > *"Preciso descobrir [INSIRA AQUI SUA PERGUNTA, ex: qual foi o produto mais vendido em cada estado no ano passado]. Tenho as tabelas [TABELA A] e [TABELA B]. Pense passo a passo em como estruturar essa query usando CTEs para manter o código limpo, e depois gere o SQL."*
   > 
 3. **Simulador de Entrevista (Flashcards):**
   > *"Com base nos documentos fornecidos, crie 5 perguntas de múltipla escolha focadas em [TÓPICO, ex: Window Functions], em um nível de dificuldade avançado. Não me dê as respostas logo de cara. Espere eu responder, avalie minha resposta e me explique o porquê se eu errar."*
   > 
