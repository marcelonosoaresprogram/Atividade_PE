# 🚗 Fatores de Risco e Severidade de Acidentes nas Rodovias Federais de Goiás (2026)

Este repositório contém o projeto de análise estatística descritiva e inferencial dos acidentes de trânsito ocorridos nas rodovias federais (BRs) que cortam o estado de Goiás ao longo do ano de 2026. O estudo baseia-se nos registros oficiais disponibilizados pela Polícia Rodoviária Federal (PRF).

---

## 🎯 Objetivos do Estudo
O trabalho visa identificar padrões espaciais, temporais, meteorológicos e comportamentais na dinâmica dos acidentes viários de Goiás. Para isso, estruturou-se a investigação em torno de **cinco hipóteses fundamentais**:

1. **Hipótese 1 (Impacto Climático na Letalidade):** Acidentes sob condições climáticas adversas (chuva, neblina) apresentam maior taxa média de letalidade do que acidentes sob clima favorável.
2. **Hipótese 2 (Fase do Dia vs. Letalidade):** O período noturno apresenta letalidade superior devido à menor visibilidade e ao cansaço.
3. **Hipótese 3 (Fadiga e Álcool na Madrugada):** Ocorrências ligadas a fatores fisiológicos humanos (dormir ao volante, consumo de álcool) ocorrem majoritariamente no período noturno/madrugada.
4. **Hipótese 4 (Gravidade por Tipo de Causa):** Infrações dinâmicas graves (velocidade incompatível, ultrapassagem indevida) exibem maior letalidade média do que colisões traseiras comuns.
5. **Hipótese 5 (Preponderância da Falta de Atenção):** A distração ou reação tardia constitui a causa mais frequente (moda qualitativa) dos acidentes.

---

## 📂 Estrutura do Projeto
A organização dos arquivos no repositório segue a estrutura descrita abaixo:

```text
Atividade_PE/
├── .gitignore
├── README.md               # Este arquivo de documentação
├── pyproject.toml          # Arquivo de configuração de dependências (Poetry)
├── poetry.lock             # Lockfile de dependências do Python
├── data/
│   ├── dataset/
│   │   └── datatran2026.csv # Dataset filtrado de acidentes da PRF
│   └── roteiro_trabalho/
│       └── roteiro_trabalho.pdf # Roteiro de instruções do projeto
├── paper/
│   ├── main.tex            # Fonte em LaTeX do relatório escrito
│   ├── main.pdf            # Relatório compilado final em PDF (13 páginas)
│   └── *.png               # Gráficos e visualizações geradas para o relatório
└── scripts/
    └── analise.ipynb       # Jupyter Notebook contendo toda a análise linear
```

---

## 🛠️ Tecnologias e Dependências
O processamento, tratamento e modelagem estatística foram conduzidos utilizando a stack científica clássica da linguagem **Python (3.10+)**:

* **Pandas & Numpy:** Manipulação e processamento de tabelas de dados.
* **Scipy (stats):** Execução do teste de hipótese inferencial (Teste t de Welch para variâncias desiguais).
* **Matplotlib & Seaborn:** Geração de gráficos, histogramas, box-plots e distribuições densidade de probabilidade.
* **LaTeX (pdfTeX):** Redação científica e diagramação de tabelas e equações sob normas ABNT.

---

## 🚀 Como Executar o Projeto

### 1. Clonar o repositório
```bash
git clone https://github.com/marcelonosoaresprogram/Atividade_PE.git
cd Atividade_PE
```

### 2. Configurar o Ambiente Virtual (via Poetry)
Este projeto utiliza o [Poetry](https://python-poetry.org/) para gerenciamento robusto de dependências:
```bash
# Instalar dependências declaradas no lockfile
poetry install
```

### 3. Executar a Análise de Dados
Abra o Jupyter Notebook para rodar os blocos de código linearmente:
```bash
poetry run jupyter notebook scripts/analise.ipynb
```

### 4. Compilar o Relatório LaTeX
Para gerar o PDF do paper a partir do fonte `.tex`:
```bash
cd paper
pdflatex main.tex
pdflatex main.tex  # Executado duas vezes para ajustar referências cruzadas e sumário
```

---

## 👥 Autores
* **Discente:** Marcelo do Nascimento Oliveira Soares
* **Docente:** Prof. Márcio Augusto
* **Instituição:** Universidade Federal de Goiás (UFG)
