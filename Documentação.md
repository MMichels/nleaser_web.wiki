# Introdução Protótipo

 Protótipo possibilita gerenciar as bases de dados que realizou o upload, com fácil acesso para solicitar a extração de informações e visualizar as informações extraídas pelos algoritmos propostos.

 Totalmente focado em NLP, o usuário irá realizar o upload da sua base de dados textual, em um arquivo excel ou um arquivo de texto plano (txt), e o software irá disponibilizar, sob demanda, os resultados extraídos por algoritmos de WordCloud, extração de frequência de palavras, ngramas, relevância de palavras, extração de entidades, similaridade entre sentenças e similaridade entre palavras. 

 Todos esses processos serão transparentes ao usuário, que irá apenas interagir com uma interface simples e acessível, que irá contar com uma “tradução leiga” para cada um desses termos (uma frase que explique, de forma simples, a informação que é possível obter com esses algoritmos). 

 Esse software terá foco em usuários leigos em lógica de programação, estatística, inteligência artificial ou NLP, para pessoas de áreas como Marketing e análise e gestão de mercado.



## Arquitetura Protótipo 

Para o desenvolvimento do protótipo, foram utilizadas técnicas comunicação cliente – servidor com uma aplicação front-end, utilizando o Framework ReactJS e servidor NGinx, e uma aplicação back-end, API RestFul, utilizando o framework Flask, acesso ao banco de dados utilizando modelos ORM (Object Relational Mapping – Mapeamento Objeto Relacional), desenvolvimento multicamadas e arquitetura de micro serviços.

A arquitetura de micro serviços faz uso do RabbitMQ, na troca de mensagens entre a API e os micro serviços que estão em execução dentro de containers do Docker.

![](https://ibb.co/M6vVcBf)

Para a implementação dos métodos de NLP foi utilizado a linguagem Python juntamente com bibliotecas e algoritmos prontos e mantidos pela comunidade através do desenvolvimento open source.

A remoção de stopwords utiliza a lista de palavras comuns dos idiomas inglês e português disponibilizadas no pacote NLTK.
Para realizar a extração de NGrams foi utilizado a biblioteca Scikit-Learn , e suas funcionalidades de vetorização baseado em corrências(CountVectorizer) e de vetorização baseado nos valores do cálculo de TF-IDF.

Enquanto o CountVectorizer realiza a contagem das ocorrências de palavras do conjunto de dados, ou dos NGrams com N palavras, o TfidfVectorizer aplica o cálculo de TF-IDF sobre a esta contagem para obter a relevância de cada palavra na sentença, em seguida, para obter os valores absolutos de cada palavra ou NGram, é realizado um somatório de todas as frequências e dos valores de relevância em relação a todo o conjunto de dados.

A extração de wordcloud faz uso da biblioteca Wordcloud , internamente, essa biblioteca utiliza o Scikit-Learn para encontrar a frequência com que cada palavra aparece no conjunto de dados e definir seu tamanho e cor na imagem, em seguida é utilizado o algoritmo integral images para calcular a posição em que cada palavra será escrita.

Por fim, foram utilizados os modelos pré treinados do Spacy  para realizar a extração de entidades, nos idiomas inglês e português.

