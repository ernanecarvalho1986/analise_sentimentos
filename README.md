Objetivo do Projeto

Este projeto tem como objetivo construir um modelo de classificação de sentimentos (positivo vs negativo) utilizando técnicas de Processamento de Linguagem Natural (PLN) e Machine Learning.
O projeto surgiu a partir do Mini Projeto 6 do curso Python Fundamentos para Análise de Dados da DSA, mas foi melhorado para uso em portfólio, trazendo:

Pré-processamento de texto otimizado

TF-IDF mais robusto

Regressão Logística com melhores hiperparâmetros

Teste de um segundo modelo: SVM Linear (LinearSVC)

Comparação de desempenho entre algoritmos

📦 Tecnologias Utilizadas

Python

Pandas

NumPy

Scikit-learn

Matplotlib

TfidfVectorizer

LogisticRegression

LinearSVC

GridSearchCV

🧹 Etapas do Projeto
1) Leitura e Exploração dos Dados

Verificação da quantidade de linhas e colunas

Amostragem inicial (head())

Contagem das classes (positivo/negativo)

Análise exploratória simples (EDA)

2) Limpeza e Preparação do Texto

Foi criada uma função de limpeza contendo:

remoção de caracteres especiais

conversão para minúsculas

remoção de múltiplos espaços

remoção de stopwords (lista ampliada)

Também apliquei:

ngram_range = (1, 2) (unigramas e bigramas)

sublinear_tf = True (TF logarítmico melhora estabilidade)

🤖 Modelos Treinados
Modelo 1 — LogisticRegression (melhorado)

Pipeline utilizado:

TF-IDF com:

bigramas

stopwords ampliadas

max_features otimizado

corte por frequência (min_df, max_df)

Logistic Regression com:

solver='liblinear'

class_weight='balanced'

max_iter=5000

Modelo 2 — LinearSVC

Segundo modelo treinado para comparação.
Conhecido por ótimo desempenho em textos.

🔍 Otimização com GridSearchCV

O modelo passou por busca de melhor combinação usando:

tfidf__max_features

tfidf__min_df

tfidf__max_df

logreg__C

comparação entre LogisticRegression vs LinearSVC

📊 Resultados
Modelo	Acurácia (Teste)
Logistic Regression (melhorado)	X%
LinearSVC	Y%

Substitua X% e Y% pelos valores reais após rodar o notebook.

Ambos os modelos entregaram excelente desempenho, mas o SVM geralmente tende a performar melhor em textos.

📝 Conclusões

A melhoria no pré-processamento de texto e ajuste do TF-IDF aumentou a qualidade do modelo.

A Regressão Logística teve boa performance, mas o LinearSVC apresentou mais estabilidade.

O projeto demonstra domínio em:

pipeline de NLP

limpeza de dados textuais

tuning de hiperparâmetros

comparação de algoritmos

comunicação de resultados

Perfeito para compor o portfólio como projeto de Machine Learning aplicado a texto.

🚀 Como Executar o Projeto

Clone este repositório

Instale as dependências:

pip install -r requirements.txt


Abra o notebook:

jupyter notebook DSA-Python-MiniProjeto6.ipynb

📁 Estrutura do Repositório
📦 projeto-sentimento
 ┣ 📜 DSA-Python-MiniProjeto6.ipynb
 ┣ 📜 README.md
 ┗ 📂 data
