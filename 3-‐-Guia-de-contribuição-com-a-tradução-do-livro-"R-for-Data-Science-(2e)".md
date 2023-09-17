**EM CONSTRUÇÃO**

## Bases de dados

<img src="https://github.com/cienciadedatos/dados/raw/master/man/figures/dados-hex.png" align="right" width = "120px"/>

As bases de dados utilizadas no livro foram traduzidas no [pacote dados](https://github.com/cienciadedatos/dados) para o Português. Os dados utilizados na tradução dos capítulos deverão ser deste pacote.

Caso encontre algum erro ou problema com alguma base de dados do [pacote dados](https://github.com/cienciadedatos/dados), ou alguma base que está no livro e não foi traduzida, crie uma [issue](https://github.com/cienciadedatos/dados/issues) no repositório do pacote.

## Orientações gerais sobre a tradução

- A tradução será feita seguindo a língua portuguesa utilizada no Brasil.

- As vezes a tradução literal não faz tanto sentido. É melhor facilitar o entendimento. 

- Não é necessário traduzir as imagens: isso será feito por uma pessoa específica da equipe (a definir).

- Não alterar a indentação dos blocos de código.

- Não alterar as marcações com markdown.

- Só faça commit dos arquivos que você está trabalhando.

- As bases de dados a serem usadas devem ser do [pacote dados](https://github.com/cienciadedatos/dados).

- Evite alterar o significado das frases.

- Evite definir um gênero para a pessoa que está lendo, usando uma linguagem mais neutra. Por exemplo: prefira usar "te orientar" ao invés de "orientá-lo". A idéia não é usar formas como "elu, elx", pois isso dificulta a leitura para as pessoas que utilizam leitores de tela. Muitas vezes reescrevendo a frase já é possível tirar a marcação de gênero. Mais exemplos:

   - e de seus colaboradores -> e das pessoas que colaboram com você

   - para ajudá-lo. -> para te ajudar.

   - você deve ser completamente preciso em suas instruções. -> você deve ser escrever suas instruções de forma precisa.


- Não traduzir os outputs do R, como mensagens de erro, warnings, resultados, entre outros. Caso seja necessário, execute o código e copie e cole o output do console atualizado.

- Não traduzir nome de funções e argumentos de funções. 

- Ao traduzir um termo que não é tão comum em português, escreva a versão original também entre parênteses e em itálico. Exemplo: dados faltantes (*missing values*). Exemplos:

| Termo em inglês | Exemplo traduzido |
|-----------------|-------------------|
| addins | ??? (*addins*) |
| aesthetic | atributos estéticos (*aesthetic*) |
| missing values| valores faltantes (*missing values*) |
| autocomplete | recurso de autocompletar (*autocomplete*) |  


- As palavras em inglês devem estar em itálico (envolvendo a palavra com `*`).

- Sobre números: no texto e código, manter o separador decimal como `.`,  para facilitar o entendimento de que é assim que o R aceita. 

- Ao citar um Painel do RStudio, deixar como "Painel tal (*nome do painel em inglês*)". Assim facilita quando a pessoa for usar o RStudio, pois a IDE não é traduzida. Ex: painel ambiente (*Environment*).

| Termo em inglês | Exemplo traduzido |
|-----------------|-------------------|
| environment | Painel ambiente (*Environment*) |
| help | Painel ajuda (*Help*) |

- Para padronizar a tradução, é importante acordar sobre alguns termos. A lista a seguir será ampliada conforme a tradução for avançando:


| Termo em inglês | Exemplo traduzido |
|-----------------|-------------------|
| the whole game (trata-se do nome de uma parte do livro) | visão geral |
| workflow | fluxo de trabalho |
| code style | estilo de código | 
| command palette | paleta de comando | 
| mapping | mapeamento |
| aesthetics | atributos estéticos | 
| scaling | dimensionamento | 
| geometrical object | geometria | 
| the geom | a geometria | 
| labels | rótulos | 
| binwidth | largura de intervalo | 


- Existem termos que não traduzimos, mas devem ser deixados em itálico:

| Termo em inglês | Exemplo traduzido |
|-----------------|-------------------|
| pipe | o/um *pipe* |
| pipeline | o/um *pipeline* | 
| data frame | o/um *data frame* | 




    mapping: mapeamento
    aesthetics: atributos estéticos
    scaling: dimensionamento
    geometrical object: geometria
    the geom: a geometria
    labels: rótulos (eu até pensei em títulos mas pode ficar confuso)
    binwidth: largura de intervalo
    data frame: data frame

