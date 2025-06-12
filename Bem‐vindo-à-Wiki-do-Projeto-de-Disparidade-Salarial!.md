# Bem-vindo à Wiki do Projeto de Disparidade Salarial!

Este espaço é dedicado a documentar o projeto **"Disparidade Salarial dos Profissionais de Dados no Brasil"**, desenvolvido como parte da disciplina de Projeto: Desenvolvimento de um Sistema de Ciência de Dados no curso de Ciência de Dados da PUC Minas.

O objetivo principal deste projeto é investigar, compreender e modelar os fatores que influenciam a variação salarial entre profissionais de dados no Brasil, utilizando técnicas de Ciência de Dados e Machine Learning.

Navegue pelas páginas deste Wiki para entender em detalhes a nossa metodologia, os dados utilizados, as análises realizadas e os resultados obtidos.

## Estrutura do Projeto

* **[1. Introdução e Contextualização](https://github.com/ICEI-PUC-Minas-PPL-CDIA/ppl-cd-pcd-sist-int-2025-1-grupo2-disparidade-salarial-2025-1/wiki/1.-Introdução-e-Contextualização)**
    * Entenda o problema da desigualdade salarial no setor de tecnologia, nossos objetivos e as justificativas para este estudo.

* **[2. Fontes de Dados e Dicionário](https://github.com/ICEI-PUC-Minas-PPL-CDIA/ppl-cd-pcd-sist-int-2025-1-grupo2-disparidade-salarial-2025-1/wiki/2.-Fontes-de-Dados-e-Dicionário)**
    * Conheça os datasets utilizados, incluindo o "State of Data Brazil 2023" e as bases auxiliares.

* **[3. Análise Exploratória de Dados (EDA)](https://github.com/ICEI-PUC-Minas-PPL-CDIA/ppl-cd-pcd-sist-int-2025-1-grupo2-disparidade-salarial-2025-1/wiki/3.-Análise-Exploratória-de-Dados-\(EDA\))**
    * Explore as visualizações e os insights iniciais que guiaram nossa modelagem.

* **[4. Modelagem e Resultados](https://github.com/ICEI-PUC-Minas-PPL-CDIA/ppl-cd-pcd-sist-int-2025-1-grupo2-disparidade-salarial-2025-1/wiki/4.-Modelagem-e-Resultados)**
    * Veja detalhes técnicos dos modelos de Machine Learning implementados, incluindo Random Forest, LightGBM e Redes Neurais.

* **[5. Como Contribuir e Executar o Projeto](https://github.com/ICEI-PUC-Minas-PPL-CDIA/ppl-cd-pcd-sist-int-2025-1-grupo2-disparidade-salarial-2025-1/wiki/5.-Como-Contribuir-e-Executar-o-Projeto)**
    * Instruções para replicar nosso ambiente e contribuir para o projeto.

## Equipe
* Enzo Alves Barcelos Gripp
* Gabriel Chaves Nascimento
* Pedro Dias Soares

# 1. Introdução e Contextualização

## Problema

O setor de tecnologia e dados no Brasil, apesar do crescimento exponencial, reflete desigualdades salariais históricas presentes no mercado de trabalho nacional. Fatores como experiência, gênero, etnia, nível educacional, localização geográfica e setor de atuação influenciam significativamente a remuneração dos profissionais.

Empresas frequentemente enfrentam dificuldades para estabelecer salários justos e competitivos, por não possuírem um padrão claro que considere as múltiplas variáveis que impactam o valor de um profissional de dados.

## Objetivo Geral

Desenvolver um sistema inteligente para **compreender os fatores que influenciam a variação salarial** dos profissionais de dados no Brasil e **auxiliar na equiparação salarial** desses, utilizando técnicas de ciência de dados para identificar padrões e tendências.

### Objetivos Específicos

1.  **Explorar e Analisar Dados:** Extrair e tratar dados da pesquisa *State of Data Brazil 2023* e de bases auxiliares.
2.  **Identificar Fatores Relevantes:** Analisar o impacto de variáveis como experiência, setor, nível educacional, habilidades técnicas, gênero e etnia.
3.  **Aplicar Modelos Preditivos:** Utilizar algoritmos de Machine Learning para prever a variação salarial com base nos fatores identificados.
4.  **Gerar Insights para o Mercado:** Fornecer recomendações para auxiliar profissionais e empresas na tomada de decisões sobre carreira e políticas de remuneração.

## Justificativa

A análise da disparidade salarial é um tema de alta relevância, com impacto direto na carreira dos profissionais e na capacidade das empresas de atrair e reter talentos. Este estudo se propõe a trazer mais clareza e objetividade para a discussão, fundamentando-a em dados concretos e análises estatísticas robustas. Os resultados podem servir como guia para negociações salariais, planejamento de carreira e formulação de políticas de RH mais justas e equitativas.

## Público-Alvo

Este projeto é destinado a quatro perfis principais:
* **Profissionais de Dados:** Para avaliar sua posição no mercado e planejar seu crescimento.
* **Gestores e Recrutadores de RH:** Para ajustar faixas salariais e estruturar políticas de retenção.
* **Pesquisadores e Acadêmicos:** Para explorar padrões e desigualdades no mercado de trabalho de tecnologia.
* **Órgãos Governamentais:** Para obter subsídios para a formulação de políticas públicas de inclusão e regulamentação.

# 2. Fontes de Dados e Dicionário

## Fonte Principal

* **State of Data Brazil 2023:**
    * **Descrição:** Pesquisa anual realizada pela comunidade Data Hackers em parceria com a Bain & Company. Mapeia o perfil dos profissionais de dados no Brasil, abrangendo salários, ferramentas, nível de experiência, formação acadêmica, entre outros.
    * **Volume:** A pesquisa de 2023 contou com a participação de mais de 5.200 profissionais.

## Fontes Auxiliares

* **Microdados do Censo da Educação Superior (INEP):**
    * **Descrição:** Utilizados para enriquecer a análise com informações sobre a oferta de educação superior e o perfil do corpo docente por estado.
    * **Link:** `https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/censo-da-educacao-superior`

* **Pesquisa Nacional por Amostra de Domicílios Contínua (PNAD-C):**
    * **Descrição:** Utilizada para complementar a análise com dados demográficos e de formalidade de emprego em um contexto nacional mais amplo.
    * **Link:** `https://basedosdados.org/dataset/9fa532fb-5681-4903-b99d-01dc45fd527a?table=a04fc85d-908a-4393-b51d-1bd517a40210`

## Dicionário de Dados (Principais Atributos Relevantes)

A tabela abaixo resume os principais atributos utilizados na modelagem, extraídos ou derivados das fontes de dados.

| Atributo | Código de Referência | Descrição | Relevância |
| :--- | :--- | :--- | :--- |
| **Nível de ensino** | `P1l` | Nível de ensino alcançado pelo profissional (Graduação, Mestrado, etc.). | Alta |
| **Área de formação** | `P1m` | Área de formação acadêmica (TI, Economia, Engenharia, etc.). | Alta |
| **Faixa salarial** | `P2h` | Faixa salarial mensal declarada pelo profissional. | Alta |
| **Experiência** | `P2i` | Tempo de experiência do profissional na área de dados. | Alta |
| **Senioridade** | `P2g` | Nível de senioridade (Júnior, Pleno, Sênior). | Alta |
| **Localização** | `P1i1` | Unidade Federativa (UF) onde o profissional reside. | Alta |
| **Setor da empresa** | `P2b` | Setor de atuação da empresa onde o profissional trabalha. | Alta |
| **Cargo atual** | `P2f` | Cargo atual ocupado pelo profissional. | Alta |
| **Gênero** | `P1b` | Identidade de gênero do profissional. | Alta |
| **Raça/Etnia** | `P1c` | Cor ou raça declarada pelo profissional. | Alta |


# 3. Análise Exploratória de Dados (EDA)

A Análise Exploratória de Dados (EDA) foi um passo fundamental para compreender a estrutura dos dados, identificar padrões e gerar hipóteses antes da modelagem. Abaixo estão alguns dos principais insights visuais obtidos.

### Distribuição Salarial Geral

O histograma dos salários estimados mostra uma distribuição assimétrica à direita, com múltiplos picos (multimodal).

* **Concentração:** A maior parte dos profissionais se concentra em faixas salariais abaixo de R$ 16.000.
* **Picos Principais:** Observam-se picos de concentração em torno de R$ 4.000-R$ 6.000 e, principalmente, R$ 10.000-R$ 12.000.
* **Cauda Longa:** A "cauda" para a direita indica que um número menor de profissionais alcança salários significativamente mais altos.

![Distribuição Salarial](https://github.com/ICEI-PUC-Minas-PPL-CDIA/ppl-cd-pcd-sist-int-2025-1-grupo2-disparidade-salarial-2025-1/assets/78878523/cb8d3675-ed41-4fcb-bf09-7f1c8b69cda4)

### Interação entre Formação e Experiência

A análise da interação entre o nível de formação acadêmica e o tempo de experiência revela que ambos são cruciais para a progressão salarial.

* **Impacto da Experiência:** Em todos os níveis de formação, a probabilidade de ter um salário alto aumenta consistentemente com mais anos de experiência.
* **Impacto da Formação:** Para um mesmo nível de experiência, um maior grau de formação (Mestrado, Doutorado) está associado a uma maior probabilidade de salário alto.
* **Sinergia:** A combinação de **alta formação E alta experiência** resulta nas maiores probabilidades de remuneração elevada.

![Interação Formação e Experiência](https://github.com/ICEI-PUC-Minas-PPL-CDIA/ppl-cd-pcd-sist-int-2025-1-grupo2-disparidade-salarial-2025-1/assets/78878523/c6c03e66-554e-42db-a435-e5e909bb9857)

### Distribuição Geográfica

Há uma forte concentração de profissionais nas regiões Sudeste e Sul.

* **São Paulo (SP)** domina como o principal polo, com mais de 1200 profissionais na amostra.
* Minas Gerais (MG), Paraná (PR) e Rio de Janeiro (RJ) seguem com números significativos, mas bem inferiores a SP.

![Distribuição por UF](https://github.com/ICEI-PUC-Minas-PPL-CDIA/ppl-cd-pcd-sist-int-2025-1-grupo2-disparidade-salarial-2025-1/assets/78878523/1cf90782-fb39-475d-b70e-ac4b18bb3f7d)

# 4. Modelagem e Resultados

Para responder às perguntas de pesquisa, foram desenvolvidos, treinados e avaliados múltiplos modelos de Machine Learning. A abordagem principal foi tratar o problema como uma tarefa de **classificação**, prevendo a faixa salarial de um profissional.

## Abordagens de Modelagem

1.  **Classificação Binária:** O problema foi simplificado para prever se um profissional pertence a uma faixa de "Salário Baixo" ou "Salário Alto", utilizando um ponto de corte (ex: R$ 7.500). Isso permite uma análise mais clara dos fatores que levam a um salto de remuneração.
2.  **Classificação Multiclasse:** Uma abordagem mais granular, prevendo a qual das 6 faixas salariais agrupadas um profissional pertence.

## Modelos Implementados

| Modelo | Abordagem | Otimização | Performance (Acurácia Teste) |
| :--- | :--- | :--- | :--- |
| **Random Forest** | Binária e Multiclasse | `GridSearchCV` | ~82% (Binária) / ~53% (Multiclasse) |
| **LightGBM** | Binária | `RFECV` + `Optuna` | ~83% |
| **Rede Neural (RNA)** | Binária | `Ray Tune` | ~84% |

## Resultados dos Principais Modelos

### Modelo LightGBM (Classificação Binária)

Este modelo se destacou pela combinação de alta performance e interpretabilidade.

* **Métricas Principais:**
    * **Acurácia no Teste:** 83.35%
    * **ROC AUC:** 0.9234 (Excelente capacidade de discriminação)
* **Importância das Features:**
    * O modelo confirmou que **Tempo de Experiência (`P2_i`)**, **Cargo Atual (`P2_f_Cargo_Atual`)** e **Nível de Senioridade (`P2_g_Nivel`)** são os fatores mais importantes para determinar a faixa salarial.
    * Região, nível de ensino e faixa etária também contribuem, mas com menor peso.

![Importância das Features (LightGBM)](https://github.com/ICEI-PUC-Minas-PPL-CDIA/ppl-cd-pcd-sist-int-2025-1-grupo2-disparidade-salarial-2025-1/assets/78878523/48fd3daf-dc28-4a8f-bc89-9459b1945aee)

### Modelo Rede Neural (RNA v2 - Classificação Binária)

Este modelo explorou uma arquitetura mais complexa para capturar interações não lineares.

* **Métricas Principais:**
    * **Acurácia no Teste:** 84.52%
    * **ROC AUC:** 0.9272 (Ligeiramente superior ao LightGBM)
* **Arquitetura:** Utilizou camadas de **Embedding** para tratar features categóricas, permitindo que o modelo aprendesse representações ricas e contextuais para variáveis como cargo, região e senioridade.
* **Análise de Desempenho:** A matriz de confusão mostrou um desempenho muito equilibrado na previsão de ambas as classes ("Salário Alto" e "Salário Baixo"), com taxas de acerto (recall) de 83.4% e 86.2%, respectivamente.

![Matriz de Confusão (RNA)](https://github.com/ICEI-PUC-Minas-PPL-CDIA/ppl-cd-pcd-sist-int-2025-1-grupo2-disparidade-salarial-2025-1/assets/78878523/f91e740a-ee5d-4e1d-881e-c7785dad2b9a)

## Conclusão da Modelagem

Ambos os modelos avançados (LightGBM e RNA) alcançaram alta performance, validando que os fatores profissionais e demográficos presentes nos dados são fortemente preditivos da faixa salarial. A experiência, o nível hierárquico (senioridade) e o cargo específico são os pilares da remuneração, enquanto a formação e a localização atuam como fatores moduladores.

# 5. Como Contribuir e Executar o Projeto

Agradecemos o seu interesse em nosso projeto! Abaixo estão as diretrizes para executar a análise e contribuir.

## Estrutura do Repositório

* **/assets/**: Contém artefatos gerados, como imagens de gráficos e os datasets.
    * `/data/`: Armazena os datasets originais e processados.
    * `/results/`: Guarda os resultados da modelagem e as visualizações.
* **/docs/**: Documentação do projeto, incluindo o `report.md`.
* **/src/**: Contém todos os códigos-fonte.
    * `/code_data_cleanest/`: Scripts para limpeza e preparação dos dados.
    * `/analise_exploratorias_perguntas_orientadas_a_dados/`: Notebooks da Análise Exploratória de Dados (EDA).
    * `/modelos/`: Scripts e notebooks para a indução e treinamento dos modelos de Machine Learning.

## Como Executar o Projeto

### Pré-requisitos

* Python 3.8 ou superior
* Ambiente virtual (recomendado, ex: venv, conda)
* Bibliotecas listadas no arquivo `requirements.txt`.

### Instalação

1.  Clone o repositório:
    ```bash
    git clone [https://github.com/ICEI-PUC-Minas-PPL-CDIA/ppl-cd-pcd-sist-int-2025-1-grupo2-disparidade-salarial-2025-1.git](https://github.com/ICEI-PUC-Minas-PPL-CDIA/ppl-cd-pcd-sist-int-2025-1-grupo2-disparidade-salarial-2025-1.git)
    cd ppl-cd-pcd-sist-int-2025-1-grupo2-disparidade-salarial-2025-1
    ```

2.  Crie e ative um ambiente virtual:
    ```bash
    python -m venv venv
    source venv/bin/activate  # No Windows: venv\Scripts\activate
    ```

3.  Instale as dependências:
    ```bash
    pip install -r requirements.txt
    ```

### Executando os Notebooks

Você pode executar os notebooks Jupyter (`.ipynb`) localizados nos diretórios `/src/` usando o Jupyter Lab ou Jupyter Notebook.

1.  Inicie o Jupyter:
    ```bash
    jupyter lab
    ```
2.  Navegue até o diretório do notebook desejado e abra-o.
3.  Execute as células na ordem para replicar as análises.

## Como Contribuir

Estamos abertos a contribuições! Se você deseja colaborar, siga estes passos:

1.  **Fork** o repositório.
2.  Crie uma nova **branch** para sua feature ou correção (`git checkout -b minha-feature`).
3.  Faça suas alterações e realize o **commit** (`git commit -m 'Adiciona minha feature'`).
4.  Envie suas alterações para a sua branch (`git push origin minha-feature`).
5.  Abra um **Pull Request** no repositório original.
