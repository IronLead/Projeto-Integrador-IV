# 🚀 BI PARA GESTÃO DE ESTOQUE E SUPRIMENTOS — CPTM (ERP ALVO)

> **Projeto:** Business Intelligence para Gestão de Estoque e Suprimentos — CPTM (ERP ALVO)  
> **Etapas documentadas:** MVP I (Sprint 1: Pipeline de Dados e Modelo Analítico) + MVP II (Dicionário de Dados, Linhagem do Código e Biblioteca de Medidas)  
> **Organização estudada:** Companhia Paulista de Trens Metropolitanos (CPTM)  
> **Instituição:** FATEC Logística • 4º Semestre • Disciplina API IV • Prof. Newton

---

## 📑 Sumário

| Seção | Conteúdo |
| :--- | :--- |
| [1. O que é este projeto](#-1-o-que-é-este-projeto) | Visão geral das duas entregas e mapa de leitura |
| [2. Objetivo do projeto](#-2-objetivo-do-projeto) | Objetivos específicos |
| [3. Estrutura do repositório](#-3-estrutura-do-repositório) | Pastas e arquivos |
| [4. Coleta e descrição das bases de dados](#-4-coleta-e-descrição-das-bases-de-dados) | Dimensões e fatos |
| [5. Arquitetura do modelo de dados — Star Schema](#-5-arquitetura-do-modelo-de-dados--star-schema) | Modelo, vantagens e configuração no Power BI |
| [6. Chaves sintéticas de ligação (`ID_*`) e rastreabilidade](#-6-chaves-sintéticas-de-ligação-id_-e-rastreabilidade) | Chaves, relacionamentos, dicionário de colunas e auditoria |
| [7. Pipeline de ETL em Python](#-7-pipeline-de-etl-em-python-etl_cptm_powerbipy) | Linhagem do código, tecnologias e decisões técnicas |
| [8. O relatório RES47 e por que ele não virou tabela](#-8-o-relatório-res47-e-por-que-ele-não-virou-tabela) | Exclusão deliberada do pipeline |
| [9. Conclusões dos tratamentos](#-9-conclusões-dos-tratamentos) | Integridade referencial e Curva ABC |
| [10. Biblioteca de medidas DAX (`_Medidas`)](#-10-biblioteca-de-medidas-dax-_medidas) | 32 medidas prontas para os painéis |
| [11. Manual operacional](#-11-manual-operacional-como-atualizar-os-dados) | Como atualizar os dados |
| [12. Resultados esperados (Dashboard Power BI)](#-12-resultados-esperados-dashboard-power-bi) | Painéis planejados |
| [13. Status atual e próximos passos](#-13-status-atual-e-próximos-passos) | Sprints e etapas futuras |

---

## 📌 1. O que é este projeto

O projeto é a entrega funcional de um pipeline de dados 100% automatizado em Python que extrai, limpa e organiza os relatórios brutos do ERP ALVO da CPTM, transformando-os em um modelo de dados pronto para análise no Power BI. Ele já entrega valor de ponta a ponta — dados confiáveis, chaves de ligação padronizadas e um modelo Star Schema funcional — mesmo antes das camadas mais avançadas (alertas, previsões e Curva ABC completa) previstas para as próximas sprints.

O trabalho foi dividido em dois MVPs, ambos reunidos neste documento:

- **MVP I (Sprint 1):** pipeline de ETL, modelo Star Schema e Curva ABC.
- **MVP II:** documenta **como e por que** cada decisão foi tomada e entrega a camada de medidas que sustenta os painéis:
  - **Rastreabilidade:** de qual arquivo e coluna do ERP ALVO nasceu cada chave `ID_*`, e qual regra a transformou.
  - **Linhagem do código:** como o script `etl_cptm_powerbi.py` está organizado, função por função e tabela por tabela.
  - **Decisões técnicas:** por que Calamine, Unpivot, Parquet, Star Schema e a exclusão do relatório RES47.
  - **Biblioteca DAX:** as 32 medidas da tabela `_Medidas`, prontas para os dashboards.
  - **Manual operacional:** como o usuário final guarda um relatório novo, executa a atualização e confere o resultado, ligado a cada seção acima.

### Mapa de leitura

| Seção | Pergunta que responde | Documento de apoio (`02_Documentacao/`) |
| :--- | :--- | :--- |
| [6. Chaves e rastreabilidade](#-6-chaves-sintéticas-de-ligação-id_-e-rastreabilidade) | De onde veio cada chave e que tratamento recebeu? | `Dicionario_Colunas_ID_Processados_PowerBI` |
| [7. Pipeline de ETL](#-7-pipeline-de-etl-em-python-etl_cptm_powerbipy) | Como o ETL está organizado e o que cada função faz? | `etl_cptm_powerbi.py` (raiz do projeto) |
| [5. Star Schema](#-5-arquitetura-do-modelo-de-dados--star-schema), [7. Pipeline](#-7-pipeline-de-etl-em-python-etl_cptm_powerbipy) e [8. RES47](#-8-o-relatório-res47-e-por-que-ele-não-virou-tabela) | Por que essas tecnologias e escolhas de modelagem? | `Explicacao_Engine_Rust_Calamine`, `Explicacao_Unpivot_Melt`, `Explicacao_Formato_Parquet`, `Explicacao_Modelo_Star_Schema`, `Relacionamentos_PowerBI_CPTM`, `Explicacao_Uso_Arquivo_RES47` |
| [10. Biblioteca DAX](#-10-biblioteca-de-medidas-dax-_medidas) | Quais medidas existem e como criá-las? | `Guia_Medidas_DAX_CPTM` |
| [11. Manual operacional](#-11-manual-operacional-como-atualizar-os-dados) | Onde guardo um relatório novo, como atualizo os dados e como sei que deu certo? | Manual de respostas (usuário final) |

---

## 🎯 2. Objetivo do projeto

Desenvolver um pipeline automatizado de dados e um modelo de Business Intelligence para controle de estoque, consumo histórico, reposição e fluxo de aprovações do ERP ALVO da CPTM, com os seguintes objetivos específicos:

1. Extrair, tratar e consolidar dados brutos de múltiplos relatórios do ERP ALVO.
2. Implementar a classificação de Pareto (Curva ABC) diretamente no pipeline de ETL.
3. Garantir integridade referencial entre tabelas dimensão e fato em formato Star Schema.
4. Exportar os dados tratados em formato otimizado Apache Parquet.
5. Entregar painéis analíticos interativos no Power BI para suporte à decisão logística.

---

## 📂 3. Estrutura do repositório

```text
CPTM/
├── 01_Bases_ERP/
│   ├── Dimensoes/                           # Arquivos brutos de Dimensões (Produtos, CC, Estrutura)
│   │   ├── 01_Produtos                      ← 1. PROD_20260824
│   │   ├── 02_Estrutura_Organizacional      ← 0. Estrutura Organizacional_20260824
│   │   └── 03_Centros_de_Custo              ← 3. Centro de Custo_20260824
│   ├── Fatos/                               # Arquivos brutos de Fatos (RES34, RES43, RES75, RES82, Workflow)
│   │   ├── Requisicoes_Workflow             ← 8. Movimentações Materiais_20260825
│   │   ├── RES34_Estoque_Almoxarifado       ← 4. RES34_20260824
│   │   ├── RES43_Planejamento_Reposicao     ← 2. RES43 Essencial / Estratégico / Normal_20260824
│   │   ├── RES47_Estoque_Consumo            ← 5. RES47_20260824
│   │   ├── RES75_Consumo_PCA_Historico      ← 6. RES75_20260824
│   │   └── RES82_Movimentacoes_Estoque      ← 7. RES82_20260825
│   └── Processados_PowerBI/                 # Arquivos limpos e tratados (CSV e PARQUET) prontos para o Power BI (saída do ETL)
├── 02_Documentacao/                         # Documentação acadêmica e técnica oficial
├── 03_Modelos_PBIX/                         # Arquivo de projeto do Power BI (.pbix)
├── etl_cptm_powerbi.py                      # Script principal de ETL em Python (Pandas/PyArrow/Calamine)
└── STATUS.md                                # Registro do status e progresso do projeto
```

---

## 📊 4. Coleta e descrição das bases de dados

Os dados foram extraídos diretamente dos relatórios operacionais do ERP ALVO da CPTM e organizados em duas categorias: **Dimensões** (cadastros) e **Fatos** (transações).

### A. Tabelas de Dimensão (Cadastros)

| Tabela | Descrição | Volume | Atributos Principais |
| :--- | :--- | :--- | :--- |
| `dProdutos` | Catálogo geral de materiais da CPTM | 56.830 produtos | Código Reduzido, Código Estruturado, Descrição, Unidade de Medida, Classe, Grupo, Subgrupo, Preço Médio |
| `dCentroCusto` | Unidades organizacionais requisitantes/consumidoras | 5.840 centros de custo | Código Estruturado (`1.10.00.0.0`), Sigla, Descrição, Status (Ativo/Inativo) |
| `dEstruturaOrganizacional` | Hierarquia corporativa da CPTM | 159 siglas ativas | Sigla, Diretoria, Gerência, Departamento, Linha Ferroviária |
| `dCalendario` | Dimensão temporal (gerada via script) | 6.209 dias (2014–2030) | Data, Ano, Mês, Trimestre, Semestre, Dia da Semana, Flag Dia Útil/Fim de Semana |

### B. Tabelas de Fato (Transações)

| Tabela | Relatório de Origem | Descrição | Volume (Parquet) |
| :--- | :--- | :--- | :--- |
| `fConsumoHistorico_RES75` | RES75 | Histórico de consumo (2014–2026) e PCA (Pesquisa de Consumo Anual) | 2,6 MB |
| `fEstoque_Almoxarifado_RES34` | RES34 | Fotografia de saldos físicos e financeiros em estoque | 801 KB |
| `fMovimentacoes_RES82` | RES82 | Entradas, saídas, devoluções e transferências entre almoxarifados | 3,9 MB |
| `fPlanejamento_RES43` | RES43 | Planejamento de reposição (Normal, Essencial, Estratégico) | 129 KB |
| `fRequisicoes_Workflow` | Workflow | Fluxo de aprovação de requisições de compra (SLA) | 4,8 MB |

> O relatório **RES47** também integra a pasta de bases, mas foi usado apenas como diagnóstico e não gerou tabela (ver [seção 8](#-8-o-relatório-res47-e-por-que-ele-não-virou-tabela)).

---

## 🏗️ 5. Arquitetura do modelo de dados — Star Schema

O modelo adota o **Star Schema (Esquema em Estrela)**, padrão da indústria para Data Warehouse e BI: tabelas de **Dimensão** (contexto — "quem, o quê, quando, onde") no topo, filtrando tabelas de **Fato** (eventos numéricos — quantidade, valor, SLA) na base.

```mermaid
graph TD
    dCal["dCalendario (Tempo)"] -->|1:N| fMov["fMovimentacoes_RES82"]
    dCal -->|1:N| fEst["fEstoque_Almoxarifado_RES34"]
    dCal -->|1:N| fReq["fRequisicoes_Workflow"]
    dCal -->|1:N| fPla["fPlanejamento_RES43"]

    dProd["dProdutos (Materiais + Curva ABC)"] -->|1:N| fCon["fConsumoHistorico_RES75"]
    dProd -->|1:N| fEst
    dProd -->|1:N| fPla
    dProd -->|1:N| fMov

    dEstOrg["dEstruturaOrganizacional"] -->|1:N| dCC["dCentroCusto"]
    dCC -->|1:N| fCon
    dCC -->|1:N| fReq
    dCC -->|1:N| fPla
```

**Por que este modelo é vantajoso no Power BI (motor VertiPaq):**
- **Compressão colunar otimizada**: dimensões pequenas + fatos ordenados comprimem com eficiência de até 90%.
- **Contexto de filtro limpo**: a propagação ocorre só no sentido Dimensão ➔ Fato, sem necessidade de relacionamentos bidirecionais.
- **Zero ambiguidade**: dimensões desduplicadas eliminam relacionamentos N:N e contagens duplicadas.

### 5.1 Complementos de implementação no Power BI Desktop

**Disposição visual do modelo**

| Camada | Tabelas (da esquerda para a direita) |
| :--- | :--- |
| **Topo: dimensões (lado 1)** | `dCalendario` → `dProdutos` → `dEstruturaOrganizacional` → `dCentroCusto` |
| **Base: fatos (lado N)** | `fMovimentacoes_RES82`, `fConsumoHistorico_RES75`, `fEstoque_Almoxarifado_RES34`, `fPlanejamento_RES43`, `fRequisicoes_Workflow` |

**Configurações do modelo:** relacionamentos 1:N unidirecionais (Dimensão ➔ Fato), `dCalendario` marcada como **Tabela de Data** (*Time Intelligence*) e tabela dedicada `_Medidas` ([seção 10](#-10-biblioteca-de-medidas-dax-_medidas)).

**Impacto logístico:** o gestor de almoxarifado cruza, no mesmo visual, o estoque (`fEstoque_Almoxarifado_RES34`), o consumo real (`fConsumoHistorico_RES75`) e a criticidade do item (`dProdutos[Classe_ABC]`).

---

## 🔑 6. Chaves sintéticas de ligação (`ID_*`) e rastreabilidade

Para que o Power BI detecte os relacionamentos 1:N automaticamente, o ETL cria e padroniza 5 chaves, sempre posicionadas nas primeiras colunas de cada tabela:

| Chave | Origem (Dimensão) | Fatos Conectados | Formato |
| :--- | :--- | :--- | :--- |
| `ID_Produto_Reduzido` | `dProdutos` | RES75, RES34, RES43 | String numérica 6 dígitos (`'084467'`) |
| `ID_Produto_Estruturado` | `dProdutos` | RES82 | Código hierárquico (`'01.02.003'`) |
| `ID_Centro_Custo` | `dCentroCusto` | RES75, Workflow, RES43 | Texto mascarado (`'1.10.00.0.0'`) |
| `ID_Sigla_CC` | `dEstruturaOrganizacional` | `dCentroCusto` | Sigla padronizada (`'GOM'`) |
| `ID_Data` | `dCalendario` | RES82, RES34, Workflow, RES43 | ISO `YYYY-MM-DD` |

### 6.1 Matriz completa de relacionamentos

| Dimensão | Chave | Fato/Destino | Cardinalidade | Função |
| :--- | :--- | :--- | :--- | :--- |
| `dProdutos` | `ID_Produto_Reduzido` | `fPlanejamento_RES43` | 1:N | Filtrar planejamento por produto/curva ABC |
| `dProdutos` | `ID_Produto_Reduzido` | `fEstoque_Almoxarifado_RES34` | 1:N | Filtrar saldos, valores e almoxarifados |
| `dProdutos` | `ID_Produto_Reduzido` | `fConsumoHistorico_RES75` | 1:N | Histórico de consumo por produto |
| `dProdutos` | `ID_Produto_Estruturado` | `fMovimentacoes_RES82` | 1:N | Rastrear entradas, saídas e transferências |
| `dEstruturaOrganizacional` | `ID_Sigla_CC` | `dCentroCusto` | 1:N | Agrupar centros de custo por hierarquia |
| `dCentroCusto` | `ID_Centro_Custo` | `fConsumoHistorico_RES75` | 1:N | Consumo realizado vs. planejado por unidade |
| `dCentroCusto` | `ID_Centro_Custo` | `fRequisicoes_Workflow` | 1:N | SLA e volume de requisições por unidade |
| `dCalendario` | `ID_Data` | Todos os Fatos | 1:N | Filtrar por ano, mês ou período |

### 6.2 Dicionário de colunas ID: por que foi necessária uma engenharia de chaves

A seguir está o nível de detalhe por coluna: **21 colunas `ID_*`** distribuídas nas 9 tabelas.

| Problema no ERP | Exemplo real | Tratamento |
| :--- | :--- | :--- |
| **Nomenclatura discrepante** | O mesmo código de material se chama `Reduzido` (cadastro), `CPTM` (RES43), `Cód. Red.` (RES34) e `Código CPTM` (RES75) | Unificação em `ID_Produto_Reduzido` |
| **Zeros à esquerda perdidos** | `'084467'` lido como `84467.0`; `'000033'` lido como `33` | Texto de 6 dígitos; alfanuméricos preservados (`'E006054'`) |
| **Máscara de pontos** | `'1.10.00.0.0'` lido como número decimal pelo Power Query | Texto imutável, preservado também pelo Parquet |
| **Textos compostos e caracteres ocultos** | `\n`, `\r`; `'1.03.01.01.00013-7 - PARAFUSO...'` | `strip` e `split` isolam apenas o código |
| **Chaves sem visibilidade** | Colunas de ligação perdidas entre dezenas de campos | `reordenar_colunas_id()` as leva para as primeiras posições |

### 6.3 Matriz consolidada de rastreabilidade

**Legenda:** **PK** = chave primária (lado 1) · **FK** = chave estrangeira (lado N) · **FK Aux.** = estrangeira auxiliar, sem relacionamento ativo, mantida para análise e conferência · **Secundária / Atributo** = identificador adicional da dimensão.

| Tabela Destino | Tipo | Coluna ID Criada | Arquivo de Origem (ERP) | Coluna de Origem | Chave | Regra de Transformação |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `dCalendario` | Dimensão | `ID_Data` | Gerada dinamicamente | `pd.date_range` (2014–2030) | PK | `strftime('%Y-%m-%d')` |
| `dProdutos` | Dimensão | `ID_Produto_Reduzido` | `1. PROD__20260824.xlsx` | `Reduzido` | PK | `formatar_codigo_reduzido` (6 dígitos / `zfill`) |
| `dProdutos` | Dimensão | `ID_Produto_Estruturado` | `1. PROD__20260824.xlsx` | `Estruturado` | Secundária | `formatar_texto_limpo` |
| `dEstruturaOrganizacional` | Dimensão | `ID_Sigla_CC` | `0. Estrutura Organizacional_20260824.xlsx` | `Sigla CC` | PK | `formatar_texto_limpo` + desduplicação (159 siglas) |
| `dEstruturaOrganizacional` | Dimensão | `ID_Centro_Custo` | `0. Estrutura Organizacional_20260824.xlsx` | `Código Estruturado` | Atributo | `formatar_texto_limpo` |
| `dCentroCusto` | Dimensão | `ID_Centro_Custo` | `3. Centro de Custo_20260824.xlsx` | `Código` | PK | `formatar_texto_limpo`, preservando a máscara com pontos |
| `dCentroCusto` | Dimensão | `ID_Sigla_CC` | `3. Centro de Custo_20260824.xlsx` | `Sigla` | FK | `formatar_texto_limpo` (liga 1:N com `dEstruturaOrganizacional`) |
| `fPlanejamento_RES43` | Fato | `ID_Produto_Reduzido` | `2. RES43_*_20260824.xlsx` (3 arquivos) | `CPTM` (`skiprows=1`) | FK | `formatar_codigo_reduzido` |
| `fPlanejamento_RES43` | Fato | `ID_Produto_Estruturado` | `2. RES43_*_20260824.xlsx` (3 arquivos) | `Cód.Estr.` | FK Aux. | `formatar_texto_limpo` |
| `fPlanejamento_RES43` | Fato | `ID_Centro_Custo` | `2. RES43_*_20260824.xlsx` (3 arquivos) | `Centro de Controle` | FK Aux. | `formatar_texto_limpo` |
| `fPlanejamento_RES43` | Fato | `ID_Data` | Metadado do nome do arquivo | Data no nome (`YYYYMMDD`) | FK | `extrair_data_nome_arquivo` → `'2026-08-24'` |
| `fEstoque_Almoxarifado_RES34` | Fato | `ID_Produto_Reduzido` | `4. RES34_20260824.xlsx` | `Cód. Red.` | FK | `formatar_codigo_reduzido` |
| `fEstoque_Almoxarifado_RES34` | Fato | `ID_Produto_Estruturado` | `4. RES34_20260824.xlsx` | `Cód. Estr.` | FK Aux. | `formatar_texto_limpo` |
| `fEstoque_Almoxarifado_RES34` | Fato | `ID_Data` | Metadado do nome do arquivo | Data no nome (`YYYYMMDD`) | FK | `extrair_data_nome_arquivo` → data de corte do saldo |
| `fConsumoHistorico_RES75` | Fato | `ID_Produto_Reduzido` | `6. RES75_20260824.xlsx` | `Código CPTM` | FK | `formatar_codigo_reduzido` (antes do Unpivot) |
| `fConsumoHistorico_RES75` | Fato | `ID_Produto_Estruturado` | `6. RES75_20260824.xlsx` | `Produto Estruturado` | FK Aux. | `formatar_texto_limpo` |
| `fConsumoHistorico_RES75` | Fato | `ID_Centro_Custo` | `6. RES75_20260824.xlsx` | `Centro de Controle` | FK | `formatar_texto_limpo` (liga 1:N com `dCentroCusto`) |
| `fMovimentacoes_RES82` | Fato | `ID_Produto_Estruturado` | `7. RES82_20260825.xlsx` | `Produto` (composto) | FK | `split(' - ')[0].strip()` |
| `fMovimentacoes_RES82` | Fato | `ID_Data` | `7. RES82_20260825.xlsx` | `Emissão` | FK | `pd.to_datetime` → `dt.strftime('%Y-%m-%d')` |
| `fRequisicoes_Workflow` | Fato | `ID_Centro_Custo` | `8. Movimentações Materiais_*.xlsx` | `Centro de Controle` | FK | `split('-')[0].strip()` |
| `fRequisicoes_Workflow` | Fato | `ID_Data` | `8. Movimentações Materiais_*.xlsx` | `Data Aprovação` | FK | `pd.to_datetime` → `dt.strftime('%Y-%m-%d')` |

### 6.4 Casos especiais: do valor bruto à chave

| Caso | Valor bruto no ERP | Valor na chave | Tabela |
| :--- | :--- | :--- | :--- |
| Zeros à esquerda | `33` · `84467.0` | `000033` · `084467` | Todas com `ID_Produto_Reduzido` |
| Código alfanumérico | `E006054` | `E006054` (inalterado) | Todas com `ID_Produto_Reduzido` |
| Código estruturado concatenado | `1.03.01.01.00013-7 - PARAFUSO SEXTAVADO...` | `1.03.01.01.00013-7` | `fMovimentacoes_RES82` |
| Centro de controle concatenado | `6.06.1.1.02 - MANUTENCAO...` | `6.06.1.1.02` | `fRequisicoes_Workflow` |
| Data no nome do arquivo | `4. RES34_20260824.xlsx` | `2026-08-24` | `fEstoque_Almoxarifado_RES34`, `fPlanejamento_RES43` |
| Data em formato brasileiro | `30/09/2021` (`dayfirst=True`) | `2021-09-30` | `fMovimentacoes_RES82`, `fRequisicoes_Workflow` |
| Máscara hierárquica | `1.10.00.0.0` · `5.02.8.0` | Mantida como texto | `dCentroCusto` e fatos relacionadas |

### 6.5 Mapa de linhagem (coluna do ERP → chave → dimensão)

```mermaid
graph LR
    subgraph ERP["ERP ALVO (colunas brutas)"]
        A1["Reduzido / CPTM / Cód. Red. / Código CPTM"]
        A2["Estruturado / Cód.Estr. / Produto (composto)"]
        A3["Código / Centro de Controle"]
        A4["Sigla CC / Sigla"]
        A5["Nome do arquivo / Emissão / Data Aprovação"]
    end

    A1 --> K1["ID_Produto_Reduzido"]
    A2 --> K2["ID_Produto_Estruturado"]
    A3 --> K3["ID_Centro_Custo"]
    A4 --> K4["ID_Sigla_CC"]
    A5 --> K5["ID_Data"]

    K1 --> D1["dProdutos (PK)"]
    K2 --> D1
    K3 --> D2["dCentroCusto (PK)"]
    K4 --> D3["dEstruturaOrganizacional (PK)"]
    K5 --> D4["dCalendario (PK)"]
```

### 6.6 Auditoria de integridade: pontos de atenção

Todos os 11 relacionamentos estão ativos e foram criados automaticamente pelo Power BI. A tabela completa de match está na [seção 9.A](#a-integridade-referencial-match-entre-dimensões-e-fatos); aqui ficam apenas as relações abaixo de 100%.

| Relacionamento | Match | Observação |
| :--- | :---: | :--- |
| `dProdutos[ID_Produto_Estruturado]` → `fMovimentacoes_RES82` | 99,1% | Única relação de produto baseada no código **estruturado**, extraído da coluna composta `Produto`; as demais usam o código reduzido |
| `dCalendario[ID_Data]` → `fRequisicoes_Workflow` | 99,9% | `ID_Data` deriva de `Data Aprovação`; datas ausentes ou inválidas viram nulo (`errors='coerce'`) e não encontram par no calendário |
| Demais 9 relacionamentos | 100,0% | — |

---

## 🛠️ 7. Pipeline de ETL em Python (`etl_cptm_powerbi.py`)

O script consolida, limpa e exporta todas as tabelas com bibliotecas **Pandas**, **PyArrow** e a engine Rust **Calamine**.

### 7.1 Fluxo de execução

```mermaid
flowchart TD
    CFG["Configuração<br/>DIRETORIO_RAIZ · PASTA_BASES · PASTA_SAIDA"] --> ORQ["executar_pipeline_etl()"]
    ORQ --> D["Dimensões (em ordem)<br/>dCalendario → dProdutos → dEstruturaOrganizacional → dCentroCusto"]
    ORQ --> F["Fatos (em ordem)<br/>RES43 → RES34 → RES75 → RES82 → Workflow"]
    D --> ABC["enriquecer_dprodutos_curva_abc()<br/>dProdutos + fConsumoHistorico_RES75"]
    F --> ABC
    ABC --> REO["reordenar_colunas_id()"]
    REO --> EXP["Exportação<br/>.csv (sep ';') + .parquet"]
```

### 7.2 Requisitos e execução

| Item | Detalhe |
| :--- | :--- |
| **Bibliotecas** | `pandas`, `numpy`, `python-calamine` (engine de leitura) e `pyarrow` (gravação Parquet) |
| **Configuração** | Ajustar a constante `DIRETORIO_RAIZ` para o caminho local da pasta `CPTM/`; `PASTA_BASES`, `PASTA_DIMENSOES`, `PASTA_FATOS` e `PASTA_SAIDA` são derivadas dela |
| **Execução** | `python etl_cptm_powerbi.py` |
| **Saída** | `01_Bases_ERP/Processados_PowerBI/` (criada automaticamente se não existir) |
| **Consolidação multiarquivo** | Cada função lê **todos** os Excel da sua pasta (`.xlsx`, `.xls`, `.xlsm`), ignora temporários (`~$`) e concatena. Novas exportações do ERP colocadas na pasta são incorporadas na próxima execução |
| **Pasta vazia** | Levanta `FileNotFoundError` com o nome da pasta |
| **Falha em uma tabela** | Registra `[ERRO CRÍTICO]` e o pipeline segue com as demais; se `dProdutos` ou `fConsumoHistorico_RES75` falharem, a Curva ABC é ignorada |
| **Falha no Parquet** | Registra `[AVISO]` e o CSV da tabela ainda é salvo |
| **Colunas ausentes** | Cada `ID_*` só é criado se a coluna de origem existir no arquivo lido |

### 7.3 Funções auxiliares

| Função | Papel | Usada por |
| :--- | :--- | :--- |
| `obter_todos_arquivos_excel(pasta)` | Lista os Excel da pasta (ordenados, sem duplicatas e sem `~$`) | Todas as funções de tabela |
| `extrair_data_nome_arquivo(nome)` | Extrai `YYYYMMDD` do nome do arquivo e devolve `YYYY-MM-DD` | RES43, RES34 |
| `formatar_codigo_reduzido(val)` | Padroniza o código reduzido em 6 dígitos | `dProdutos`, RES43, RES34, RES75 |
| `formatar_texto_limpo(val)` | Sanitiza códigos estruturados, siglas e centros de custo | Dimensões, RES43, RES34, RES75 |
| `formatar_coluna_linha(val)` | Normaliza a coluna `LINHA` | `dEstruturaOrganizacional` |
| `reordenar_colunas_id(df)` | Move as colunas `ID_*` para o início | Exportação de todas as tabelas |

```python
def formatar_codigo_reduzido(val) -> str:
    if pd.isna(val) or str(val).strip() == "" or str(val).lower() == "nan":
        return ""
    s = str(val).strip()
    if s.endswith(".0"):          # '84467.0' -> '84467'
        s = s[:-2]
    if s.isdigit():
        return s.zfill(6)         # '33' -> '000033'
    return s                      # alfanumérico, ex.: 'E006054'


def formatar_texto_limpo(val) -> str:
    if pd.isna(val) or val is None or str(val).lower() == "nan":
        return ""
    # \r removido, \n vira espaço, strip nas extremidades; os pontos são preservados
    return str(val).replace("\r", "").replace("\n", " ").strip()


def extrair_data_nome_arquivo(nome_arquivo: str) -> str:
    match = re.search(r'(\d{4})(\d{2})(\d{2})', nome_arquivo)
    if match:
        ano, mes, dia = match.groups()
        return f"{ano}-{mes}-{dia}"
    return None
```

> 🔎 `formatar_coluna_linha()` trata um caso específico da coluna `LINHA`: valores que contêm `2013` são gravados como `11 / 12 / 13`, e as barras são padronizadas com espaços (`'11 / 12 / 13'`).

### 7.4 Leitura acelerada com a engine Rust `calamine`

Os relatórios do ERP ALVO chegam apenas em Excel (`.xlsx`/`.xls`/`.xlsm`). A engine padrão do Pandas (`openpyxl`) é lenta em arquivos grandes; a engine `calamine` (escrita em Rust) leu o pipeline completo (9 tabelas) em **~18,5 segundos**, contra **~4min45s** do `openpyxl`, um ganho de **~15x**:

```python
def processar_dimensao_produtos() -> pd.DataFrame:
    """Lê os arquivos Excel da dProdutos com a engine Rust 'calamine'."""
    df = pd.read_excel(
        caminho_arquivo,
        engine='calamine',  # Engine Rust de alta performance
        dtype=str            # Preserva zeros à esquerda e formato de código
    )
    df.columns = [str(col).strip() for col in df.columns]
    return df
```

| Base | Tamanho | `openpyxl` | `calamine` | Ganho |
| :--- | :--- | :--- | :--- | :--- |
| `dProdutos` (56.830 lin x 138 col) | ~18 MB | 44,5 s | 2,9 s | ~15,3x |
| `fConsumoHistorico_RES75` | ~24 MB | 68,2 s | 5,1 s | ~13,4x |
| `fMovimentacoes_RES82` | ~30 MB | 52,0 s | 4,2 s | ~12,4x |
| `fRequisicoes_Workflow` | ~26 MB | 41,8 s | 3,4 s | ~12,3x |
| **Total (9 tabelas)** | — | **~4min45s** | **~18,5s** | **~15,4x** |

**O raciocínio por trás da escolha:**

| Engine | Natureza | Limitação no contexto da CPTM |
| :--- | :--- | :--- |
| `openpyxl` (padrão `.xlsx`) | Python puro: descompacta o ZIP e faz o *parsing* de cada tag XML em memória | Degrada em planilhas largas e longas, como `dProdutos` (56.830 linhas × 138 colunas), e eleva o risco de estouro de memória |
| `xlrd` (padrão `.xls`) | Leitor de binários legados | Descontinuado para formatos modernos e lento |
| **`calamine`** (via `python-calamine`) | Escrito em **Rust**, exposto como engine nativa do `pd.read_excel()` | — |

**Por que o Rust é mais rápido:**

- **Código de máquina nativo:** sem máquina virtual nem camada de interpretação.
- **Memória sem *garbage collector*:** o modelo de posse (*ownership*) aloca e libera memória sem pausar a execução.
- **Leitura direta de fluxos binários:** converte o conteúdo do Excel em estruturas de dados sem criar objetos Python intermediários.

**Benefício para a gestão:** os painéis podem ser atualizados em segundos sempre que novas planilhas saírem do ERP ALVO, o pipeline escala com o histórico sem exigir hardware maior e os tipos permanecem íntegros (`dtype=str`).

### 7.5 Limpeza e padronização de chaves

- Remoção de quebras de linha (`\n`, `\r`), tabulações e espaços duplos.
- Preservação estrita de zeros à esquerda em códigos de produto (`'000033'`, `'084467'`) e alfanuméricos (`'E006054'`).
- Resolução da máscara de texto com pontos do `dCentroCusto` (`'1.10.00.0.0'`), evitando conversão indevida para número no Power Query.
- Criação e reordenação automática das colunas `ID_*` para as primeiras posições de cada tabela:

```python
def reordenar_colunas_id(df: pd.DataFrame) -> pd.DataFrame:
    """Coloca todas as colunas 'ID_*' nas primeiras posições da tabela."""
    colunas_id = [col for col in df.columns if col.startswith("ID_")]
    outras_colunas = [col for col in df.columns if not col.startswith("ID_")]
    return df[colunas_id + outras_colunas]
```

### 7.6 Linhagem por tabela

Ordem de execução do orquestrador, pasta de origem (dentro de `01_Bases_ERP/`) e tratamentos específicos de cada função.

| # | Função → Tabela | Origem | Tratamentos específicos |
| :-: | :--- | :--- | :--- |
| 1 | `processar_dimensao_calendario` → `dCalendario` | Gerada por código | `pd.date_range` diário de 2014-01-01 a 2030-12-31 (6.209 dias). Deriva `Data`, `Ano`, `Mes_Num`, `Nome_Mes`, `Nome_Mes_Abrev`, `Ano_Mes`, `Ano_Mes_Num`, `Dia`, `Dia_Semana_Num`, `Nome_Dia_Semana`, `Trimestre`, `Trimestre_Nome`, `Semestre`, `Semana_Ano`, `Eh_Fim_De_Semana` e `Eh_Dia_Util` |
| 2 | `processar_dimensao_produtos` → `dProdutos` | `Dimensoes/01_Produtos` | Leitura `calamine` com `dtype=str`; `strip` em todas as células; cria `ID_Produto_Reduzido` e `ID_Produto_Estruturado`; descarta linhas sem código reduzido; `drop_duplicates` por `ID_Produto_Reduzido` mantendo a **última** ocorrência |
| 3 | `processar_dimensao_estrutura` → `dEstruturaOrganizacional` | `Dimensoes/02_Estrutura_Organizacional` | `dtype=str`; cria `ID_Centro_Custo` (de `Código Estruturado`) e `ID_Sigla_CC` (de `Sigla CC`); normaliza `LINHA`; descarta siglas vazias; `drop_duplicates` por `ID_Sigla_CC` mantendo a **primeira** |
| 4 | `processar_dimensao_centros_custo` → `dCentroCusto` | `Dimensoes/03_Centros_de_Custo` | Cria `ID_Centro_Custo` (de `Código`) e `ID_Sigla_CC` (de `Sigla`); converte `Inicial` e `Final` para data (`dayfirst=True`); `Ativo = True` quando `Final` está vazio; ordena com ativos primeiro e `drop_duplicates` por `ID_Centro_Custo` mantendo a **primeira** |
| 5 | `processar_fato_planejamento_res43` → `fPlanejamento_RES43` | `Fatos/RES43_Planejamento_Reposicao` | `skiprows=1` (cabeçalho do relatório na linha 1); quebras de linha nos nomes de coluna viram espaço; `Categoria_Consumo` definida pelo nome do arquivo (`Essencial`, `Estratégico` ou `Normal`, padrão); `ID_Data` vem do nome do arquivo |
| 6 | `processar_fato_estoque_res34` → `fEstoque_Almoxarifado_RES34` | `Fatos/RES34_Estoque_Almoxarifado` | `dtype=str`; `ID_Data` vem do nome do arquivo (data de corte do saldo) |
| 7 | `processar_fato_consumo_res75` → `fConsumoHistorico_RES75` | `Fatos/RES75_Consumo_PCA_Historico` | Cria os `ID_*` **antes** do Unpivot; detecta as colunas de ano por regex `\d{4}\s+(MOV\|PCA)`; mantém só as colunas essenciais; aplica `pd.melt` ([seção 7.7](#77-unpivot-pdmelt-da-tabela-de-consumo-fconsumohistorico_res75)); converte `Quantidade` para número (erros viram 0) e filtra `ID_Produto_Reduzido` vazio e `Quantidade > 0` |
| 8 | `processar_fato_movimentacoes_res82` → `fMovimentacoes_RES82` | `Fatos/RES82_Movimentacoes_Estoque` | `dtype=str`; `ID_Produto_Estruturado` por `split(' - ')`; `ID_Data` de `Emissão` (`errors='coerce'`, `dayfirst=True`); `drop_duplicates` pela coluna `Chave` mantendo a **última** |
| 9 | `processar_fato_requisicoes_workflow` → `fRequisicoes_Workflow` | `Fatos/Requisicoes_Workflow` | `dtype=str`; `ID_Centro_Custo` por `split('-')[0]`; `ID_Data` de `Data Aprovação` (`errors='coerce'`, `dayfirst=True`); `drop_duplicates` pela coluna `Número` mantendo a **última** |

### 7.7 Unpivot (`pd.melt`) da tabela de consumo `fConsumoHistorico_RES75`

O RES75 chega em formato matricial (uma coluna por ano/indicador: `2014 MOV`, `2014 PCA`, ..., `2026 PCA`), incompatível com o Star Schema e com medidas DAX dinâmicas.

**Estrutura bruta do RES75 (formato matricial, valores ilustrativos):**

| Código CPTM | Descrição | Centro de Controle | 2014 MOV | 2014 PCA | 2015 MOV | 2015 PCA | ... | 2026 PCA |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: | ---: |
| `084467` | SAPATO DE FREIO | `1.10.00.0.0` | 150 | 180 | 200 | 200 | ... | 250 |
| `000033` | ROLAMENTO | `1.10.00.0.0` | 0 | 0 | 12 | 15 | ... | 20 |

**Por que esse formato não serve ao modelo:**

1. **Incompatível com o Star Schema:** o ano está embutido no nome de 26 colunas diferentes, e não em um valor filtrável.
2. **Medidas DAX frágeis:** somar o consumo exigiria encadear coluna por coluna (`'2014 MOV' + '2015 MOV' + ...`), impedindo filtros temporais dinâmicos.
3. **Desperdício de espaço:** a matriz carrega muitas células com `0` ou nulas, que ocupam disco e memória sem informação.

O `pd.melt()` transforma essas colunas em linhas:

```python
df_unpivoted = pd.melt(
    df_reduzido,
    id_vars=colunas_id,
    value_vars=colunas_anos,
    var_name="Ano_Tipo",
    value_name="Quantidade"
)

# Separa Ano e Tipo de Indicador (MOV = realizado, PCA = planejado)
df_unpivoted['Ano'] = df_unpivoted['Ano_Tipo'].apply(lambda x: x.split()[0])
df_unpivoted['Tipo_Indicador'] = df_unpivoted['Ano_Tipo'].apply(lambda x: x.split()[1])
df_unpivoted.drop(columns=['Ano_Tipo'], inplace=True)

# Remove linhas sem consumo real, reduzindo o volume em mais de 70%
df_unpivoted = df_unpivoted[
    (df_unpivoted["ID_Produto_Reduzido"] != "") & (df_unpivoted["Quantidade"] > 0)
]
```

**Como o pipeline parametriza o `pd.melt`:**

| Parâmetro | Valor no pipeline |
| :--- | :--- |
| `id_vars` | `colunas_id`: os 3 `ID_*`, `Código CPTM`, `Produto Estruturado`, `Centro de Controle`, `Classe`, `Grupo`, `Subgrupo` e `Unidade de Medida` |
| `value_vars` | `colunas_anos`: as colunas que casam com o regex `\d{4}\s+(MOV\|PCA)` (26 colunas) |
| `var_name` | `"Ano_Tipo"` (ex.: `'2014 MOV'`), depois dividida em `Ano` (`'2014'`) e `Tipo_Indicador` (`'MOV'` ou `'PCA'`) |
| `value_name` | `"Quantidade"` |

Resultado (formato longo, pronto para o Power BI):

| ID_Produto_Reduzido | ID_Centro_Custo | Ano | Tipo_Indicador | Quantidade |
| :--- | :--- | :--- | :--- | :--- |
| `084467` | `1.10.00.0.0` | `2014` | `MOV` | 150.0 |
| `084467` | `1.10.00.0.0` | `2014` | `PCA` | 180.0 |

Esse formato viabiliza medidas DAX diretas, como (versão resumida; a nomenclatura final está na [seção 10](#-10-biblioteca-de-medidas-dax-_medidas), medidas 12 e 15):

```dax
Consumo_Realizado_Qtd = 
CALCULATE(
    SUM(fConsumoHistorico_RES75[Quantidade]),
    fConsumoHistorico_RES75[Tipo_Indicador] = "MOV"
)

Pct_Aderencia_PCA = DIVIDE([Consumo_Realizado_Qtd], [Consumo_Planejado_PCA], 0)
```

Duas consequências práticas:

- **Corte temporal pela coluna `Ano`:** `fConsumoHistorico_RES75` não possui `ID_Data`, então o filtro por período do consumo usa o campo `Ano` da própria tabela.
- **Base da Curva ABC:** o formato longo permite o `groupby("ID_Produto_Reduzido")["Quantidade"].sum()` usado no cálculo de Pareto.

### 7.8 Classificação de Pareto (Curva ABC) injetada no ETL

O cálculo da Curva ABC é feito em Python (e não em DAX), a partir do consumo total agrupado por produto em `fConsumoHistorico_RES75`, e injetado como novos atributos em `dProdutos`:

```python
def enriquecer_dprodutos_curva_abc(df_produtos, df_consumo) -> pd.DataFrame:
    """Calcula a Curva ABC (Classe A/B/C ou Sem Consumo) e enriquece dProdutos."""
    abc = df_consumo.groupby("ID_Produto_Reduzido")["Quantidade"].sum().reset_index()
    abc = abc[abc["Quantidade"] > 0].sort_values(by="Quantidade", ascending=False)

    total_consumo = abc["Quantidade"].sum()
    abc["Pct_Consumo_Acumulado"] = (abc["Quantidade"] / total_consumo).cumsum()
    abc["Rank_Consumo"] = range(1, len(abc) + 1)

    def classificar_abc(pct):
        if pct <= 0.80:
            return "Classe A"
        elif pct <= 0.95:
            return "Classe B"
        else:
            return "Classe C"

    abc["Classe_ABC"] = abc["Pct_Consumo_Acumulado"].apply(classificar_abc)
    return df_produtos.merge(abc, on="ID_Produto_Reduzido", how="left")
```

Novos atributos gerados em `dProdutos`: `Classe_ABC`, `Rank_Consumo`, `Quantidade_Consumida_Total`, `Pct_Consumo_Acumulado`.

**O que a função completa acrescenta à lógica central acima (robustez):**

- Trabalha sobre uma **cópia** do consumo e força `Quantidade` para numérico.
- Se o consumo total for zero, classifica tudo como `Sem Consumo`.
- Faz o `merge` à esquerda apenas com as colunas necessárias e preenche: `Classe_ABC = "Sem Consumo"`, `Pct_Consumo_Acumulado = 0.0` e `Quantidade_Consumida_Total = 0.0`. O `Rank_Consumo` permanece vazio para produtos sem consumo.
- Imprime no log a contagem por classe (`value_counts`).

> 🔎 **Nota de rastreabilidade:** a agregação soma `Quantidade` por `ID_Produto_Reduzido` sobre **todas** as linhas de `fConsumoHistorico_RES75`, ou seja, os indicadores `MOV` e `PCA`, sem filtro por `Tipo_Indicador`.

### 7.9 Exportação dual (CSV + Parquet)

Cada tabela tratada é exportada em dois formatos:

```python
df_resultado.to_csv(caminho_csv, index=False, sep=";", encoding="utf-8-sig")
df_resultado.to_parquet(caminho_parquet, index=False)
```

**Por que Apache Parquet:**
- Preserva rigorosamente tipos e máscaras de texto (evita o Power Query "corrigir" `1.10.00.0.0` para número).
- Carrega esquema binário direto na memória — sem parser de texto como o CSV.
- Até **10x mais rápido** para carregar no Power BI Desktop e até **85% menor** em disco (ex.: `dProdutos` cai de 42,6 MB em CSV para 7,4 MB em Parquet).

**Como consumir no Power BI:**

1. No Power BI Desktop, use **Obter dados → Parquet** (ou o conector de **Pasta**) apontando para `01_Bases_ERP/Processados_PowerBI/`.
2. Selecione **prioritariamente os arquivos `.parquet`**, para ter o desempenho máximo e a integridade dos tipos.
3. Revise os tipos das colunas numéricas e de data conforme a [seção 10.2](#102-pré-requisito-tipos-de-dados-no-power-query). As fatos RES43, RES34, RES82 e Workflow são lidas com `dtype=str` no ETL, então valores numéricos e datas precisam ser tipados no Power Query.

---

## 🧾 8. O relatório RES47 e por que ele não virou tabela

`5. RES47_20260824.xlsx` (`Fatos/RES47_Estoque_Consumo`) foi usado **exclusivamente como diagnóstico e validação cruzada contábil**. Ele foi deliberadamente excluído do pipeline final e não gerou arquivo em `Processados_PowerBI`.

**Conteúdo do arquivo (posição em 24/08/2026, nível empresa):**

| Nº | Coluna | Significado operacional |
| :-: | :--- | :--- |
| 1 | `Código Reduzido` | Identificador sequencial numérico do material |
| 2 | `Código Estruturado` | Classificação categórica do produto |
| 3 | `Descrição` | Descrição textual resumida do material |
| 4 | `Tipo Consumo` | Classificação de demanda (Normal, Essencial etc.) |
| 5 | `Utilização` | Finalidade de aplicação operacional / manutenção |
| 6 | `Unid. Medida` | Unidade física de controle (UN, PC, KG, M etc.) |
| 7 | `Quantidade` | Saldo físico total consolidado da companhia |
| 8 | `Custo Médio` | Custo médio ponderado unitário |
| 9 | `Valor Total` | Valor imobilizado (Quantidade × Custo Médio) |
| 10 | `Última Movimentação` | Data da transação mais recente do item |
| 11 | `Último Consumo` | Data da última saída para aplicação |

**Os 4 pilares da exclusão** (critérios de modelagem multidimensional, Ralph Kimball):

1. **Redundância de grão com o RES34:** o RES47 traz saldos consolidados da empresa, sem informar onde o item está. O `fEstoque_Almoxarifado_RES34` detalha por almoxarifado; manter os dois duplicaria a métrica de saldo.
2. **Série temporal vs. data estática:** o RES47 resume o histórico de saídas a uma única data (`Último Consumo`). O `fConsumoHistorico_RES75` cobre 2014–2026 por centro de controle e indicador, e o `fMovimentacoes_RES82` registra cada transação, o que permite sazonalidade, médias móveis e Curva ABC reais.
3. **Viés de amostra:** conforme o manual oficial da CPTM (`Descrição dos Arquivos Disponibilizados para o Projeto.pdf`), o RES47 só lista itens com saldo físico positivo. Itens zerados ou em ruptura, justamente os mais críticos para reposição, ficam ocultos.
4. **Governança em DAX:** grãos conflitantes (empresa vs. almoxarifado) sobre o mesmo domínio geram risco de contagem dupla em agregações como `SUM(Valor_Total)`, além de consumir memória no VertiPaq.

**Comparativo com as tabelas adotadas:**

| Dimensão de análise | RES47 | Tabela adotada | Benefício no Power BI |
| :--- | :--- | :--- | :--- |
| Saldo e valor em estoque | Sintético (empresa inteira) | `fEstoque_Almoxarifado_RES34` | Filtrar saldos por unidade física |
| Histórico de consumo | Apenas data da última saída | `fConsumoHistorico_RES75` | Curva ABC, tendências e médias móveis |
| Movimentação física | Apenas data da última transação | `fMovimentacoes_RES82` | Rastreio completo de entradas, saídas e devoluções |
| Planejamento / reposição | Ausente | `fPlanejamento_RES43` | Cobertura de estoque e risco de ruptura |
| Gestão de requisições | Ausente | `fRequisicoes_Workflow` | SLA e lead time por centro de custo |

**Contribuição efetiva do RES47 ao projeto:**

- **Auditoria de totais:** serviu de gabarito para conferir se a soma dos saldos de todos os almoxarifados do RES34 coincide com o saldo geral reportado.
- **Validação da classificação de consumo:** permitiu conferir o enquadramento Normal vs. Essencial frente aos parâmetros do RES43.
- **Rigor metodológico:** em BI corporativo, saber escolher as fontes de maior granularidade e descartar bases intermediárias redundantes é tão importante quanto integrá-las.

---

## ✅ 9. Conclusões dos tratamentos

### A. Integridade referencial (match entre dimensões e fatos)

| Dimensão → Fato | % de Match |
| :--- | :--- |
| `dProdutos` → `fPlanejamento_RES43` | 100,0% |
| `dProdutos` → `fEstoque_Almoxarifado_RES34` | 100,0% |
| `dProdutos` → `fConsumoHistorico_RES75` | 100,0% |
| `dProdutos` → `fMovimentacoes_RES82` | 99,1% |
| `dCentroCusto` → `fConsumoHistorico_RES75` / `fRequisicoes_Workflow` | 100,0% |
| `dEstruturaOrganizacional` → `dCentroCusto` | 100,0% |
| `dCalendario` → todos os Fatos | 99,9% a 100,0% |

### B. Resultado da classificação de Pareto (Curva ABC)

| Classe | Produtos | % do Consumo Acumulado |
| :--- | :--- | :--- |
| 🟢 Classe A | 28 produtos | 80% |
| 🟡 Classe B | 452 produtos | 15% seguintes |
| 🔴 Classe C | 14.146 produtos | 5% finais |
| ⚪ Sem Consumo | 42.204 produtos (74,3% do catálogo) | Sem giro recente |

> **Conclusão prática:** a CPTM possui um volume expressivo de itens cadastrados sem giro recente, o que evidencia oportunidade imediata de racionalização de estoque e identificação de obsolescência.

---

## 📐 10. Biblioteca de medidas DAX (`_Medidas`)

Arquivo: `03_Modelos_PBIX/CPTM.pbix` · Origem: tabelas de `01_Bases_ERP/Processados_PowerBI`.

### 10.1 Por que uma tabela dedicada de medidas

Todas as regras de negócio e KPIs ficam em uma tabela desvinculada de dados (`_Medidas`), o que garante:

1. **Governança:** cálculos centralizados, sem dispersão entre fatos e dimensões.
2. **Performance:** medidas calculadas sob demanda pelo VertiPaq, conforme o contexto de filtro.
3. **Reutilização:** medidas básicas alimentam as complexas (giro, cobertura, aderência).

### 10.2 Pré-requisito: tipos de dados no Power Query

Antes de inserir as fórmulas, confirme em **Transformar Dados** que as colunas abaixo estão tipadas.

| Tabela fato | Coluna | Tipo correto |
| :--- | :--- | :--- |
| `fEstoque_Almoxarifado_RES34` | `Saldo Atual` | Número Inteiro ou Decimal |
| `fEstoque_Almoxarifado_RES34` | `Saldo Total` | Número Inteiro ou Decimal |
| `fEstoque_Almoxarifado_RES34` | `Valor Unit` | Número Decimal Fixo |
| `fEstoque_Almoxarifado_RES34` | `Valor Total` | Número Decimal Fixo (Moeda) |
| `fConsumoHistorico_RES75` | `Quantidade` | Número Decimal |
| `fConsumoHistorico_RES75` | `Ano` | Texto ou Número Inteiro |
| `fPlanejamento_RES43` | `Saldo` | Número Decimal |
| `fPlanejamento_RES43` | `Consumo Médio Mensal` | Número Decimal |
| `fPlanejamento_RES43` | `Quantidade Necessária p/ Compra` | Número Decimal |
| `fPlanejamento_RES43` | `Previsão $` | Número Decimal Fixo (Moeda) |
| `fMovimentacoes_RES82` | `Qtde.` | Número Decimal |
| `fMovimentacoes_RES82` | `Valor Unit.` | Número Decimal Fixo |
| `fMovimentacoes_RES82` | `Valor Total` | Número Decimal Fixo (Moeda) |
| `fRequisicoes_Workflow` | `Data`, `Data Aprovação`, `Data Início Separação`, `Data Fim Separação`, `Data Entrega` | Data/Hora |

> 💡 Se uma coluna com decimais brasileiros (vírgula decimal, ponto de milhar) falhar na conversão, use **Alterar Tipo → Usando Localidade...**, com tipo `Número Decimal` e localidade `Português (Brasil)`.

### 10.3 Criação da tabela `_Medidas`

1. **Página Inicial → Inserir Dados**, nomeie a tabela como `_Medidas` e clique em **Carregar**.
2. Crie a primeira medida nessa tabela.
3. Oculte ou exclua a coluna vazia `Coluna1`. O ícone da tabela muda para uma **calculadora**, indicando que ela virou a tabela oficial de medidas.
4. Em **Modo de Exibição de Modelo → Propriedades**, preencha a **Pasta de exibição** de cada medida:

```text
_Medidas/
├── 01 - Cadastros & Base
├── 02 - Estoque & Almoxarifado
├── 03 - Consumo Histórico & Curva ABC
├── 04 - Indicadores Chave (Giro & Cobertura)
├── 05 - Planejamento & Reposição (RES43)
├── 06 - Workflow & SLA de Requisições
└── 07 - Movimentações de Estoque (RES82)
```

### 10.4 Catálogo das 32 medidas

> Os exemplos da [seção 7.7](#77-unpivot-pdmelt-da-tabela-de-consumo-fconsumohistorico_res75) (`Consumo_Realizado_Qtd`, `Pct_Aderencia_PCA`) correspondem às medidas **12** e **15** abaixo, já com a nomenclatura final da biblioteca.

<details>
<summary><b>📁 Pasta 01 — Cadastros & Base (medidas 1 a 5)</b></summary>

```dax
// 1. Total Itens Cadastrados | Formato: #,##0
// Materiais cadastrados no ERP ALVO (56.830)
Total Itens Cadastrados =
COUNTROWS(dProdutos)

// 2. Itens com Consumo Histórico | Formato: #,##0
// Produtos com ao menos uma saída no histórico (14.626)
Itens com Consumo Histórico =
CALCULATE(
    COUNTROWS(dProdutos),
    dProdutos[Classe_ABC] IN {"Classe A", "Classe B", "Classe C"}
)

// 3. Itens Sem Giro | Formato: #,##0
// Itens sem nenhuma saída: potencial de descarte, alienação ou desativação cadastral (42.204)
Itens Sem Giro =
CALCULATE(
    COUNTROWS(dProdutos),
    dProdutos[Classe_ABC] = "Sem Consumo"
)

// 4. % Itens Sem Giro | Formato: 0.0%
// Proporção do catálogo sem giro recente (74,3%)
% Itens Sem Giro =
DIVIDE([Itens Sem Giro], [Total Itens Cadastrados], 0)

// 5. Total Centros de Custo Ativos | Formato: #,##0
// Unidades organizacionais consumidoras e ativas
Total Centros de Custo Ativos =
CALCULATE(
    COUNTROWS(dCentroCusto),
    dCentroCusto[Ativo] = TRUE()
)
```

</details>

<details>
<summary><b>📁 Pasta 02 — Estoque & Almoxarifado / RES34 (medidas 6 a 11)</b></summary>

```dax
// 6. Estoque Físico Atual (Qtd) | Formato: #,##0
// Saldo físico nos almoxarifados na fotografia da base
Estoque Físico Atual (Qtd) =
SUM(fEstoque_Almoxarifado_RES34[Saldo Atual])

// 7. Estoque Valorizado Total (R$) | Formato: R$ #,##0.00
// Capital financeiro imobilizado em peças e materiais sobressalentes
Estoque Valorizado Total (R$) =
SUM(fEstoque_Almoxarifado_RES34[Valor Total])

// 8. Custo Médio Unitário em Estoque (R$) | Formato: R$ #,##0.00
// Custo ponderado por unidade armazenada
Custo Médio Unitário em Estoque (R$) =
DIVIDE([Estoque Valorizado Total (R$)], [Estoque Físico Atual (Qtd)], 0)

// 9. Estoque Valorizado - Classe A (R$) | Formato: R$ #,##0.00
// Valor em estoque alocado nos 28 produtos da Curva A
Estoque Valorizado - Classe A (R$) =
CALCULATE(
    [Estoque Valorizado Total (R$)],
    dProdutos[Classe_ABC] = "Classe A"
)

// 10. % Capital Imobilizado na Classe A | Formato: 0.0%
// Concentração do investimento nos itens estratégicos da operação
% Capital Imobilizado na Classe A =
DIVIDE([Estoque Valorizado - Classe A (R$)], [Estoque Valorizado Total (R$)], 0)

// 11. Total de Almoxarifados Ativos | Formato: #,##0
// Pontos de estocagem operacionais (ex.: Altino, Lapa)
Total de Almoxarifados Ativos =
DISTINCTCOUNT(fEstoque_Almoxarifado_RES34[Almoxarifado])
```

</details>

<details>
<summary><b>📁 Pasta 03 — Consumo Histórico & Curva ABC / RES75 (medidas 12 a 17)</b></summary>

```dax
// 12. Consumo Realizado Histórico (Qtd) | Formato: #,##0
// Saídas físicas efetivas do estoque (indicador MOV)
Consumo Realizado Histórico (Qtd) =
CALCULATE(
    SUM(fConsumoHistorico_RES75[Quantidade]),
    fConsumoHistorico_RES75[Tipo_Indicador] = "MOV"
)

// 13. Previsão PCA (Qtd) | Formato: #,##0
// Meta de consumo da Pesquisa de Consumo Anual (indicador PCA)
Previsão PCA (Qtd) =
CALCULATE(
    SUM(fConsumoHistorico_RES75[Quantidade]),
    fConsumoHistorico_RES75[Tipo_Indicador] = "PCA"
)

// 14. Desvio Consumo vs PCA (Qtd) | Formato: +#,##0;-#,##0;0
// Valores positivos indicam consumo acima da previsão
Desvio Consumo vs PCA (Qtd) =
[Consumo Realizado Histórico (Qtd)] - [Previsão PCA (Qtd)]

// 15. % Aderência ao PCA | Formato: 0.0%
// Acurácia da previsão de demanda
% Aderência ao PCA =
DIVIDE([Consumo Realizado Histórico (Qtd)], [Previsão PCA (Qtd)], 0)

// 16. Consumo Médio Mensal Histórico (Qtd) | Formato: #,##0.0
// Base para cobertura e estoque de segurança
Consumo Médio Mensal Histórico (Qtd) =
VAR MesesDistintos = DISTINCTCOUNT(dCalendario[Ano_Mes_Num])
RETURN
    DIVIDE([Consumo Realizado Histórico (Qtd)], MesesDistintos, 0)

// 17. Consumo Classe A (Qtd) | Formato: #,##0
// Volume consumido pelos itens do topo de Pareto
Consumo Classe A (Qtd) =
CALCULATE(
    [Consumo Realizado Histórico (Qtd)],
    dProdutos[Classe_ABC] = "Classe A"
)
```

</details>

<details>
<summary><b>📁 Pasta 04 — Indicadores Chave: Giro & Cobertura (medidas 18 a 20)</b></summary>

```dax
// 18. Cobertura de Estoque (Meses) | Formato: 0.0 "meses"
// Quantos meses o estoque atual atende mantendo o consumo médio histórico, sem novas compras
Cobertura de Estoque (Meses) =
VAR CMM = [Consumo Médio Mensal Histórico (Qtd)]
RETURN
    IF(
        CMM > 0,
        DIVIDE([Estoque Físico Atual (Qtd)], CMM, BLANK()),
        BLANK()
    )

// 19. Giro de Estoque | Formato: 0.00 "vezes"
// Frequência de renovação do estoque; quanto maior, menor o capital parado
Giro de Estoque =
DIVIDE(
    [Consumo Realizado Histórico (Qtd)],
    [Estoque Físico Atual (Qtd)],
    0
)

// 20. Classificação Status de Cobertura | Formato: Texto
// Segmenta itens em risco de desabastecimento ou com excesso de estoque
Classificação Status de Cobertura =
VAR Cob = [Cobertura de Estoque (Meses)]
RETURN
    SWITCH(
        TRUE(),
        ISBLANK(Cob), "Sem Giro Recente",
        Cob < 1.0, "🔴 Crítico (< 1 mês - Risco Ruptura)",
        Cob <= 3.0, "🟢 Adequado (1 a 3 meses)",
        Cob <= 6.0, "🟡 Atenção (3 a 6 meses)",
        "⚪ Sobrestoque (> 6 meses)"
    )
```

</details>

<details>
<summary><b>📁 Pasta 05 — Planejamento & Reposição / RES43 (medidas 21 a 24)</b></summary>

```dax
// 21. Necessidade Total de Compra (Qtd) | Formato: #,##0
// Demanda calculada pelo relatório de planejamento de reposição
Necessidade Total de Compra (Qtd) =
SUM(fPlanejamento_RES43[Quantidade Necessária p/ Compra])

// 22. Valor Total Previsto p/ Compra (R$) | Formato: R$ #,##0.00
// Orçamento estimado para as necessidades de reposição
Valor Total Previsto p/ Compra (R$) =
SUM(fPlanejamento_RES43[Previsão $])

// 23. Itens em Ponto de Pedido | Formato: #,##0
// Materiais distintos que atingiram o nível de reabastecimento obrigatório
Itens em Ponto de Pedido =
CALCULATE(
    DISTINCTCOUNT(fPlanejamento_RES43[ID_Produto_Reduzido]),
    fPlanejamento_RES43[Quantidade Necessária p/ Compra] > 0
)

// 24. Compra Necessária - Estratégico (R$) | Formato: R$ #,##0.00
// Orçamento para peças estratégicas (manutenção pesada e via permanente)
Compra Necessária - Estratégico (R$) =
CALCULATE(
    [Valor Total Previsto p/ Compra (R$)],
    fPlanejamento_RES43[Categoria_Consumo] = "Estratégico"
)
```

</details>

<details>
<summary><b>📁 Pasta 06 — Workflow & SLA de Requisições (medidas 25 a 29)</b></summary>

```dax
// 25. Total de Requisições (RMs) | Formato: #,##0
// Solicitações formais de materiais registradas pelas áreas usuárias
Total de Requisições (RMs) =
DISTINCTCOUNT(fRequisicoes_Workflow[Número])

// 26. RMs Atendidas e Entregues | Formato: #,##0
// Pedidos com ciclo logístico finalizado pela entrega física
RMs Atendidas e Entregues =
CALCULATE(
    [Total de Requisições (RMs)],
    NOT(ISBLANK(fRequisicoes_Workflow[Data Entrega]))
)

// 27. Lead Time Médio de Atendimento (Dias) | Formato: 0.0 "dias"
// Tempo entre a emissão da requisição e o recebimento das peças
Lead Time Médio de Atendimento (Dias) =
AVERAGEX(
    FILTER(
        fRequisicoes_Workflow,
        NOT(ISBLANK(fRequisicoes_Workflow[Data])) &&
        NOT(ISBLANK(fRequisicoes_Workflow[Data Entrega]))
    ),
    DATEDIFF(fRequisicoes_Workflow[Data], fRequisicoes_Workflow[Data Entrega], DAY)
)

// 28. Tempo Médio de Separação (Horas) | Formato: 0.0 "horas"
// Eficiência da equipe do almoxarifado no picking
Tempo Médio de Separação (Horas) =
AVERAGEX(
    FILTER(
        fRequisicoes_Workflow,
        NOT(ISBLANK(fRequisicoes_Workflow[Data Início Separação])) &&
        NOT(ISBLANK(fRequisicoes_Workflow[Data Fim Separação]))
    ),
    DATEDIFF(fRequisicoes_Workflow[Data Início Separação], fRequisicoes_Workflow[Data Fim Separação], MINUTE) / 60
)

// 29. % RMs Atendidas no Prazo (SLA <= 3 Dias) | Formato: 0.0%
// Nível de serviço logístico (OTD, On-Time Delivery)
% RMs Atendidas no Prazo (SLA <= 3 Dias) =
VAR RMsNoPrazo =
    CALCULATE(
        [Total de Requisições (RMs)],
        FILTER(
            fRequisicoes_Workflow,
            NOT(ISBLANK(fRequisicoes_Workflow[Data])) &&
            NOT(ISBLANK(fRequisicoes_Workflow[Data Entrega])) &&
            DATEDIFF(fRequisicoes_Workflow[Data], fRequisicoes_Workflow[Data Entrega], DAY) <= 3
        )
    )
RETURN
    DIVIDE(RMsNoPrazo, [RMs Atendidas e Entregues], 0)
```

</details>

<details>
<summary><b>📁 Pasta 07 — Movimentações de Estoque / RES82 (medidas 30 a 32)</b></summary>

```dax
// 30. Total de Transações Físicas | Formato: #,##0
// Registros de entrada, saída, transferência e devolução
Total de Transações Físicas =
COUNTROWS(fMovimentacoes_RES82)

// 31. Valor Total Movimentado (R$) | Formato: R$ #,##0.00
// Fluxo financeiro transacionado nos almoxarifados
Valor Total Movimentado (R$) =
SUM(fMovimentacoes_RES82[Valor Total])

// 32. Valor de Saídas para Manutenção (R$) | Formato: R$ #,##0.00
// Subtotal consumido pelas equipes de manutenção de frotas e via
Valor de Saídas para Manutenção (R$) =
CALCULATE(
    [Valor Total Movimentado (R$)],
    SEARCH("SAÍDA", fMovimentacoes_RES82[Tipo Lancto.], 1, 0) > 0 ||
    SEARCH("SAIDA", fMovimentacoes_RES82[Tipo Lancto.], 1, 0) > 0
)
```

</details>

### 10.5 Validação dos cartões principais

Após inserir as medidas, confira os valores esperados no Power BI Desktop:

| Medida | Valor esperado |
| :--- | :---: |
| `Total Itens Cadastrados` | 56.830 |
| `Itens Sem Giro` | 42.204 |
| `% Itens Sem Giro` | 74,3% |
| `Itens com Consumo Histórico` | 14.626 (28 na Classe A) |
| `Total de Almoxarifados Ativos` | 18 |
| `Total de Requisições (RMs)` | 67.331 |

---

## 📘 11. Manual operacional: como atualizar os dados

Esta seção traz o **Manual de respostas** (guia do usuário final) e o liga ao que está documentado neste projeto: a **pasta** onde cada relatório é guardado leva à tabela gerada ([seção 7.6](#76-linhagem-por-tabela)), o **nome do arquivo** define datas e categorias ([seção 6.3](#63-matriz-consolidada-de-rastreabilidade)), a **execução** segue o fluxo da [seção 7](#-7-pipeline-de-etl-em-python-etl_cptm_powerbipy) e o **resultado** alimenta o modelo e as medidas ([seções 7.9](#79-exportação-dual-csv--parquet) e [10.5](#105-validação-dos-cartões-principais)).

### 11.1 Como guardar um relatório

**Passo 1:** abra a pasta `C:\CPTM\01_Bases_ERP`.

**Passo 2:** identifique se o relatório é uma **Dimensão** ou um **Fato** (ver o [glossário](#115-glossário)). A regra prática: cadastros descritivos (produtos, estrutura organizacional, centros de custo) são Dimensões; relatórios de saldo, planejamento, consumo, movimentação e requisição são Fatos.

> ⚠️ **Informação a confirmar:** o próprio manual marca este passo como pendente de validação. Até a confirmação, use a tabela do passo 3 como referência.

**Passo 3:** salve o arquivo na subpasta correspondente (ver a árvore de pastas na [seção 3](#-3-estrutura-do-repositório)).

**O que cada pasta alimenta no modelo:**

| Tipo | Pasta de destino | Arquivo do ERP (exemplo) | Tabela gerada | Chaves `ID_*` criadas ([seção 6.3](#63-matriz-consolidada-de-rastreabilidade)) |
| :--- | :--- | :--- | :--- | :--- |
| Dimensão | `Dimensoes/01_Produtos` | `1. PROD_20260824` | `dProdutos` | `ID_Produto_Reduzido`, `ID_Produto_Estruturado` |
| Dimensão | `Dimensoes/02_Estrutura_Organizacional` | `0. Estrutura Organizacional_20260824` | `dEstruturaOrganizacional` | `ID_Sigla_CC`, `ID_Centro_Custo` |
| Dimensão | `Dimensoes/03_Centros_de_Custo` | `3. Centro de Custo_20260824` | `dCentroCusto` | `ID_Centro_Custo`, `ID_Sigla_CC` |
| Fato | `Fatos/RES43_Planejamento_Reposicao` | 3 arquivos: Essencial, Estratégico e Normal | `fPlanejamento_RES43` | `ID_Produto_Reduzido`, `ID_Produto_Estruturado`, `ID_Centro_Custo`, `ID_Data` |
| Fato | `Fatos/RES34_Estoque_Almoxarifado` | `4. RES34_20260824` | `fEstoque_Almoxarifado_RES34` | `ID_Produto_Reduzido`, `ID_Produto_Estruturado`, `ID_Data` |
| Fato | `Fatos/RES47_Estoque_Consumo` | `5. RES47_20260824` | **Nenhuma** (só diagnóstico, [seção 8](#-8-o-relatório-res47-e-por-que-ele-não-virou-tabela)) | n/a |
| Fato | `Fatos/RES75_Consumo_PCA_Historico` | `6. RES75_20260824` | `fConsumoHistorico_RES75` | `ID_Produto_Reduzido`, `ID_Produto_Estruturado`, `ID_Centro_Custo` |
| Fato | `Fatos/RES82_Movimentacoes_Estoque` | `7. RES82_20260825` | `fMovimentacoes_RES82` | `ID_Produto_Estruturado`, `ID_Data` |
| Fato | `Fatos/Requisicoes_Workflow` | `8. Movimentações Materiais_20260825` | `fRequisicoes_Workflow` | `ID_Centro_Custo`, `ID_Data` |
| Gerada por código | (sem arquivo) | n/a | `dCalendario` | `ID_Data` (2014–2030) |

**Cuidados ao salvar** (consequências do que o ETL faz, [seções 6.3](#63-matriz-consolidada-de-rastreabilidade), [7.2](#72-requisitos-e-execução) e [7.6](#76-linhagem-por-tabela)):

| Cuidado | Por quê |
| :--- | :--- |
| Mantenha a data `YYYYMMDD` no nome do arquivo | Em `fPlanejamento_RES43` e `fEstoque_Almoxarifado_RES34`, o `ID_Data` vem do nome do arquivo (data de corte do saldo). Sem a data, a fato fica sem vínculo com `dCalendario` |
| Mantenha `Essencial`, `Estratégico` ou `Normal` no nome dos arquivos do RES43 | A `Categoria_Consumo` é definida pelo nome; sem uma dessas palavras, o padrão é `Normal`. As medidas da [seção 10](#-10-biblioteca-de-medidas-dax-_medidas) (ex.: `Compra Necessária - Estratégico (R$)`) dependem dela |
| Use apenas `.xlsx`, `.xls` ou `.xlsm` | São os formatos lidos; arquivos temporários do Excel (`~$`) são ignorados |
| Cada pasta tem de conter pelo menos um arquivo | Pasta vazia gera `FileNotFoundError` com o nome da pasta |
| Cuidado com arquivos antigos na mesma pasta | O ETL lê **todos** os Excel da pasta e concatena. Dimensões e as fatos RES82 e Workflow são desduplicadas, mas RES34 e RES43 apenas ganham o `ID_Data` de cada arquivo: deixar duas datas na pasta empilha as duas fotografias |
| Guarde o RES47 se quiser, mas saiba que ele não entra no modelo | Foi excluído de propósito ([seção 8](#-8-o-relatório-res47-e-por-que-ele-não-virou-tabela)) |

### 11.2 Processamento de dados

| Item | Resposta do manual | Relação com o projeto |
| :--- | :--- | :--- |
| **Nome do arquivo do script** | `etl_cptm_powerbi` | Script descrito na [seção 7](#-7-pipeline-de-etl-em-python-etl_cptm_powerbipy) (`etl_cptm_powerbi.py`, ícone "Arquivo Fonte Python", 26 KB) |
| **Local onde o script está salvo** | `C:\CPTM` | É a raiz do projeto. A constante `DIRETORIO_RAIZ` precisa apontar para essa pasta ([seção 7.2](#72-requisitos-e-execução)) |
| **Como executar** | Dois cliques no arquivo `ATUALIZAR_DADOS_POWERBI`, salvo em `C:\CPTM` | Equivale ao comando `python etl_cptm_powerbi.py` da [seção 7.2](#72-requisitos-e-execução) |
| **Parâmetros necessários** | Não tem | Todos os caminhos (`PASTA_BASES`, `PASTA_DIMENSOES`, `PASTA_FATOS`, `PASTA_SAIDA`) são derivados de `DIRETORIO_RAIZ`; só é preciso editar se a pasta `CPTM` mudar de lugar |
| **Como saber que terminou com sucesso** | O script mostra mensagem na tela | Ver a leitura da tela na [seção 11.3](#113-como-ler-a-tela-de-execução) |

> O passo a passo da execução já está resumido na tabela acima, por isso não é repetido em uma subseção própria.

### 11.3 Como ler a tela de execução

A janela **"CPTM - Atualização de Dados para Power BI"** mostra o log do ETL na ordem do fluxo da [seção 7.1](#71-fluxo-de-execução). Cada trecho tem uma correspondência com o que está documentado:

| O que aparece na tela | O que significa | Confira com |
| :--- | :--- | :--- |
| `[ETL] Processando Fato: ...` e `Lendo: <arquivo>.xlsx` | O pipeline está lendo o Excel da pasta da tabela | Ordem das tabelas na [seção 7.6](#76-linhagem-por-tabela) |
| `fMovimentacoes_RES82 concluído: 99118 linhas consolidadas de 1 arquivo(s)` | Linhas após a desduplicação pela coluna `Chave` | [Seção 7.6](#76-linhagem-por-tabela), linha 8 |
| `fRequisicoes_Workflow concluído: 67331 linhas consolidadas de 1 arquivo(s)` | Linhas após a desduplicação pela coluna `Número` | `Total de Requisições (RMs)` = **67.331** ([seção 10.5](#105-validação-dos-cartões-principais)) |
| `Curva ABC concluída! Resumo: {'Sem Consumo': 42204, 'Classe C': 14146, 'Classe B': 452, 'Classe A': 28}` | Contagem de produtos por classe, impressa por `enriquecer_dprodutos_curva_abc()` | `Itens Sem Giro` = **42.204**; `Itens com Consumo Histórico` = 14.146 + 452 + 28 = **14.626**; soma = **56.830** = `Total Itens Cadastrados` ([seções 7.8](#78-classificação-de-pareto-curva-abc-injetada-no-etl) e [10.5](#105-validação-dos-cartões-principais)) |
| `[SUCESSO] Tabela '...' salva em CSV` e `salva em Parquet` | Cada uma das 9 tabelas foi gravada nos dois formatos (18 arquivos) | [Seção 11.4](#114-onde-ficam-os-resultados) |
| `PIPELINE DE ETL CONCLUÍDO COM SUCESSO!` e `ATUALIZACAO CONCLUIDA COM SUCESSO!` | Fim normal da execução | n/a |
| `[ERRO CRÍTICO]` | Uma tabela falhou, as demais seguem. Se for `dProdutos` ou `fConsumoHistorico_RES75`, a Curva ABC é ignorada | [Seção 7.2](#72-requisitos-e-execução) |
| `[AVISO]` | Falha só na gravação do Parquet; o CSV daquela tabela foi salvo | [Seção 7.2](#72-requisitos-e-execução) |

A tela termina com o **próximo passo**: abrir o arquivo `.pbix` (`03_Modelos_PBIX/CPTM.pbix`) no Power BI Desktop e clicar em **Atualizar**. Se os cartões da [seção 10.5](#105-validação-dos-cartões-principais) baterem com o log, a atualização foi consistente.

### 11.4 Onde ficam os resultados

Todos os arquivos são gravados em `C:\CPTM\01_Bases_ERP\Processados_PowerBI`, em dois formatos por tabela:

| Tabela | Tamanho do `.csv` | Tamanho do `.parquet` |
| :--- | ---: | ---: |
| `dCalendario` | 636 KB | 101 KB |
| `dProdutos` | 41.691 KB | 7.241 KB |
| `dEstruturaOrganizacional` | 14 KB | 14 KB |
| `dCentroCusto` | 734 KB | 143 KB |
| `fConsumoHistorico_RES75` | 23.210 KB | 2.561 KB |
| `fEstoque_Almoxarifado_RES34` | 1.997 KB | 783 KB |
| `fMovimentacoes_RES82` | 29.069 KB | 3.897 KB |
| `fPlanejamento_RES43` | 314 KB | 127 KB |
| `fRequisicoes_Workflow` | 25.851 KB | 4.703 KB |

Nas tabelas grandes o Parquet ocupa uma fração do CSV, o que sustenta a recomendação da [seção 7.9](#79-exportação-dual-csv--parquet) de importar **prioritariamente os arquivos `.parquet`**. Lembre que as fatos RES43, RES34, RES82 e Workflow ainda exigem a tipagem do Power Query descrita na [seção 10.2](#102-pré-requisito-tipos-de-dados-no-power-query).

### 11.5 Glossário

| Termo | Definição (manual) | Como aparece neste projeto |
| :--- | :--- | :--- |
| **Dimensão** | Tabela que armazena os **atributos descritivos** que dão contexto às métricas da tabela Fato. Responde às perguntas do negócio: *quem, o quê, onde, quando, por que* e *como* | Prefixo `d`: `dCalendario` (quando), `dProdutos` (o quê), `dEstruturaOrganizacional` e `dCentroCusto` (onde e quem). Lado **1** dos relacionamentos |
| **Fato** | Tabela que armazena as **métricas quantitativas** ou **medidas** de um processo de negócio | Prefixo `f`: estoque, planejamento, consumo, movimentações e requisições. Lado **N** dos relacionamentos, base das 32 medidas da `_Medidas` ([seção 10](#-10-biblioteca-de-medidas-dax-_medidas)) |

### 11.6 Pendências do manual

- **Passo 2 da seção 11.1:** a regra de identificação entre Dimensão e Fato está marcada como "informação a confirmar".
- **Imagens:** o manual orienta não inserir uma figura por pasta (seriam muitas) e não repetir a figura da tabela de execução. Por isso esta seção usa a árvore de pastas em texto e o log em tabela. As telas originais (estrutura de pastas, execução do ETL e pasta `Processados_PowerBI`) continuam no manual.

---

## 📈 12. Resultados esperados (Dashboard Power BI)

1. **Modelo Star Schema** puro, com relacionamentos 1:N ativados automaticamente via chaves `ID_*` (`03_Modelos_PBIX/CPTM.pbix`).
2. **Biblioteca de medidas DAX**: Giro de Estoque, Cobertura em Meses, Estoque Valorizado, Consumo Médio Mensal, Aderência PCA, Tempo Médio de Aprovação (SLA) — as 32 medidas estão na [seção 10](#-10-biblioteca-de-medidas-dax-_medidas).
3. **Painéis planejados**:
   - Visão Executiva de Estoque e Valorização.
   - Análise de Consumo Histórico e Curva ABC (foco nos 28 itens Classe A).
   - Gestão de Reposição e Workflow de Solicitações (SLA por unidade).

---

## 🏁 13. Status atual e próximos passos

A **Sprint 1 (MVP I)** cobriu a fundação de dados: coleta, tratamento, modelagem Star Schema e cálculo da Curva ABC.

O **MVP II** completou a documentação: as chaves são rastreáveis até a coluna do ERP, o código do ETL está documentado função por função, as decisões de modelagem estão justificadas, a camada semântica (32 medidas) está pronta para consumo e o procedimento de atualização está descrito para o usuário final ([seção 11](#-11-manual-operacional-como-atualizar-os-dados)). O próximo passo é a **Etapa 3**: construção dos dashboards sobre este modelo, conforme os painéis planejados na [seção 12](#-12-resultados-esperados-dashboard-power-bi).

As próximas sprints incluem:

- **Sprint 2:** alertas de estoque parado/ruptura, análises preditivas de consumo, cobertura em dias, indicadores de eficiência logística.
- **Sprint 3:** documentação técnica final do modelo para integração corporativa e dashboard gerencial consolidado com KPIs estratégicos.

---

<sub>FATEC Logística — 4º Semestre | Modelo Star Schema e Engenharia de Dados em Python</sub>
