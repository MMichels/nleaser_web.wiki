# Introdução Protótipo

 Protótipo possibilita gerenciar as bases de dados que realizou o upload, com fácil acesso para solicitar a extração de informações e visualizar as informações extraídas pelos algoritmos propostos.

 Totalmente focado em NLP, o usuário irá realizar o upload da sua base de dados textual, em um arquivo excel ou um arquivo de texto plano (txt), e o software irá disponibilizar, sob demanda, os resultados extraídos por algoritmos de WordCloud, extração de frequência de palavras, ngramas, relevância de palavras, extração de entidades, similaridade entre sentenças e similaridade entre palavras. 

 Todos esses processos serão transparentes ao usuário, que irá apenas interagir com uma interface simples e acessível, que irá contar com uma “tradução leiga” para cada um desses termos (uma frase que explique, de forma simples, a informação que é possível obter com esses algoritmos). 

 Esse software terá foco em usuários leigos em lógica de programação, estatística, inteligência artificial ou NLP, para pessoas de áreas como Marketing e análise e gestão de mercado.



## Arquitetura Protótipo 
<p>
Para o desenvolvimento do protótipo, foram utilizadas técnicas comunicação cliente – servidor com uma aplicação front-end, utilizando o Framework ReactJS e servidor NGinx, e uma aplicação back-end, API RestFul, utilizando o framework Flask, acesso ao banco de dados utilizando modelos ORM (Object Relational Mapping – Mapeamento Objeto Relacional), desenvolvimento multicamadas e arquitetura de micro serviços.

A arquitetura de micro serviços faz uso do RabbitMQ, na troca de mensagens entre a API e os micro serviços que estão em execução dentro de containers do Docker.
</p>
<a href="https://i.ibb.co/NSvj9Tr/arquitetura-nlaser.jpg" target="blank"><img src="https://i.ibb.co/NSvj9Tr/arquitetura-nlaser.jpg" align="left" height="320" width="580" ></a> 

<p>
Para a implementação dos métodos de NLP foi utilizado a linguagem Python juntamente com bibliotecas e algoritmos prontos e mantidos pela comunidade através do desenvolvimento open source.

A remoção de stopwords utiliza a lista de palavras comuns dos idiomas inglês e português disponibilizadas no pacote NLTK.
Para realizar a extração de NGrams foi utilizado a biblioteca Scikit-Learn , e suas funcionalidades de vetorização baseado em corrências(CountVectorizer) e de vetorização baseado nos valores do cálculo de TF-IDF.

Enquanto o CountVectorizer realiza a contagem das ocorrências de palavras do conjunto de dados, ou dos NGrams com N palavras, o TfidfVectorizer aplica o cálculo de TF-IDF sobre a esta contagem para obter a relevância de cada palavra na sentença, em seguida, para obter os valores absolutos de cada palavra ou NGram, é realizado um somatório de todas as frequências e dos valores de relevância em relação a todo o conjunto de dados.

A extração de wordcloud faz uso da biblioteca Wordcloud , internamente, essa biblioteca utiliza o Scikit-Learn para encontrar a frequência com que cada palavra aparece no conjunto de dados e definir seu tamanho e cor na imagem, em seguida é utilizado o algoritmo integral images para calcular a posição em que cada palavra será escrita.

Por fim, foram utilizados os modelos pré treinados do Spacy  para realizar a extração de entidades, nos idiomas inglês e português.
</p>
## Desenvolvimento do protótipo.

Uma vez que as funcionalidades e a arquitetura do software foram definidas, o desenvolvimento se iniciou com dois projetos de código em paralelo, sendo um o front-end, a página web, utilizando o framework ReactJS, e o outro a API, em linguagem Python e utilizando o framework Flask.

Essa abordagem de desenvolvimento foi adotada para que, a API atue de forma independente do front-end utilizado, permitindo que futuramente outros projetos façam uso dos métodos disponibilizados pela API ou então, que ela se torne um produto independente.

## Desenvolvimento da API

<p>
Para o desenvolvimento da API foi utilizando o framework Flask, que disponibiliza uma série de recursos para o desenvolvimento de aplicações web. Os dados da aplicação são armazenados em um banco de dados não relacional MongoDB, e por meio do framework Mongo Engine é possível utilizar acesso ao banco de dados no modelo de ORM, o que possibilita que os modelos de dados sejam definidos como classes Python, no código da API, e diminui a necessidade de elaborar e manter as queries para as rotinas de armazenamento, leitura e alteração dos dados no banco.

A API conta com cadastro e login dos usuários utilizando JWT Token, cada usuário recebe também uma chave única de criptografia, que é utilizada junto com a chave primária da API para realizar a criptografia das sentenças de texto, para armazenamento no banco de dados.

Visando a escalabilidade da ferramenta, os algoritmos de processamento dos dados foram desenvolvidos dentro de micro serviços independentes, um para o armazenamento de sentenças, um para gerar wordclouds, um para extrair NGrams e um para a extração de NER.

</p>

<p>
A API se comunica com o micro serviços através de registros de tarefas no banco de dados e troca de mensagens utilizando o software RabbitMQ, um message broker, que disponibiliza uma forma de comunicação entre serviços utilizando uma fila de mensagens.

 De maneira simplificada, a API cria uma tarefa, que pode ser, pré-processar e salvar uma sentença, gerar um wordcloud, extrair NGrams ou extrair os dados de NER, e envia o ID dessa tarefa para a fila da tarefa, que é gerenciada pelo RabbitMQ.

Cada um dos micros serviços está constantemente “ouvindo” sua respectiva fila no RabbitMQ e aguardando por tarefas, isso também permite que tantos micros serviços quantos forem necessários, desde que existam recursos de hardware suficiente, sejam iniciados para cada tarefa, por exemplo, de acordo com a carga de trabalho da aplicação, podem ser disponibilizados 5 micros serviços para realizar o pré-processamento das sentenças, ou então 3 micros serviços para extração de NGrams, e etc...

Quando o micro – serviço recebe uma tarefa para ser processada, ele irá recuperar os parâmetros para execução da tarefa do banco de dados, e durante o processamento da tarefa ele irá atualizar o progresso e o status da tarefa no BD, assim, a API pode acompanhar o status, progresso e erros de cada tarefa, e retornar essas informações ao usuário.
</p>


### Detalhes do serviço de armazenamento das sentenças

<a href="https://raw.githubusercontent.com/MMichels/nleaser_web/master/public/images/diagramas/Diagrama%20Upload%20Arquivo.png" target="@blank"><img src="https://raw.githubusercontent.com/MMichels/nleaser_web/master/public/images/diagramas/Diagrama%20Upload%20Arquivo.png" align="left" height="250" width="290" ></a>

Toda vez que o usuário envia um arquivo para a API, a mesma irá realizar a leitura do arquivo, e das sentenças desse arquivo, de acordo com os parâmetros enviados pelo usuário.

Em seguida, as informações do arquivo são armazenadas no banco de dados, com seu nome, idioma, coluna dos dados, o formato e uma referência para as informações do usuário que realizou o upload.

A partir disso, é gerado uma “tarefa de importação de arquivo”, contendo a referência para as informações do arquivo, e o total de sentenças.
Então, para cada sentença do arquivo, é gerada uma “tarefa de importação de sentença”, que contem, o texto criptografado, a referência para a tarefa de importação de arquivo e a referência para as informações do arquivo, e o ID de cada uma dessas tarefas é enviada para a fila de importação de arquivos no RabbitMQ.

Do outro lado da linha, o micro serviço de importação de sentenças estará aguardando por mensagens na fila do RabbitMQ, e a cada nova mensagem ele irá recuperar as informações da tarefa no BD.

Utilizando as referências para o arquivo e para o usuário dono daquele arquivo, a chave de criptografia é recuperada, o texto é decriptografado e utilizando regras de expressão regular e a biblioteca NLTK (Natural Language Tool Kit), passa por um pré-processamento que irá colocar todas as letras em minúsculo, remove números e remove acentos e pontuação.

Após o pré-processamento, o texto original, e o texto processado, ambos criptografados, juntamente com a referência para as informações do arquivo, são armazenados no banco de dados.

<a href="https://raw.githubusercontent.com/MMichels/nleaser_web/master/public/images/diagramas/NLEaser%20Models%20Upload%20Arquivo.png" target="@blank"><img src="https://raw.githubusercontent.com/MMichels/nleaser_web/master/public/images/diagramas/NLEaser%20Models%20Upload%20Arquivo.png" align="left" height="250" width="300" ></a>


<br> <br> <br> <br> <br> <br> <br> <br> <br> <br> 

### Detalhes do serviço utilizado para gerar wordclouds

<a href="https://github.com/MMichels/nleaser_web/blob/master/public/images/diagramas/Diagrama%20Gerar%20WordCloud.png?raw=true" target="@blank" align="left" ><img src="https://github.com/MMichels/nleaser_web/blob/master/public/images/diagramas/Diagrama%20Gerar%20WordCloud.png?raw=true" align="left" height="250" width="270" ></a>

Toda vez que esse micro serviço recebe uma tarefa, ele irá recuperar e descriptografar as sentenças pré-processadas do banco de dados e, utilizado a biblioteca WordCloud, a imagem do wordcloud é gerada, utilizando as stopwords do idioma, disponibilizadas pela biblioteca NLTK, os bytes da imagem são convertidos para o padrão Base64, criptografados e armazenados no banco de dados, juntamente com a referência para o arquivo de origem das sentenças.

<br> <br> <br> <br> <br> <br> 

<a href="https://github.com/MMichels/nleaser_web/blob/master/public/images/diagramas/NLEaser%20Models%20Wordcloud.png?raw=true" target="@blank" align="left"><img src="https://github.com/MMichels/nleaser_web/blob/master/public/images/diagramas/NLEaser%20Models%20Wordcloud.png?raw=true" align="left" height="250" width="280" ></a>

<br> <br> <br> <br> <br> <br> <br> <br> <br> <br> 

### Detalhes do serviço utilizado para extrair NGrams.

<a href="https://github.com/MMichels/nleaser_web/blob/master/public/images/diagramas/Diagrama%20Extrair%20NGrams.png?raw=true" target="@blank" align="left"><img src="https://github.com/MMichels/nleaser_web/blob/master/public/images/diagramas/Diagrama%20Extrair%20NGrams.png?raw=true" align="left" height="250" width="280" ></a>

O micro serviço recebe o ID de uma tarefa através do RabbitMQ, e recupera e decriptografa as sentenças pré processadas daquele arquivo, e na sequência, utilizando os algoritmos de vetorização e TF-IDF da biblioteca Scikit-Learn realiza a contagem de palavras, foram definidos como padrão que o algoritmo só irá considerar palavras que apareçam pelo menos 5 vezes em todo o conjunto de dados, e que não estejam em mais de 80% dos documentos, também foi definido que o máximo de NGrams considerados será 10000.

Uma vez que os NGrams forem extraídos, juntamente com seu número de ocorrências e valor de relevância a partir do cálculo de TF-IDF, essas informações são salvas no banco de dados, juntamente com a referência para o arquivo que originou essas informações, dessa vez os dados não passam por criptografia antes de serem armazenados, para que seja possível realizar a paginação e ordenação dos dados utilizando os recursos do banco de dados.

<br> 

<a href="https://github.com/MMichels/nleaser_web/blob/master/public/images/diagramas/NLEaser%20Models%20NGrams.png?raw=true" target="@blank" align="left"><img src="https://github.com/MMichels/nleaser_web/blob/master/public/images/diagramas/NLEaser%20Models%20NGrams.png?raw=true" align="left" height="250" width="300" ></a>

<br> <br> <br> <br> <br> <br> <br> <br> <br> 

### Detalhes do serviço utilizado para extração de NER.

<a href="https://github.com/MMichels/nleaser_web/blob/master/public/images/diagramas/Diagrama%20Extrair%20NER.png?raw=true" target="@blank" align="left"><img src="https://github.com/MMichels/nleaser_web/blob/master/public/images/diagramas/Diagrama%20Extrair%20NER.png?raw=true" align="left" height="250" width="300" ></a>

Por fim, a cada nova tarefa de extração de entidades, o micro serviço recupera e decriptografa as sentenças pré-processadas do arquivo armazenadas no banco de dados.

Em seguida, cada sentença é submetida a um modelo de inteligência artificial pré-treinado, disponibilizado pela biblioteca Spacy. E as informações sobre cada entidade encontrada é armazenada.

Após todas as sentenças serem submetidas a extração de entidades, as entidades passam por uma contagem, para identificar o número de ocorrências e por fim, o texto da entidade, o tipo da entidade e a quantidade de ocorrências são armazenadas no banco de dados, novamente sem criptografia, para permitir a paginação e ordenação dos dados.

<br> <br> 

<a href="https://github.com/MMichels/nleaser_web/blob/master/public/images/diagramas/NLEaser%20Models%20NER.png?raw=true" target="@blank" align="left"><img src="https://github.com/MMichels/nleaser_web/blob/master/public/images/diagramas/NLEaser%20Models%20NER.png?raw=true" align="left" height="250" width="300" ></a>


<br> <br> <br> <br> <br> <br> <br> <br> <br> <br> 

## Desenvolvimento da página web

A página web foi desenvolvida utilizando o framework ReactJS, para o desenvolvimento do protótipo optamos por utilizar a linguagem Typescript, para manter a consistência dos tipos dos dados trocados entre a página web e a API.

Antes de iniciar a codificação da aplicação, foram desenvolvidos e submetidos a aprovação de voluntários 3 wireframes.

Uma vez que o design da página web foi definido, iniciou-se a codificação, começando com a home page, seguindo para as telas de cadastro e login, dashboard com os arquivos do usuário, modal de upload de arquivos, dashboard com os métodos de NLP e por fim, a modal para cada um dos métodos de NLP.

### A home page

A página inicial da aplicação foi desenvolvida com o objetivo de fornecer aos usuários uma introdução rápida e clara sobre a ferramenta e suas funcionalidades.

Conforme o usuário navega pela página, mais informações sobre cada uma das funcionalidades disponibilizadas são exibidas, de forma que o usuário seja gradualmente apresentado a cada uma delas.

### Cadastro e login
Para o cadastro dos usuários é exigido apenas nome, e-mail e uma senha, essas informações são então enviadas para a API, utilizando a biblioteca Axios para realizar as requisições HTTPs, e as informações do usuário são armazenadas no banco de dados, juntamente com sua chave única, e aleatória, de criptografia.

Em seguida, o usuário pode realizar o login, informando o e-mail e a senha utilizada no cadastro, o front-end envia essas informações através de uma requisição post para a API, se o email e senha conferirem com as informações do banco de dados, um token de acesso é retornado pela API, e esse token é armazenado no front-end para ser utilizado em todas as demais requisições.

### Dashboard de arquivos

Assim que o usuário realiza o login com sucesso, ele é direcionado para o dashboard dos arquivos de dados.

No primeiro acesso, a lista de arquivos estará vazia e apenas o botão para enviar um novo arquivo com dados de texto.

Após o usuário adicionar um arquivo, a API irá salvar as informações do arquivo no banco de dados e ele será enviado para a fila de pré-processamento, ou seja, o micro serviço de pré-processamento irá receber as sentenças do arquivo e realizar os procedimentos descritos na sessão X.XX.

É possível acompanhar o progresso da tarefa de pré-processamento do arquivo no dashboard de arquivos.

O usuário pode enviar tantos arquivos quanto achar necessário, cada novo arquivo enviado é adicionado na fila de processamento e processado pelo micro serviço de maneira totalmente independente.

Assim que o processamento do arquivo for concluído, é liberado ao usuário o acesso a tela que contém o dashboard para acessar os métodos de NLP.

### Modal para adicionar arquivos

O formulário para o envio de arquivos a plataforma fica dentro de uma Modal, uma tela sobreposta ao restante da interface gráfica.

Neste formulário o usuário precisa encontrar o arquivo que deseja enviar, selecionar qual é o formato do arquivo, dentre as opções arquivo de texto (.txt), planilha do excel (.xlsx) ou arquivo com valores separados por vírgula (.csv).

No caso de planilhas do excel, ou arquivos csv, é necessário informar qual a coluna do arquivo que contém os dados de texto que o usuário deseja analisar, e no arquivo csv também é necessário informar qual o caractere utilizado para a separação das colunas (normalmente virgula ou ponto e vírgula).

Por fim, é necessário informar o idioma dos textos do arquivo, o idioma é muito importante no processo de remoção de stopwords, e ao clicar no botão “Enviar” o arquivo é enviado para a API através de uma requisição POST, as informações sobre o arquivo são validadas (formato, coluna de texto, caractere de separação), se tudo estiver correto, o arquivo é enviado para a fila de processamento, caso contrário, o usuário é notificado de o que precisa ser corrigido.

### Dashboard dos métodos de NLP

Após o arquivo ser processado com sucesso, o usuário pode acessar o dashboard com os métodos de NLP clicando em cima do card do arquivo.

Nessa tela o usuário tem acesso a extração de NGrams, extração de NER e visualização de WordCloud, nenhum processamento é realizado sem que o usuário realize a solicitação.

### Modals dos métodos de NLP.

Ao clicar em qualquer um dos métodos de NLP, é exibido uma modal com uma pequena descrição sobre aquele método de NLP e as informações que compõe seu resultado, juntamente com um botão para solicitar o processamento (o nome do botão varia em cada um dos métodos), e, caso exista algum resultado de processamento, um botão para excluir.

Quando o usuário solicita o processamento de um dos métodos de NLP no seu conjunto de dados, essa requisição de processamento é adicionada na fila, até que o respectivo micro serviço inicie o processamento e até que ele seja concluído, o usuário pode acompanhar a situação e o progresso da solicitação na modal do método solicitado.

O resultado da extração de wordcloud é uma imagem contendo o wordcloud gerado a partir dos dados de texto contidos no arquivo, enquanto que, os resultados da extração de NGrams ou de NER são tabelas; 
As informações extraídas com NGrams são:
* NGram: as palavras que compõem o NGrama.
* Ocorrências: Quantidade de vezes em que esse NGram ocorreu em todo o conjunto de dados.
* Relevância: O índice de relevância do Ngram extraído a partir das estatísticas de TF-IDF.

As informações extraídas com NER são:
* NER: as palavras que compões a entidade em questão.
* Ocorrências: total de vezes em que essa entidade (o mesmo texto e tipo) ocorreu em todo o conjunto de dados.
* Tipo: O tipo da entidade, por exemplo, se é um nome, um local, uma organização, etc.


