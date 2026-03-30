#     **🏠 Previsão de Preços de Imóveis**


###     **Análise e Modelagem Preditiva com Machine Learning em Bases da Suíça 🇨🇭 e Califórnia 🇺🇸**

Este projeto foi desenvolvido para a disciplina de **Inteligência Computacional**, com o objetivo de aplicar técnicas de **análise de dados, pré-processamento e aprendizado de máquina supervisionado** para prever preços de imóveis a partir de variáveis estruturadas.

A proposta do trabalho não era apenas treinar um modelo, mas sim conduzir um pipeline completo de Data Science, incluindo:



* entendimento e tipagem das variáveis;
* limpeza e transformação dos dados;
* análise exploratória;
* comparação entre modelos de regressão;
* validação cruzada;
* interpretação crítica dos resultados.

📌 **Os gráficos, mapas e visualizações citados ao longo deste projeto podem ser consultados no PDF <code>INTELICOMP</code>, disponível neste repositório**. Esse material complementa a análise com a parte visual apresentada em sala.

📌 Este projeto foi desenvolvido com finalidade acadêmica, mas estruturado com foco em **boas práticas de análise de dados e machine learning aplicadas a problemas reais**.


---


#     **🎯 Objetivo do Projeto**

O objetivo principal foi construir modelos capazes de **estimar o preço de imóveis** com base em características como:

* localização;
* tamanho do imóvel;
* número de cômodos;
* idade da propriedade;
* proximidade com regiões valorizadas;
* e outros atributos relevantes presentes em cada base.

Além da previsão em si, o projeto também buscou responder perguntas exploratórias sobre os dados e entender **quais fatores mais influenciam o valor de um imóvel** em mercados distintos.


---


#     **🧠 Estrutura Analítica do Trabalho**

O projeto foi conduzido em quatro grandes etapas:



1. **Pré-processamento e tratamento dos dados**
2. **Análise Exploratória de Dados (EDA)**
3. **Treinamento e comparação de modelos de regressão**
4. **Validação cruzada e interpretação dos resultados**

Essa abordagem foi aplicada separadamente em dois datasets distintos, permitindo comparar como diferentes mercados imobiliários exigem decisões diferentes de modelagem.


---


#     **🛠️ Tecnologias Utilizadas**


* **Python 3**
* **Pandas** e **NumPy** → manipulação e tratamento de dados
* **Scikit-learn** → pré-processamento, modelagem e validação
* **Matplotlib** e **Seaborn** → visualização de dados
* **SciPy** → apoio estatístico

---


#     **📂 Estrutura do Repositório**

    ├── California.ipynb
    ├── INTELICOMP.pdf
    ├── Suiça.ipynb
    └── README.md


#     **📊 Bases de Dados Utilizadas**


##     **1) Mercado Imobiliário da Califórnia 🇺🇸**


Base voltada para blocos residenciais da Califórnia, com foco em atributos socioeconômicos e geográficos, como renda mediana, número de quartos, população e proximidade com o oceano.


##     **2) Mercado Imobiliário da Suíça 🇨🇭**

Base voltada para imóveis residenciais na Suíça, com atributos mais diretamente ligados às características da propriedade, como tipo do imóvel, área útil, ano de construção, localização e tamanho.


---


#     **🔍 Metodologia Geral**

Embora ambas as bases tenham o mesmo objetivo final — **prever preços** — elas exigiram abordagens diferentes de tratamento e modelagem.


##     **Tipos de variáveis**

Ao longo do projeto, as colunas foram analisadas de acordo com seu papel estatístico e computacional, incluindo variáveis:


* **nominais** (ex.: tipo do imóvel, região, proximidade do oceano);
* **ordinais** (ex.: categorias de tamanho como Small, Medium, Large);
* **de razão** (ex.: preço, número de quartos, área útil, renda);
* **intervalares**, quando aplicável.

Essa classificação foi importante para definir corretamente **imputação, encoding e normalização**.


---


#     **🇺🇸 Dataset 1 — Califórnia**


##     **📌 Contexto da base**

A base da Califórnia se destacou por representar **blocos habitacionais** e não imóveis individuais. Isso é importante porque alguns valores médios ficam naturalmente mais elevados, já que representam regiões ou agrupamentos residenciais, e não apenas uma casa ou apartamento isolado.

Além disso, a valorização imobiliária nessa base mostrou forte relação com:


* proximidade do oceano;
* proximidade da baía;
* renda média da região;
* densidade e estrutura habitacional.

📌 **Os mapas e gráficos dessa análise podem ser visualizados no PDF <code>INTELICOMP</code>.**


---


##     **🧹 Pré-processamento — Califórnia**


###     **Tratamento de valores ausentes**

A única variável com valores faltantes era **<code>total_bedrooms</code>**, com **207 registros nulos**.

A imputação foi feita utilizando a **mediana**, porque:


* a base apresentava presença de **outliers**;
* a mediana é mais robusta que a média em distribuições assimétricas;
* a diferença entre média e mediana não era suficientemente relevante para justificar outra estratégia.

###     **One-Hot Encoding**

A coluna **<code>ocean_proximity</code>** era categórica e descrevia a posição geográfica do bloco com rótulos como:


* `NEAR OCEAN`
* `NEAR BAY`
* `INLAND`
* entre outros

Essa coluna foi transformada via **One-Hot Encoding**, gerando colunas binárias (0 e 1), permitindo que os algoritmos utilizassem a informação geográfica sem perda semântica.


###     **Normalização**

Foi aplicado **StandardScaler** nas variáveis numéricas, com o objetivo de colocar todas na mesma escala.

Isso foi importante porque algumas features tinham magnitudes muito diferentes, como por exemplo:


* `total_rooms`
* `population`
* `median_income`

Sem escalonamento, o modelo poderia acabar atribuindo mais importância a uma variável apenas porque seus números são maiores, e não porque ela é mais relevante.

⚠️ O escalonamento foi aplicado **após a separação entre treino e teste**, evitando **data leakage**.


---


##     **📈 Análise Exploratória — Califórnia**

A análise exploratória foi conduzida com foco nas perguntas do roteiro e também na compreensão do comportamento do mercado.


###     **Preço médio dos imóveis**

A média dos preços observada foi de aproximadamente **US$ 206.800**.

A distribuição mostrou um comportamento interessante:


* a maior concentração de blocos começa a aparecer em torno de **US$ 100 mil**;
* conforme o preço sobe, a frequência tende a cair;
* porém, acima de **US$ 500 mil**, há um novo crescimento relevante, associado a regiões de alto padrão.

Esse comportamento sugere a presença de **mercados locais muito distintos dentro da mesma base**, algo coerente com áreas valorizadas como:


* regiões costeiras;
* áreas próximas à baía;
* polos tecnológicos e econômicos.

###     **Distribuição geográfica e tipos de localização**


A coluna `ocean_proximity` ajudou a mostrar como a geografia afeta fortemente o preço.

Na análise visual, foi possível observar que categorias como:


* **<code>&lt;1H OCEAN</code></strong>
* <strong><code>NEAR OCEAN</code></strong>
* <strong><code>NEAR BAY</code></strong>

tendem a apresentar relação positiva com o valor dos imóveis, enquanto áreas mais internas (<code>INLAND</code>) costumam apresentar menor valorização média.


###     **Quartos, cômodos e estrutura**

A base não continha uma coluna específica de **banheiros**, mas continha:


* **número de quartos**
* **número total de cômodos**

Mesmo havendo certa redundância entre essas variáveis, optou-se por mantê-las, pois elas poderiam capturar padrões distintos de valorização.

A análise mostrou que a estrutura interna da propriedade contribui para o preço, mas **não de forma isolada**: localização e renda da região tiveram impacto ainda mais forte.


---


##     **🤖 Modelagem — Califórnia**

Dois modelos foram comparados:


###     **1. Regressão Linear**

Utilizada como **baseline**, servindo como referência simples para medir o quanto um modelo mais sofisticado realmente agregaria.


###     **2. Random Forest Regressor**

Escolhido por sua capacidade de capturar:


* relações não-lineares;
* interações complexas entre variáveis;
* padrões geográficos difíceis de representar com um modelo linear.

---


##     **📉 Diagnóstico de Overfitting — Califórnia**


Um dos pontos mais importantes do projeto foi perceber que **boa performance inicial não significa necessariamente um modelo confiável**.

Na primeira avaliação, utilizando uma única divisão treino/teste, o **Random Forest** apresentou desempenho muito superior ao da Regressão Linear:



* **MAE** menor
* **RMSE** menor
* **R²** mais alto

###     **Resultados no conjunto de teste**


**Regressão Linear**


* MAE ≈ **US$ 51 mil**
* RMSE ≈ **US$ 70 mil**
* R² ≈ **0,61**

**Random Forest**


* MAE ≈ **US$ 32 mil**
* RMSE ≈ **US$ 49 mil**
* R² ≈ **0,81**

À primeira vista, isso sugeria que o Random Forest era claramente superior.

No entanto, ao aprofundar a análise, ficou evidente que o modelo estava sofrendo de **overfitting**.


###     **O que indicou isso?**

O erro no treino era muito menor do que no teste, mostrando que o modelo estava se ajustando excessivamente aos dados vistos.


###     **Ação tomada**

Foi realizado controle de complexidade com ajuste de hiperparâmetros, especialmente:


* `max_depth = 16`

Esse ajuste reduziu o overfitting, mas o ponto decisivo veio na etapa seguinte: **validação cruzada**.


---


## 
    **🔁 Validação Cruzada — Califórnia**

Para verificar se o modelo realmente generalizava bem, foi aplicada **K-Fold Cross Validation (K=5)**.

Esse método é mais robusto do que uma única divisão treino/teste, pois:


* divide os dados em 5 partes;
* treina e testa o modelo 5 vezes;
* utiliza todas as observações como teste pelo menos uma vez.

###     **Resultado importante**


Na validação cruzada, o comportamento se inverteu:


###     **Regressão Linear (média)**


* **R² ≈ 0,56**
* **MAE ≈ US$ 54 mil**
* **RMSE ≈ US$ 73 mil**

###     **Random Forest (média)**

* **R² ≈ 0,50**
* **MAE ≈ US$ 55 mil**
* **RMSE ≈ US$ 77 mil**

##     **✅ Conclusão técnica — Califórnia**


Embora o Random Forest tenha parecido muito superior no teste inicial, a validação cruzada mostrou que a **Regressão Linear foi mais estável e confiável**.


    Em outras palavras: o Random Forest performou melhor em uma divisão específica, mas a Regressão Linear demonstrou **melhor capacidade de generalização**.

Esse foi um dos aprendizados mais importantes do projeto: \
 **um modelo mais complexo nem sempre é a melhor escolha**.


---


#     **🇨🇭 Dataset 2 — Suíça**


##     **📌 Contexto da base**

A base da Suíça apresentou um cenário bastante diferente:


* menos observações;
* maior diversidade de localidades;
* forte dispersão nos preços;
* dados mais centrados nas características individuais do imóvel.

📌 **As distribuições, gráficos de correlação e comparações visuais dessa etapa também podem ser consultadas no PDF <code>INTELICOMP</code>.**


---


##     **🧹 Pré-processamento — Suíça**


###     **Remoção de linhas inválidas**

Foram removidas todas as linhas em que a coluna **<code>Price</code>** estava:


* nula
* ou igual a zero

Esses registros não contribuíam para o objetivo do projeto e poderiam comprometer tanto a análise quanto o treinamento.

Ao todo, foram removidas **97 linhas**, correspondendo a aproximadamente **9,97% da base**.


###     **Remoção de colunas**

Também foram removidas duas colunas:


* **<code>Id</code></strong>
* <strong><code>PostalCode</code></strong>

A justificativa foi simples:


* `Id` não possuía valor analítico;
* `PostalCode`, naquele contexto, não agregava tanto quanto variáveis geográficas mais úteis, como localização agrupada, latitude ou longitude.

###     **Conversão de ano em idade do imóvel**


A base continha a variável **<code>YearBuilt</code>**, mas para fins de interpretação e modelagem, foi mais útil transformá-la em:


* **<code>PropertyAge</code></strong>

Isso tornou a feature mais intuitiva e potencialmente mais explicativa para o modelo.


---


##     **🏗️ Engenharia de Features — Suíça**

Esse foi o principal diferencial técnico da base suíça.


###     **Problema encontrado**

A coluna **<code>Locality</code>** continha **centenas de cidades diferentes**.

Quando o One-Hot Encoding foi testado diretamente nessa variável, a base chegou a ultrapassar **800 colunas**, o que:


* aumentava demais a dimensionalidade;
* dificultava o treinamento;
* elevava o risco de ruído e perda de generalização.

###     **Solução adotada**


As localidades foram agrupadas manualmente em **cinco grandes regiões geográficas**:


* **North**
* **South**
* **East**
* **West**
* **Center**

Esse agrupamento foi estruturado em um arquivo auxiliar `.csv` e integrado à base principal por meio de **merge**.


###     **Impacto da decisão**

Essa transformação:


* reduziu drasticamente a complexidade;
* tornou a informação geográfica mais utilizável;
* aumentou a interpretabilidade da base.

    Essa foi, provavelmente, a decisão de feature engineering mais importante de todo o projeto.


---


##     **🔄 Imputação e Encoding — Suíça**


###     **Imputação**


As variáveis:


* `LotSize`
* `LivingSpace`
* `NumberRooms`
* `YearBuilt`

foram tratadas com **imputação por mediana**, pois a base era relativamente pequena e continha presença de outliers.


###     **Encoding aplicado**

Foram utilizadas três estratégias diferentes:


* **One-Hot Encoding** em:
    * `Region`
    * `HouseType`
* **Ordinal Encoding** em:
    * `Size`

A coluna `Size`, originalmente categorizada como:


* Small
* Medium
* Large

foi convertida para:


* Small → **1**
* Medium → **2**
* Large → **3**

Essa escolha fez sentido porque havia uma ordem natural entre as categorias.


###     **Normalização**

Assim como na Califórnia, foi aplicado **StandardScaler** às variáveis numéricas.


---


##     **📈 Análise Exploratória — Suíça**

A análise geral permitiu observar padrões importantes do mercado suíço.


###     **Preço médio**

O preço médio dos imóveis foi de aproximadamente:

**CHF 2.331.193,90**

Esse valor já indica, por si só, um mercado com alto nível de valorização.


###     **Tipos de imóveis**

A base mostrou predominância de imóveis residenciais tradicionais, especialmente:


* `SINGLE_HOUSE`
* `BIFAMILIAR_HOUSE`
* `ROW_HOUSE`

###     **Distribuição por região**


Após o agrupamento geográfico, foi possível observar concentração maior de registros em regiões como:


* **West**
* **Center**
* **North**

Isso também ajudou a entender como a localização influencia o comportamento dos preços.


###     **Relação entre preço e atributos**

A análise mostrou correlações relevantes entre o preço e variáveis como:


* área útil;
* número de cômodos;
* idade da propriedade;
* região geográfica.

Esses padrões ficaram mais claros nos gráficos e correlações presentes no PDF `INTELICOMP`.


---


##     **🤖 Modelagem — Suíça**

Dois modelos foram comparados:


###     **1. Regressão Linear**

Utilizada com foco em simplicidade e interpretabilidade, treinada com as features de maior correlação.


###     **2. Random Forest Regressor**

Treinado com todas as variáveis disponíveis, buscando capturar relações mais complexas e não-lineares.


---


##     **🔄 Transformação Logarítmica do Alvo**

A variável **<code>Price</code>** apresentava grande amplitude, indo de imóveis relativamente acessíveis até propriedades de altíssimo valor.

Para lidar com isso, foi aplicada uma **transformação logarítmica** na variável alvo:


    log⁡(1+Price)\log(1 + Price)log(1+Price)

Essa transformação foi importante para:


* reduzir a assimetria da distribuição;
* estabilizar a variância;
* reduzir o impacto de imóveis extremamente caros;
* facilitar o aprendizado dos modelos.

---


##     **🏆 Resultados — Suíça**


O **Random Forest** foi o modelo com melhor desempenho final na base suíça.


###     **Métricas principais**


* **R² ≈ 0,55**
* **MAE ≈ CHF 826 mil**

###     **Interpretação**


O modelo apresentou desempenho razoável, especialmente considerando:


* o tamanho reduzido da base;
* a alta dispersão dos preços;
* a complexidade geográfica dos dados.

Ele foi mais eficaz na previsão de imóveis dentro de faixas mais comuns de preço, mas apresentou maior dificuldade em propriedades de luxo extremo — algo esperado diante da forte presença de outliers nesse mercado.


---


##     **🔁 Validação Cruzada — Suíça**

Também foi aplicada **validação cruzada K-Fold (K=5)** para testar a robustez dos modelos.

Essa etapa foi importante para verificar se o desempenho observado não dependia apenas de uma divisão específica dos dados.

De forma geral, os resultados mostraram que o modelo final possui **capacidade razoável de generalização**, embora ainda limitado pelas características e volume da base.


---


#     **📏 Métricas Utilizadas**

Ao longo do projeto, três métricas principais foram utilizadas para avaliar os modelos:


##     **R² (Coeficiente de Determinação)**

Indica quanto da variação do preço o modelo consegue explicar.


    Quanto maior, melhor.


##     **MAE (Erro Médio Absoluto)**

Mostra, em média, quanto o modelo erra em unidades reais da moeda do problema.


    Quanto menor, melhor.


##     **RMSE (Raiz do Erro Quadrático Médio)**

Semelhante ao MAE, mas penaliza mais fortemente erros grandes.


    Quanto menor, melhor.

Essas três métricas, em conjunto, permitiram avaliar não apenas **precisão**, mas também **estabilidade e robustez**.


---


#     **📌 Principais Aprendizados**

Este projeto deixou alguns aprendizados muito claros:


* **pré-processamento importa tanto quanto modelagem**;
* **feature engineering bem feita pode mudar completamente o desempenho**;
* **um modelo mais complexo não é automaticamente melhor**;
* **validação cruzada é essencial para evitar conclusões enganosas**;
* **localização é um dos fatores mais importantes na precificação imobiliária**.

---


#     **🚀 Possíveis Melhorias Futuras**


Como continuidade do projeto, algumas melhorias interessantes seriam:



* realizar **seleção automática de features**;
* implementar métodos mais robustos de **detecção e tratamento de outliers**;
* transformar o modelo em uma **API ou aplicação web simples**;

---
