# 🎬 Projeto IMDB Movies — Power BI

Projeto desenvolvido para a disciplina **Business Intelligence II** (CEUB), como parte do **Exercício Prático I — Do Power Query ao Dashboard**. O objetivo foi aplicar todo o fluxo de um projeto de BI: ingestão de dados via CSV, tratamento e limpeza no Power Query (ETL), modelagem com colunas e medidas DAX, construção de um dashboard interativo e publicação/versionamento do projeto.

---

## 📌 Descrição do Projeto

O projeto utiliza um dataset público de filmes do IMDB, contendo informações como título, ano de lançamento, gênero, duração, nota IMDB, orçamento, faturamento (bilheteria mundial), local de filmagem, entre outras. A partir desses dados, foi construído um pipeline completo no Power BI (Power Query + DAX) até um dashboard final que responde a perguntas de negócio sobre a indústria cinematográfica.

## ❓ Perguntas de Negócio

O projeto foi guiado por duas perguntas de negócio principais:

1. **Quais gêneros de filmes têm mais nominações ao Oscar?**
2. **Quais eram os gêneros mais comuns antes dos anos 2000?**

---

## 🔗 Links

- **Repositório GitHub:** https://github.com/Dudsz76/Imd_final

---

## 🖼️ Print do Dashboard



`[INSERIR IMAGEM DO DASHBOARD AQUI]`

---

## 🛠️ Etapas do Projeto

### 1. Preparação e Carga de Dados
- Criação da pasta `projeto_imdb` via terminal, para organização do projeto.
- Importação do arquivo CSV do dataset de filmes para o Power BI.
- Acesso ao **Power Query** (editor de transformação de dados) para dar início ao tratamento (ETL).
- Primeira análise exploratória dos dados no Power Query, identificando problemas como colunas desnecessárias, valores nulos, duplicatas e formatos inconsistentes.

### 2. Tratamento de Dados (ETL — Power Query)
- **Nome da tabela:** renomeada para `imdb_movies`.
- **Cabeçalhos:** promoção da primeira linha como cabeçalho correto das colunas.
- **Limpeza de colunas:** remoção da coluna `link` (dado desnecessário) e de todas as colunas com mais de 90% de valores vazios.
- **Integridade de dados:** remoção de duplicatas com base na coluna `id`, garantindo que cada filme apareça apenas uma vez.
- **Tradução:** renomeação de todos os cabeçalhos de colunas para o português, feita de uma só vez via barra de fórmulas M (ex: `Title` → `Título`, `Year` → `Ano`, `Genre` → `Gênero`).
- **Tipos de dados:** coluna `Ano` convertida para número inteiro; colunas `Orçamento` e `Faturamento` convertidas para moeda/decimal fixo.
- **Padronização de texto:** títulos dos filmes convertidos para letras maiúsculas.
- **Limpeza de campos:** na coluna de Gêneros, mantido apenas o primeiro gênero listado, descartando os demais separados por vírgula.
- **Análise de qualidade:** verificação de linhas com nota IMDB vazia e exclusão dessas linhas do dataset.
- **Divisão de texto:** criação da coluna `duracao em minutos (total)` (número inteiro), extraindo os minutos totais a partir de textos como "1h 38m"; colunas de apoio criadas no processo foram removidas do modelo.
- **Falsos nulos:** substituição de strings vazias por valores `null` reais na coluna `filming location`.
- **Coluna condicional (Power Query):** criação da coluna `classificacao_duracao`, classificando filmes com duração ≤ 65 minutos como "Curta metragem" e os demais como "Longa metragem" (com tratamento de possíveis erros).
- **Finalização ETL:** carregamento dos dados tratados para o modelo de dados do relatório.

### 3. Modelagem e DAX
- **Tratamento de nulos (DAX):** coluna calculada baseada em "local de filmagem", substituindo valores nulos pelo termo **"Desconhecido"**.
- **Coluna condicional (DAX):** coluna `Status de Crítica`, classificando filmes com Nota IMDB ≥ 80 como **"Excelente"** e os demais como **"Comum"**.
- **Medida — Contagem de filmes:** medida DAX que calcula a quantidade total de filmes no dataset.
- **Medida — Performance:** medida DAX que calcula a média da nota IMDB apenas para filmes lançados a partir do ano 2000.
- **Medida — Resultado Financeiro Total:** medida DAX que soma, para todos os filmes, a diferença entre `gross_worldwide` e `budget`, indicando se a indústria teve lucro ou prejuízo no total.

### 4. Visualização e Dashboard
- Criação de um **gráfico de barras** com os gêneros de maior receita bruta.
- Construção de um dashboard livre, contendo visuais que respondem às perguntas de negócio propostas e que incorporam as três medidas DAX criadas (contagem de filmes, média de nota pós-2000 e resultado financeiro total).

### 5. Versionamento e Publicação
- Arquivo salvo no formato `.pbip` como `projeto_imdb.pbip`.
- Repositório Git local iniciado via terminal na pasta do projeto.
- Projeto publicado no GitHub (repositório público, link acima).
- Dashboard publicado no **Power BI Service** (link acima).

---

## 📁 Estrutura do Arquivo `.pbip`

O projeto utiliza o formato **PBIP (Power BI Project)**, que separa o arquivo `.pbip` de duas pastas complementares:

- `imdb_movies_final_3.0.Report/` → definições do relatório (páginas, visuais, layout do dashboard).
- `imdb_movies_final_3.0.SemanticModel/` → modelo semântico (tabelas, colunas, relacionamentos e medidas DAX descritas acima).

Esse formato facilita o versionamento via Git, permitindo acompanhar as alterações de modelo e relatório de forma independente e legível em texto.

---

## 🧰 Ferramentas Utilizadas
- Power BI Desktop
- Power Query (linguagem M)
- DAX (Data Analysis Expressions)
- Git / GitHub
- Power BI Service (publicação do dashboard)

---

## 👤 Autor
Projeto desenvolvido para a disciplina de **Business Intelligence II** — CEUB.
