# Benchmarking empírico de microarquiteturas x86: desempenho, energia e comportamento térmico
 
![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-ETL-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib%20%2B%20Seaborn-visualiza%C3%A7%C3%A3o-11557C)
![UFPA](https://img.shields.io/badge/UFPA-Campus%20Tucuru%C3%AD-0B3D91)
 
Repositório do artigo empírico da disciplina de **Arquitetura e Organização de Computadores** (Faculdade de Engenharia de Computação, UFPA, Campus Tucuruí), sob orientação do Prof. Dr. Iago Medeiros.
 
## Resumo
 
Este projeto mede, em hardware real, como **desempenho, consumo de energia e temperatura** se relacionam em processadores de classes de potência diferentes submetidos à mesma carga de trabalho. Seis máquinas executaram **20 rodadas do Geekbench 6**, enquanto o **HWiNFO64** registrava a telemetria de sensores em cada rodada. A análise final compara três processadores Intel que cobrem as faixas de 15 W, 45 W e 125 W de TDP.
 
Os dados brutos passam por um **pipeline de dados em Python** organizado em camadas: verificação de completude, consolidação de 121 logs, higienização de 869 para 25 variáveis, correção de codificação, imputação justificada e agregação estatística em dois níveis (amostra → rodada → máquina). As saídas são tabelas estatísticas por pilar de análise, figuras no padrão da SBC em três paletas e tabelas prontas para LaTeX.
 
**Principais resultados:** o desktop de 125 W entrega o maior desempenho (Multi-Core 1,75 vez o da máquina de 45 W) com a menor variação entre rodadas. O processador de 15 W é o mais eficiente, com 730 pontos de Multi-Core por watt. A máquina de 45 W acumula estrangulamento térmico ao longo das rodadas, que sobe de 0% para cerca de 12% do tempo, sem queda no score. A relação temperatura × potência é cerca de 4 vezes mais íngreme na plataforma de 15 W do que no desktop, o que sustenta a hipótese de que a classe de TDP governa os limites térmicos.
 
**Competências aplicadas:** ingestão de dados heterogêneos, data quality, linhagem de dados em camadas, seleção de variáveis, imputação com justificativa de domínio, estatística experimental, visualização científica acessível, Python modular com logging e type hints, versionamento e documentação técnica.
 
## Sumário
 
1. [Contexto e objetivo](#1-contexto-e-objetivo)
2. [Hipóteses e resultados esperados](#2-hipóteses-e-resultados-esperados)
3. [Ambiente experimental](#3-ambiente-experimental)
4. [Arquitetura da solução](#4-arquitetura-da-solução)
5. [Pipeline de dados](#5-pipeline-de-dados)
6. [Qualidade e tratamento dos dados](#6-qualidade-e-tratamento-dos-dados)
7. [Dicionário de dados](#7-dicionário-de-dados)
8. [Modelo analítico](#8-modelo-analítico)
9. [Resultados](#9-resultados)
10. [Visualizações](#10-visualizações)
11. [Estrutura do repositório](#11-estrutura-do-repositório)
12. [Módulos e funções](#12-módulos-e-funções)
13. [Como reproduzir](#13-como-reproduzir)
14. [Práticas de engenharia aplicadas](#14-práticas-de-engenharia-aplicadas)
15. [Limitações e trabalhos futuros](#15-limitações-e-trabalhos-futuros)
16. [Glossário](#16-glossário)
17. [Referências](#17-referências)
18. [Equipe](#18-equipe)
---
 
## 1. Contexto e objetivo
 
Fabricantes divulgam desempenho de pico, mas o que um sistema entrega sob carga sustentada depende de limites físicos: potência de projeto (TDP), limites de energia (PL1 e PL2), temperatura máxima de junção (TjMAX) e capacidade de dissipação. Este estudo combina **benchmark sintético** com **telemetria de hardware** para observar esses limites em funcionamento.
 
**Objetivos**
 
- Comparar o desempenho Single-Core e Multi-Core de microarquiteturas de faixas de TDP distintas.
- Medir a variabilidade entre rodadas repetidas, como indicador de estabilidade e reprodutibilidade.
- Relacionar desempenho com potência, temperatura, clock e indicadores de limitação (throttling, PL1 e PL2).
- Estimar eficiência energética (desempenho por watt) e eficiência por ciclo de clock (IPC relativo).
## 2. Hipóteses e resultados esperados
 
As hipóteses foram formuladas a partir da revisão bibliográfica (ver [Referências](#17-referências)) e documentadas no `main.ipynb` antes da análise.
 
| ID | Hipótese / resultado esperado | Fundamentação |
|---|---|---|
| H1 | O desktop escala melhor do Single-Core para o Multi-Core do que os notebooks, porque o TDP restrito limita o turbo simultâneo de vários núcleos | `main.ipynb`, gráfico comparativo geral |
| H2 | O desktop apresenta menor dispersão entre rodadas | Ournani et al. (2020); Chen et al. (2015) |
| H3 | Plataformas com TDP restrito sofrem estrangulamento térmico acumulado, com queda de desempenho ao longo das rodadas | `main.ipynb`, evolução inter-rodadas; Lee et al. (2025) |
| H4 | O TDP é a variável dominante sobre os limites termodinâmicos: cada plataforma forma uma "nuvem" própria no plano potência × temperatura | `main.ipynb`, correlação física e dominância de TDP |
| H5 | Processadores de baixo consumo entregam mais desempenho por watt | Hennessy e Patterson (2018); métrica de desempenho por watt em `benchmark_analysis.py` |
 
O confronto entre esperado e obtido está na [seção 9.4](#94-esperado-versus-obtido).
 
## 3. Ambiente experimental
 
### 3.1 Hardware
 
| Máquina | Processador | Núcleos | TDP | RAM | Situação |
|---|---|---|---|---|---|
| **A** | Intel Core i5-13420H | 4P + 4E (híbrido) | 45 W | dual-channel | **analisada** |
| **B** | Intel Core i5-1334U | 2P + 8E (híbrido) | 15 W | dual-channel | **analisada** |
| C | AMD Ryzen 5 3500U | 4 (homogêneo) | 15 W | single-channel | coletada |
| D | Intel Core i5-8265U | 4 (homogêneo) | 15 W | single-channel | coletada |
| E | AMD Ryzen 5 5500 | 6 (homogêneo) | 65 W | dual-channel | coletada |
| **F** | Intel Core i5-14600KF | 6P + 8E (híbrido) | 125 W | dual-channel | **analisada** |
| G | — | — | — | — | coleta incompleta (1 log, sem scores) |
 
A análise final usa **A, B e F**: três processadores Intel híbridos que cobrem as faixas de 15, 45 e 125 W. A seleção é um parâmetro (`MAQUINAS_ALVO`) do `main.ipynb`, de modo que C, D e E podem entrar sem mudança de código. O pilar de GPU considera apenas A e F, que têm GPU dedicada; a máquina B opera só com GPU integrada.
 
### 3.2 Protocolo de coleta
 
- **Carga de trabalho:** Geekbench 6, 20 rodadas consecutivas por máquina, com scores Single-Core e Multi-Core.
- **Telemetria:** HWiNFO64 registrando os sensores durante cada rodada, no Windows 11. Cada log tem cerca de 170 a 300 amostras por rodada, conforme a máquina, e até cerca de 250 colunas de sensores.
- **Convenção de arquivos:** uma pasta por máquina em `data/raw/`, com 20 CSV de telemetria e 1 TXT de scores.
```text
data/raw/machine_a/
├── maqA_rodada_01.csv … maqA_rodada_20.csv   # telemetria do HWiNFO64, 1 arquivo por rodada
└── scores_maqA.txt                           # Rodada;Single_Core;Multi_Core
```
 
```text
Rodada;Single_Core;Multi_Core
01;2221;7767
02;2209;7857
```
 
## 4. Arquitetura da solução
 
O projeto segue uma arquitetura de dados em camadas. A camada bruta (`data/raw/`) é imutável; cada etapa lê a camada anterior e grava uma nova base em `data/processed/`, o que dá **linhagem rastreável** e permite reexecutar qualquer etapa isoladamente. A lógica reutilizável fica em módulos Python (`src/`); o `main.ipynb` orquestra as etapas e documenta a metodologia ao lado do código.
 
```mermaid
%%{init: {"flowchart": {"wrappingWidth": 360, "rankSpacing": 40}}}%%
flowchart TB
    COL["<b>Coleta experimental</b><br/>Geekbench 6 + HWiNFO64<br/>6 máquinas × 20 rodadas"]
    RAW[("<b>Camada bruta</b> · data/raw/<br/>121 logs CSV + 6 arquivos de scores")]
    ETL["<b>Pipeline de dados</b> · main.ipynb + src/<br/>ingestão → limpeza → imputação → agregação"]
    PROC[("<b>Camada analítica</b> · data/processed/<br/>bases intermediárias + estatística por pilar")]
    OUT["<b>Apresentação</b><br/>90 figuras PDF · tabelas LaTeX · artigo SBC"]
    COL --> RAW --> ETL --> PROC --> OUT
 
    classDef etapa fill:#E3F2FD,stroke:#1565C0,stroke-width:2px,color:#0D2A4D
    classDef dado fill:#FFF8E1,stroke:#B26A00,stroke-width:2px,color:#3E2600
    class COL,ETL,OUT etapa
    class RAW,PROC dado
```
 
| Camada | Local | Conteúdo |
|---|---|---|
| Bruta | `data/raw/` | logs e scores originais, sem alteração |
| Intermediária | `data/processed/base_*.csv` | bases consolidadas, limpas, decodificadas, filtradas e imputadas |
| Analítica | `data/processed/estatistica_experimental_pilar_*.csv`, `geekbench_scores.csv` | estatísticas por rodada e por máquina |
| Apresentação | `data/figures/final/`, `data/processed/*.png`, `tabela_latex_sbc_*.tex` | figuras e tabelas do artigo |
 
## 5. Pipeline de dados
 
O pipeline tem 11 etapas, agrupadas em três fases. Cada etapa grava um artefato próprio, o que permite inspecionar ou reexecutar qualquer ponto da cadeia.
 
```mermaid
%%{init: {"flowchart": {"wrappingWidth": 230, "nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart LR
    subgraph F1["<b>Fase 1 · Ingestão</b>"]
        direction TB
        E1["<b>1 · Completude</b><br/>20 CSV + 1 TXT por máquina"]
        E2["<b>2 · Consolidação</b><br/>121 logs → 30.840 × 869"]
        E3["<b>3 · Seleção</b><br/>máquinas A, B e F<br/>15.088 linhas"]
        E1 --> E2 --> E3
    end
    subgraph F2["<b>Fase 2 · Limpeza e qualidade</b>"]
        direction TB
        E4["<b>4 · Higienização</b><br/>869 → 570 colunas"]
        E5["<b>5 · Codificação</b><br/>correção de texto"]
        E6["<b>6 · Variáveis</b><br/>570 → 25 colunas"]
        E7["<b>7 · Conferência</b><br/>sensores duplicados"]
        E8["<b>8 · Imputação</b><br/>GPU ausente na B"]
        E4 --> E5 --> E6 --> E7 --> E8
    end
    subgraph F3["<b>Fase 3 · Análise e saídas</b>"]
        direction TB
        E9["<b>9 · Scores</b><br/>60 rodadas do Geekbench"]
        E10["<b>10 · Estatística</b><br/>amostra → rodada → máquina"]
        E11["<b>11 · Saídas</b><br/>figuras PDF e tabelas LaTeX"]
        E9 --> E10 --> E11
    end
    F1 --> F2 --> F3
 
    classDef ingest fill:#E3F2FD,stroke:#1565C0,stroke-width:2px,color:#0D2A4D
    classDef clean fill:#FFF3E0,stroke:#E65100,stroke-width:2px,color:#4E2600
    classDef analise fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#123D16
    class E1,E2,E3 ingest
    class E4,E5,E6,E7,E8 clean
    class E9,E10,E11 analise
```
 
| # | Etapa | Operação | Saída em `data/processed/` | Dimensão |
|---|---|---|---|---|
| 1 | Completude | Confere, por máquina, até 20 CSV e 1 TXT. Aceita coleta parcial e emite alerta quando há arquivos a mais | `relatorio_completude.csv` | 7 máquinas |
| 2 | Consolidação | Lê os 121 logs, remove as 2 linhas de rodapé do HWiNFO64, extrai máquina e rodada do nome do arquivo e empilha tudo | `base_consolidada_master.csv` | 30.840 × 869 |
| 3 | Seleção | Filtra as máquinas definidas em `MAQUINAS_ALVO` | `base_consolidada_testes_maquinas_selecionadas.csv` | 15.088 × 869 |
| 4 | Higienização | Diagnostica colunas 100% nulas ou zeradas e remove 299 colunas sem informação | `base_testes_maquinas_selecionadas_clean.csv` | 15.088 × 570 |
| 5 | Codificação | Corrige o rótulo "Não" corrompido na exportação | `base_testes_maquinas_selecionadas_decoded.csv` | 15.088 × 570 |
| 6 | Seleção de variáveis | Mantém as chaves, a linhagem e os 20 sensores críticos | `base_testes_maquinas_selecionadas_decoded_cols_features.csv` | 15.088 × 25 |
| 7 | Conferência | Compara sensores duplicados e audita nulos nas colunas numéricas | relatório no notebook | — |
| 8 | Imputação | Preenche com zero os sensores de GPU dedicada da máquina B, que não tem esse hardware | `base_testes_maquinas_selecionadas_imputed.csv` | 15.088 × 25 |
| 9 | Scores | Consolida os scores do Geekbench das máquinas analisadas | `geekbench_scores.csv` | 60 × 4 |
| 10 | Estatística | Agrega por rodada e depois por máquina, um arquivo por pilar | `estatistica_experimental_pilar_*.csv` | 60 linhas por pilar |
| 11 | Saídas | Gera figuras em PDF e tabelas em LaTeX | `data/figures/final/`, `tabela_latex_sbc_benchmark.tex` | 90 PDFs |
 
Trecho da consolidação (etapa 2), que garante a linhagem de cada amostra:
 
```python
df = df.iloc[:-2].copy()          # descarta o rodapé que o HWiNFO64 grava no fim do log
match = re.search(r'maq_?([A-Za-z0-9]+)_rodada_(\d+)', caminho_arquivo.name, re.IGNORECASE)
```
 
## 6. Qualidade e tratamento dos dados
 
| Problema encontrado | Tratamento | Onde |
|---|---|---|
| Separador variável (`,` ou `;`) e codificação variável (UTF-8 ou Latin-1) entre exports | leitura com tentativas ordenadas; o sucesso é validado pelo número de colunas | `telemetry_analysis.carregar_csv_telemetria` |
| Ausentes gravados como `-` ou `N/A`; linhas corrompidas | `na_values` específicos e `on_bad_lines="skip"` | `telemetry_analysis` |
| Decimal com vírgula | conversão para ponto antes de qualquer cálculo | `utils_utils.converter_decimal_brasileiro_para_float` |
| Nomes de colunas inconsistentes | normalização dos nomes | `utils_utils.normalizar_nome_coluna` |
| 299 colunas vazias ou constantes | diagnóstico de nulos e zeros, e remoção | `main.ipynb`, etapa 4 |
| Rótulo "Não" corrompido pela codificação | substituição por expressão regular | `main.ipynb`, etapa 5 |
| Sensores duplicados com leituras diferentes (ex.: duas temperaturas de CPU com diferença média de 3,42 °C) | comparação explícita; as duas leituras são mantidas e reportadas | `main.ipynb`, etapa 7 |
| Sensores de GPU dedicada ausentes na máquina B | imputação por zero, justificada pela inexistência do componente | `main.ipynb`, etapa 8 |
| Indicadores Sim/Não sem média aritmética direta | conversão em taxa de ocorrência (% do tempo com o limite ativo) | `main.ipynb`, etapa 10 |
| Sensor não suportado por uma placa | vira `NaN` com aviso único no log; o pipeline não é interrompido | `telemetry_analysis` |
 
Leitura tolerante de exports heterogêneos:
 
```python
tentativas = [(",", "utf-8"), (";", "utf-8"), (",", "latin-1"), (";", "latin-1")]
for separador, encoding in tentativas:
    try:
        df = _tentar_leitura_csv(caminho_csv, separador, encoding)
    except (UnicodeDecodeError, pd.errors.ParserError, OSError) as erro:
        ultimo_erro = erro
        continue
    if df.shape[1] > 1:            # com o separador errado, tudo cai numa única coluna
        df.columns = [u.normalizar_nome_coluna(c) for c in df.columns]
        return df
```
 
A imputação foi restrita a um caso de domínio bem definido: o zero representa a ausência física do componente, e nenhum valor é sintetizado para sensores existentes. A justificativa metodológica está registrada no `main.ipynb`, na seção de metodologia de coleta.
 
## 7. Dicionário de dados
 
Base analítica: `base_testes_maquinas_selecionadas_imputed.csv` (15.088 amostras × 25 colunas).
 
| Coluna | Pilar | Unidade | Descrição |
|---|---|---|---|
| `Maquina`, `Rodada` | chave | — | identificação da máquina e da rodada (1 a 20) |
| `Date`, `Time` | chave | — | carimbo de tempo da amostra |
| `Origem_Arquivo` | linhagem | — | arquivo bruto de origem |
| `Relógios núcleo (avg) [MHz]` | 1 | MHz | clock médio dos núcleos |
| `Relógios efetivos núcleo (avg) [MHz]` | 1 | MHz | clock efetivo, que considera o tempo em estados de repouso |
| `Uso total da CPU [%]` | 2 | % | utilização total da CPU |
| `Carga do núcleo da GPU [%]` | 2 | % | carga da GPU |
| `CPU Inteira [°C]`, `CPU Inteira [°C].1` | 3 | °C | temperatura do encapsulamento (duas leituras) |
| `Núcleo máximo [°C]` | 3 | °C | temperatura do núcleo mais quente |
| `Distância do núcleo para TjMAX (avg) [°C]` | 3 | °C | folga térmica até o limite de junção |
| `Estrangulamento térmico do núcleo (avg) [Yes/Não]` | 3 | Sim/Não | throttling térmico ativo |
| `Potência total da CPU [W]` | 4 | W | potência do pacote da CPU |
| `IA: Package-Level RAPL/PBM PL1 [Yes/Não]` | 4 | Sim/Não | limite de potência sustentada (PL1) ativo |
| `IA: Package-Level RAPL/PBM PL2 PL3 [Yes/Não]` | 4 | Sim/Não | limites de potência de curta duração (PL2/PL3) ativos |
| `Limite de desempenho - Térmico [Yes/Não]` | 4 | Sim/Não | limitação de desempenho por motivo térmico |
| `Relógio da memória [MHz]` | 5 | MHz | clock da memória principal |
| `Taxa de leituras [MB/s]`, `Taxa de gravações [MB/s]` | 5 | MB/s | vazão de leitura e gravação do armazenamento |
| `Potência das linhas GPU (avg) [W]` | 6 | W | potência da GPU |
| `GPU Clock [MHz]`, `GPU Clock [MHz].1` | 6 | MHz | clock da GPU (duas leituras do HWiNFO64) |
| `Limite térmico da GPU [°C]` | 6 | °C | limite térmico da GPU |
 
## 8. Modelo analítico
 
### 8.1 Pilares de análise
 
| Pilar | Pergunta | Variáveis |
|---|---|---|
| 1. Desempenho e clock | Que frequência cada plataforma sustenta? | clock médio e clock efetivo |
| 2. Carga de trabalho | Quanto da CPU e da GPU o benchmark ocupa? | uso da CPU, carga da GPU |
| 3. Termodinâmica e throttling | Quão perto do limite térmico cada plataforma opera? | temperaturas, folga até o TjMAX, throttling |
| 4. Energia e limites de projeto | Quanto cada plataforma consome e quão eficiente ela é? | potência, PL1, PL2, desempenho por watt |
| 5. Memória | Há diferença de banda e de acesso ao armazenamento? | clock da memória, leitura e gravação |
| 6. Subsistema de GPU | Como se comportam as GPUs dedicadas? | potência, clock e limite térmico da GPU |
 
### 8.2 Agregação em dois níveis
 
As amostras de cada log formam uma série temporal. Primeiro, cada rodada é resumida em uma linha (média e mediana das amostras). Depois, as 20 rodadas de cada máquina são resumidas em média, mediana e **desvio padrão entre rodadas**. Assim, a variabilidade reportada é a variabilidade experimental entre execuções, e não o ruído amostra a amostra dentro de um log.
 
$$\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i \qquad s = \sqrt{\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})^2} \qquad CV = \frac{s}{\bar{x}}$$
 
O desvio padrão é amostral (correção de Bessel, $n-1$), pois as 20 rodadas são uma amostra do comportamento da máquina.
 
### 8.3 Métricas derivadas
 
$$\text{Desempenho por watt} = \frac{\text{Score Multi-Core}}{\bar{P}_{\text{CPU}}\ (\text{W})} \qquad \text{IPC relativo} = \frac{\text{Score médio}}{\bar{f}_{\text{efetiva}}\ (\text{MHz})}$$
 
- **Taxa de ocorrência:** para os indicadores Sim/Não, é a fração das amostras de cada rodada com o limite ativo.
- **IPC relativo:** é um indicador aproximado. O score do Geekbench é um índice sintético ponderado, e não uma contagem de instruções; a métrica serve apenas para comparar as máquinas deste estudo entre si.
- **Correlação física:** regressão linear simples por mínimos quadrados ordinários (OLS), com a potência da CPU como variável independente e a temperatura da CPU como dependente, ajustada separadamente para cada máquina.
## 9. Resultados
 
### 9.1 Benchmark (Geekbench 6, 20 rodadas)
 
| Máquina | Single-Core ($\bar{x} \pm s$) | CV | Multi-Core ($\bar{x} \pm s$) | CV | Multi / Single |
|---|---|---|---|---|---|
| A — i5-13420H, 45 W | 2.216,2 ± 21,2 | 0,96% | 8.116,5 ± 135,3 | 1,67% | 3,66 |
| B — i5-1334U, 15 W | 1.852,0 ± 91,1 | 4,92% | 6.107,7 ± 155,7 | 2,55% | 3,30 |
| F — i5-14600KF, 125 W | 2.814,5 ± 6,7 | 0,24% | 14.218,8 ± 121,9 | 0,86% | 5,05 |
 
### 9.2 Telemetria por pilar (média ± desvio padrão entre rodadas)
 
| Métrica | A (45 W) | B (15 W) | F (125 W) |
|---|---|---|---|
| Clock médio dos núcleos (MHz) | 2.132,7 ± 159,5 | 1.892,8 ± 96,6 | 4.520,9 ± 6,8 |
| Clock efetivo (MHz) | 539,0 ± 82,3 | 450,3 ± 17,6 | 390,8 ± 41,9 |
| Uso da CPU (%) | 18,3 ± 2,3 | 18,5 ± 1,5 | 8,9 ± 0,9 |
| Temperatura da CPU (°C) | 55,5 ± 2,2 | 59,7 ± 1,6 | 43,9 ± 2,5 |
| Núcleo mais quente (°C) | 55,0 ± 2,2 | 59,3 ± 1,5 | 44,3 ± 2,4 |
| Folga até o TjMAX (°C) | 51,3 ± 1,3 | 44,7 ± 1,4 | 61,8 ± 2,2 |
| Potência da CPU (W) | 14,0 ± 1,3 | 8,4 ± 0,6 | 30,7 ± 2,2 |
| Desempenho por watt (Multi-Core/W) | 585,7 ± 72,2 | 729,5 ± 41,7 | 465,2 ± 30,8 |
| Tempo em throttling térmico (%) | 7,5 ± 3,7 | 0,3 ± 0,5 | 0,0 |
| Tempo com PL1 ativo (%) | 0,0 | 2,1 ± 1,7 | 0,0 |
| Tempo com PL2/PL3 ativo (%) | 0,0 | 0,2 ± 0,3 | 0,0 |
| Limite de desempenho térmico ativo (%) | 94,6 ± 21,9 | sensor indisponível | 0,0 |
| Clock da memória (MHz) | 2.593,7 | 1.330,1 | 1.596,1 |
| Potência da GPU (W) | 4,6 ± 1,6 | sem GPU dedicada | 9,3 ± 0,2 |
 
As médias cobrem toda a janela registrada em cada rodada, incluindo as pausas entre os testes do Geekbench. Por isso o uso médio da CPU e o clock efetivo ficam baixos; o uso máximo chega a 100% nas máquinas A e B e a 92% na F.
 
> **Nota de validação.** As taxas dos indicadores Sim/Não desta tabela foram recalculadas a partir de `base_testes_maquinas_selecionadas_imputed.csv`. A versão atual da etapa 10 do `main.ipynb` mapeia apenas o valor `"Yes"`, enquanto o HWiNFO64 em português exporta `"Sim"`; por isso, as colunas `_Taxa` de `estatistica_experimental_pilar_3` e `_4` registram zero. A função `utils_utils.converter_sim_nao_para_booleano` já trata os dois idiomas e deve substituir o mapeamento do notebook.
 
### 9.3 Correlação potência × temperatura (OLS por máquina, base imputada)
 
| Máquina | Inclinação (°C/W) | r de Pearson | Potência máxima (W) | Temperatura máxima (°C) |
|---|---|---|---|---|
| A (45 W) | 0,58 | 0,57 | 69,1 | 95 |
| B (15 W) | 0,75 | 0,51 | 39,1 | 97 |
| F (125 W) | 0,19 | 0,47 | 180,6 | 83 |
 
### 9.4 Esperado versus obtido
 
| ID | Esperado | Obtido | Leitura |
|---|---|---|---|
| H1 | Maior escalabilidade Multi/Single no desktop | F: 5,05; A: 3,66; B: 3,30 | **Confirmada** |
| H2 | Menor dispersão no desktop | CV Multi-Core: F 0,86%, A 1,67%, B 2,55% | **Confirmada** |
| H3 | Throttling acumulado e queda de score ao longo das rodadas | Na A, o throttling sobe de 0% (rodadas 1 e 2) para 11–12% (rodadas 17 a 20), mas o score Multi-Core não cai; B quase não registra throttling (0,3%) e aciona PL1 em 2,1% do tempo; F não registra | **Parcial:** há saturação térmica acumulada na A, sem perda de desempenho mensurável |
| H4 | Cada plataforma ocupa uma região própria no plano potência × temperatura | Potências médias separadas (8,4 / 14,0 / 30,7 W); a mesma potência aquece cerca de 4 vezes mais a B (0,75 °C/W) do que a F (0,19 °C/W); a F tem a maior folga até o TjMAX | **Sustentada:** a temperatura acompanha a classe de TDP e a capacidade de dissipação da plataforma, não a potência absoluta |
| H5 | Maior desempenho por watt no baixo consumo | B: 730; A: 586; F: 465 pontos por watt | **Confirmada** |
 
## 10. Visualizações
 
As figuras seguem as diretrizes da SBC: tipografia sem serifa, barras de erro com o desvio padrão amostral entre rodadas e exportação vetorial em 300 DPI, pronta para `\includegraphics`. Cada gráfico é gerado em **três paletas**: padrão, acessível e preto e branco com hachuras, para que as categorias continuem distinguíveis sem depender de cor e em impressão monocromática.
 
**Desempenho Single-Core e Multi-Core por máquina**
 
![Comparativo de scores do Geekbench 6](data/processed/grafico_barras_comparativo_benchmark_scores.png)
 
**Estabilidade do score Multi-Core ao longo das 20 rodadas**
 
![Evolução do score Multi-Core por rodada](data/processed/grafico_linhas_evolucao_rodadas_multicore.png)
 
**Potência × temperatura, com regressão OLS por máquina**
 
![Correlação entre potência e temperatura da CPU](data/processed/grafico_dispers%C3%A3o_potencia_vs_temperatura.png)
 
**Catálogo de figuras**
 
| Pilar | Tipos de gráfico | Local |
|---|---|---|
| 1 e 2 | barras com erro, boxplot, séries por rodada, dispersão | gerados pelo notebook em `results/figures/final_plots/` |
| 3 | barras (pacote, núcleo e GPU), boxplot de temperaturas, séries por rodada | `data/figures/final/` |
| 4 | eixo duplo potência × eficiência, dispersão por quadrantes, boxplot de eficiência | `data/figures/final/` |
| 5 | dispersão e boxplot da memória, barras de vazão do armazenamento | `data/figures/final/` |
| 6 | dispersão e boxplot de clocks da GPU | `data/figures/final/` |
| Benchmark e exploração | barras de scores, evolução por rodada, séries temporais facetadas, termodinâmica e TjMAX | `data/processed/*.png` |
 
## 11. Estrutura do repositório
 
```text
aoc-empirical-benchmark/
├── main.ipynb                          # orquestração do pipeline e documentação metodológica
├── executar_utilitarios.ipynb          # auxiliar para executar notebooks utilitários
├── src/
│   ├── utils_utils.py                  # caminhos, logging, completude e funções de limpeza
│   ├── telemetry_analysis.py           # ingestão e agregação da telemetria do HWiNFO64
│   ├── benchmark_analysis.py           # scores do Geekbench e métricas de eficiência
│   └── plotting_engine.py              # estilo e gráficos no padrão SBC
├── data/
│   ├── raw/                            # camada bruta e imutável
│   │   ├── machine_a/ … machine_f/     # 20 CSV + 1 TXT por máquina
│   │   └── machine_g/                  # coleta incompleta
│   ├── processed/                      # camadas intermediária e analítica
│   │   ├── relatorio_completude.csv
│   │   ├── base_consolidada_master.csv
│   │   ├── base_consolidada_testes_maquinas_selecionadas.csv
│   │   ├── base_testes_maquinas_selecionadas_{clean,decoded,decoded_cols_features,imputed}.csv
│   │   ├── geekbench_scores.csv
│   │   ├── estatistica_experimental_pilar_{1..6}_*.csv
│   │   ├── tabela_estatistica_benchmark_scores.csv
│   │   ├── tabela_latex_sbc_benchmark.tex
│   │   └── grafico_*.png
│   └── figures/final/                  # 90 figuras em PDF
├── docs/fichamentos/                   # 19 fichamentos (md, ipynb e pdf)
└── tests/                              # notebooks de inspeção de arquivos individuais
```
 
## 12. Módulos e funções
 
| Módulo | Responsabilidade | Funções principais |
|---|---|---|
| [`utils_utils.py`](src/utils_utils.py) | infraestrutura e limpeza | `localizar_raiz_projeto`, `obter_caminhos` (dataclass `CaminhosProjeto`), `configurar_logger`, `verificar_estrutura_diretorios` (dataclass `RelatorioMaquina`), `exibir_relatorio_completude`, `normalizar_nome_coluna`, `converter_decimal_brasileiro_para_float`, `converter_sim_nao_para_booleano`, `coeficiente_de_variacao`, `extrair_numero_rodada` |
| [`telemetry_analysis.py`](src/telemetry_analysis.py) | telemetria do HWiNFO64 | `carregar_csv_telemetria`, `selecionar_colunas_criticas`, `limpar_dataframe_telemetria`, `agregar_rodada`, `consolidar_telemetria_maquina`, `consolidar_telemetria_todas_maquinas`, `calcular_estatisticas_telemetria`, `calcular_percentual_throttling` |
| [`benchmark_analysis.py`](src/benchmark_analysis.py) | scores e eficiência | `carregar_scores_maquina`, `calcular_estatisticas_benchmark`, `consolidar_benchmark_todas_maquinas`, `calcular_desempenho_por_watt`, `calcular_ipc_relativo` |
| [`plotting_engine.py`](src/plotting_engine.py) | visualização SBC | `configurar_estilo_sbc`, `grafico_barras_com_erro`, `grafico_dispersao`, `grafico_linha_temporal`, `grafico_boxplot_variabilidade` |
 
## 13. Como reproduzir
 
**Requisitos:** Python 3.14 (versão usada no desenvolvimento), pandas, NumPy, Matplotlib, Seaborn, Jinja2 e Jupyter. O repositório versiona as bases intermediárias e ocupa cerca de 300 MB.
 
```bash
git clone https://github.com/prfs91/aoc-empirical-benchmark.git
cd aoc-empirical-benchmark
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install pandas numpy matplotlib seaborn jinja2 jupyter
jupyter notebook main.ipynb
```
 
Execute as células em ordem. O notebook localiza a raiz do projeto, adiciona `src/` ao caminho de importação, confere as dependências e regrava cada camada em `data/processed/`.
 
**Parâmetros principais do `main.ipynb`:**
 
| Parâmetro | Função |
|---|---|
| `MAQUINAS_ALVO` | máquinas incluídas na análise |
| `NOMES_EXIBICAO` | rótulos usados em tabelas e gráficos |
| `graficos_alvo`, `paletas_alvo` | variações e paletas exportadas para cada pilar |
 
**Para incluir uma nova máquina:** crie `data/raw/machine_x/` com os 20 CSV e o TXT no padrão de nome e reexecute o notebook. As pastas são descobertas automaticamente.
 
## 14. Práticas de engenharia aplicadas
 
- **Camadas de dados com linhagem:** o bruto não é alterado; cada etapa gera um artefato novo, e cada amostra carrega a coluna `Origem_Arquivo`.
- **Ingestão resiliente:** tentativas ordenadas de separador e codificação, exceções específicas e nenhum `except: pass` silencioso.
- **Validação antes do processamento:** relatório de completude com alertas para coleta parcial ou excedente.
- **Programação defensiva:** nenhuma estatística é calculada sobre conjunto vazio; entradas inválidas retornam `NaN` ou `None` com aviso.
- **Código modular e tipado:** funções de responsabilidade única com docstrings, `type hints`, `dataclasses` e `pathlib` para caminhos portáveis.
- **Observabilidade:** `logging` padronizado em todo o pipeline, em vez de `print`.
- **Execução sem interface gráfica:** backend `Agg` do Matplotlib, compatível com scripts e integração contínua.
- **Reprodutibilidade:** pipeline reexecutável ponta a ponta, parametrizado por máquina e com descoberta automática de dados novos.
- **Documentação junto ao código:** metodologia, fórmulas e justificativas registradas no notebook e nos docstrings.
## 15. Limitações e trabalhos futuros
 
**Limitações**
 
- O score do Geekbench é sintético, e o IPC relativo é um indicador aproximado.
- Potência e temperatura vêm de sensores lidos por software (HWiNFO64), sem medição elétrica externa.
- As médias cobrem toda a janela de cada log, incluindo pausas entre testes.
- Processadores AMD não expõem PL1 e PL2 da mesma forma que os Intel, o que limita a comparação das máquinas C e E no pilar 4.
- A análise final usa 3 das 6 máquinas com coleta completa.
**Trabalhos futuros**
 
- Corrigir o mapeamento Sim/Não da etapa 10 usando `converter_sim_nao_para_booleano` e regenerar as tabelas dos pilares 3 e 4.
- Incluir as máquinas C, D e E para comparar arquiteturas híbridas e homogêneas, e memória single-channel e dual-channel.
- Migrar as funções de plotagem do notebook para o `plotting_engine.py` e unificar as pastas de saída das figuras.
- Adicionar `requirements.txt`, testes automatizados (pytest) para as funções de ingestão e limpeza, e uma interface de linha de comando para executar o pipeline sem o notebook.
- Gravar as camadas intermediárias em Parquet, reduzindo espaço em disco e tempo de leitura.
## 16. Glossário
 
| Termo | Definição |
|---|---|
| TDP | potência de projeto térmico: a dissipação sustentada para a qual o processador é especificado |
| PL1 / PL2 | limites de potência da Intel (RAPL): PL1 é o limite sustentado, e PL2 o limite de curta duração para turbo |
| TjMAX | temperatura máxima de junção; a "folga até o TjMAX" é a margem térmica restante |
| Throttling térmico | redução de clock acionada para proteger o processador do superaquecimento |
| Clock efetivo | frequência média que considera o tempo em estados de repouso (C-states) |
| P-core / E-core | núcleos de desempenho e de eficiência das arquiteturas híbridas da Intel |
| CV | coeficiente de variação: desvio padrão dividido pela média |
| OLS | mínimos quadrados ordinários, método de ajuste da regressão linear |
 
## 17. Referências
 
Os fichamentos completos, com citações diretas, paráfrases e o mapeamento para as colunas do HWiNFO64, estão em [`docs/fichamentos/md/`](docs/fichamentos/md).
 
**Metodologia de avaliação de desempenho e estatística**
 
- HEIDELBERGER, P.; LAVENBERG, S. S. Computer Performance Evaluation Methodology. *IEEE Transactions on Computers*, v. C-33, n. 12, p. 1195–1220, 1984. — [fichamento](docs/fichamentos/md/fichamento_ComputerPerformanceEvaluationMethodology_Heidelberger.md)
- JOHN, L. K.; EECKHOUT, L. (Ed.). *Performance Evaluation and Benchmarking*. Boca Raton: CRC Press, 2006. — [fichamento](docs/fichamentos/md/fichamento_PerformanceEvaluationAndBenchmarking_JohnEeckhout.md)
- MASHEY, J. R. War of the Benchmark Means: Time for a Truce. *ACM SIGARCH Computer Architecture News*, v. 32, n. 4, p. 1–14, 2004. — [fichamento](docs/fichamentos/md/fichamento_WarOfTheBenchmarkMeans_Mashey.md)
- CHEN, T. et al. Statistical Performance Comparisons of Computers. *IEEE Transactions on Computers*, v. 64, n. 5, p. 1442–1455, 2015. — [fichamento](docs/fichamentos/md/fichamento_StatisticalPerformanceComparisons_Chen.md)
- BEYER, D.; LÖWE, S.; WENDLER, P. Reliable benchmarking: requirements and solutions. *International Journal on Software Tools for Technology Transfer*, v. 21, p. 1–29, 2019. — [fichamento](docs/fichamentos/md/fichamento_ReliableBenchmarkingRequirementsSolutions_Beyer.md)
- CULLINAN, C.; WYANT, C.; FRATTESI, T. *Computing Performance Benchmarks among CPU, GPU, and FPGA*. Worcester Polytechnic Institute, 2012. — [fichamento](docs/fichamentos/md/fichamento_ComputingPerformanceBenchmarksCPUGPUFPGA_Cullinan.md)
- GARCIA, A. M. *Easing the Benchmarking of Parallel Stream Processing on Multi-cores*. Tese (Doutorado) — PUCRS, 2023. — [fichamento](docs/fichamentos/md/fichamento_EasingBenchmarkingParallelStreamProcessing_Garcia.md)
- LUCENA, E. G. M. de; XAVIER-DE-SOUZA, S. Estudo de Abordagens Para Redução do Tempo de Avaliação de Desempenho de Programas Paralelos. Sociedade Brasileira de Computação. — [fichamento](docs/fichamentos/md/fichamento_ReducaoTempoAvaliacaoDesempenhoProgramasParalelos_Lucena.md)
**Energia, potência e gerenciamento térmico**
 
- BIRCHER, W. L.; JOHN, L. K. Complete System Power Estimation Using Processor Performance Events. *IEEE Transactions on Computers*, v. 61, n. 4, p. 563–577, 2012. — [fichamento](docs/fichamentos/md/fichamento_CompleteSystemPowerEstimation_Bircher.md)
- OURNANI, Z. et al. Taming Energy Consumption Variations in Systems Benchmarking. In: *ACM/SPEC ICPE*, 2020, p. 36–47. — [fichamento](docs/fichamentos/md/fichamento_TamingEnergyConsumptionVariations_Ournani.md)
- PAUL, I. et al. Coordinated Energy Management in Heterogeneous Processors. In: *SC'13*, ACM, 2013, p. 1–11. — [fichamento](docs/fichamentos/md/fichamento_CoordinatedEnergyManagement_Paul.md)
- LIU, C. et al. Frequency Throttling Side-Channel Attack. In: *ACM CCS '22*, 2022, p. 1977–1991. — [fichamento](docs/fichamentos/md/fichamento_FrequencyThrottlingSideChannel_Liu.md)
- NISHA, P. et al. Run-time Prevention of Thermal Throttling on the Edge using Reinforcement-Learning Based Predictive Thermal Aware Power and Performance Management. In: *IEEE NEWCAS*, 2024. — [fichamento](docs/fichamentos/md/fichamento_RunTimePreventionThermalThrottlingEdge_Nisha.md)
- LEE, J. Y. et al. Thermal Challenges and Opportunities for Off-the-shelf 3D-stacked CPUs. In: *IEEE/ACM ISLPED*, 2025. — [fichamento](docs/fichamentos/md/fichamento_ThermalChallengesOpportunities3DStackedCPUs_Lee.md)
- DAMASCENO, E. V. *No Cerne da Eficiência: Uma Análise Comparativa sobre Compiladores e seu Desempenho*. TCC (Engenharia de Computação) — UFPA, Campus Tucuruí, 2023. — [fichamento](docs/fichamentos/md/fichamento_NoCerneDaEficiencia_Damasceno.md)
- PATEL, S. P. *Lifecycle Carbon Footprint and Sustainability Evaluation of DRAM-based Processing in Memory Computing Architectures*. Dissertação — University of Kentucky, 2025. — [fichamento](docs/fichamentos/md/fichamento_LifecycleCarbonFootprintDRAM_PIM_Patel.md)
- SOARES, L. B. *A Simulation-Based Methodology focused on Energy-efficient Approximate Hardware Accelerators Design*. Tese — UFRGS, 2018. — [fichamento](docs/fichamentos/md/fichamento_SimulationBasedMethodologyApproximateHardwareAccelerators_Soares.md)
**Memória e arquiteturas multi-core**
 
- ALVES, M. A. Z. *Avaliação do Compartilhamento das Memórias Cache no Desempenho de Arquiteturas Multi-Core*. Dissertação — UFRGS, 2009. — [fichamento](docs/fichamentos/md/fichamento_CompartilhamentoCacheMultiCore_Alves.md)
- SRINIVASAN, S. et al. CMP Memory Modeling: How Much Does Accuracy Matter? In: *Workshop on Chip Multiprocessor Memory Systems and Interconnects (CMP-MSI)*. — [fichamento](docs/fichamentos/md/fichamento_CMPMemoryModeling_Srinivasan.md)
**Base teórica geral**
 
- HENNESSY, J. L.; PATTERSON, D. A. *Computer Architecture: A Quantitative Approach*. 6. ed. Morgan Kaufmann, 2018.
## 18. Equipe
 
Projeto desenvolvido em grupo na disciplina de Arquitetura e Organização de Computadores, Faculdade de Engenharia de Computação (FECOMP), UFPA, Campus Tucuruí.
 
| Integrante | GitHub |
|---|---|
| Pamella Roberta Ferreira da Silva | [prfs91](https://github.com/prfs91) |
| Cinara Oliveira da Silva | [ciinara](https://github.com/ciinara) |
| Nicolas Martins Sousa | [Nico885-svg](https://github.com/Nico885-svg) |
| Leandro Nascimento Vitório | [Vitorioln](https://github.com/Vitorioln) |
| Raony Olivio Dias Capela | [rahoneeeh](https://github.com/rahoneeeh) |
| Nauan Christo de Aquino | [Nauanx1](https://github.com/Nauanx1) |
 
**Orientação:** Prof. Dr. Iago Medeiros.
 
A coleta nas máquinas e as definições experimentais (número de rodadas e variáveis críticas) foram feitas em conjunto pela equipe. Pamella Roberta estruturou o repositório e versionou o código, os dados e a documentação; por isso, todos os commits estão em seu nome.
