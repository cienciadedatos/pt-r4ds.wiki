**[EM CONSTRUÇÃO]**

Boas vindas!

Este repositório contém a tradução (em desenvolvimento) do livro [R for Data Science (2e)](https://r4ds.hadley.nz/) pela equipe de pessoas voluntárias da comunidade brasileira de R.

A tradução foi [autorizada por um dos autores do livro](https://github.com/hadley/r4ds/issues/955).

Neste arquivo, descrevemos instruções para as pessoas que desejam contribuir com a tradução do livro para Português.

Este guia foi inspirado no *[Proyecto de traducción colaborativa de "R para Ciencia de Datos"](https://github.com/cienciadedatos/documentacion-traduccion-r4ds)*.

Essa tradução **não** tem relação com a tradução para Português da primeira edição do livro.


## Contato

A pessoa responsável pela gestão da tradução é a [@beatrizmilz](https://github.com/beatrizmilz) (Email: [milz.bea@gmail.com](mailto:milz.bea@gmail.com)).

A equipe de tradução utiliza o [Slack da Latin-R](https://latin-r.slack.com/join/shared_invite/enQtNDA3MjM3MTQwOTM1LTg3ZWMyNWU3MGI2MGM5YzU0MGU4NWE5NjYwMjBhMGZmYTQzYTA0ODZlOTE1NDc0YzIwM2NhYTJiNDQyZjMzZjc) para conversar sobre a tradução, em um canal chamado `#traducao-r4ds`.

## Links úteis

- [Link temporário para o livro: versão em tradução](https://cienciadedatos.github.io/pt-r4ds/), com capítulos traduzidos

- [Slack da Latin-R](https://latin-r.slack.com/join/shared_invite/enQtNDA3MjM3MTQwOTM1LTg3ZWMyNWU3MGI2MGM5YzU0MGU4NWE5NjYwMjBhMGZmYTQzYTA0ODZlOTE1NDc0YzIwM2NhYTJiNDQyZjMzZjc)

- [Projeto de acompanhamento da tradução](https://github.com/orgs/cienciadedatos/projects/2/views/1)

- Capítulos que precisam de responsável pela tradução: [capítulos listados na primeira coluna](https://github.com/orgs/cienciadedatos/projects/2/views/1)

- [Traduções que precisam de revisor(a)](https://github.com/cienciadedatos/pt-r4ds/pulls?q=is%3Apr+is%3Aopen+label%3A%22Precisa%3A+Revisor%28a%29%22)


## Como contribuir

Nós precisamos da colaboração das pessoas da comunidade brasileira de R para que a tradução do livro seja realizada!

Caso você tenha interesse em contribuir com o projeto, siga esse passo a passo:

- Ao contribuir com este projeto, você concorda em seguir o [Código de conduta](https://www.contributor-covenant.org/version/2/0/code_of_conduct/).

- Caso não tenha, crie uma [conta no GitHub](https://github.com/).

- Entre no [Slack da Latin-R](https://latin-r.slack.com/join/shared_invite/enQtNDA3MjM3MTQwOTM1LTg3ZWMyNWU3MGI2MGM5YzU0MGU4NWE5NjYwMjBhMGZmYTQzYTA0ODZlOTE1NDc0YzIwM2NhYTJiNDQyZjMzZjc), em um canal chamado `#traducao-r4ds`, e se apresente por lá, indicando qual é o seu nome de usuário no [GitHub](https://github.com/).

- Leia o guia de contribuição a seguir.

## Bases de dados

<img src="https://github.com/cienciadedatos/dados/raw/master/man/figures/dados-hex.png" align="right" width = "120px"/>

As bases de dados utilizadas no livro foram traduzidas no [pacote dados](https://github.com/cienciadedatos/dados) para o Português. Os dados utilizados na tradução dos capítulos deverão ser deste pacote.

Caso encontre algum erro ou problema com alguma base de dados do [pacote dados](https://github.com/cienciadedatos/dados), crie uma [issue](https://github.com/cienciadedatos/dados/issues) no repositório do pacote.

## Fluxo de trabalho

- O envio da tradução deverá ser feito via GitHub. 
   > TO DO: Fazer um guia sobre como fazer a tradução no GitHub.

- O acompanhamento do status das traduções é feito em um [Projeto no GitHub](https://github.com/orgs/cienciadedatos/projects/2/). Todos os capítulos do livro estão listados neste projeto, e estão vinculados em uma [Issue do GitHub](https://github.com/cienciadedatos/pt-r4ds/issues).

- Discussões e acompanhamentos específicos de algum capítulo deverão ser feitos na issue correspondente. O nome da issue possui o nome do capítulo em `.qmd`.

- Antes de iniciar a traduzir, verifique no [Projeto](https://github.com/orgs/cienciadedatos/projects/2/) se o capítulo já está sendo traduzido por alguém, ou disponível para ser traduzido.

- Após encontrar no [Projeto](https://github.com/orgs/cienciadedatos/projects/2/) o capítulo que deseja traduzir, escreva na issue correspondente ao capítulo que deseja traduzir o mesmo. Caso tenha dificuldades em encontrar a issue, procure pelo nome do arquivo do capítulo na [lista de issues do repositório](https://github.com/cienciadedatos/pt-r4ds/issues).

- A [@beatrizmilz](https://github.com/beatrizmilz) deverá registrar no [Projeto](https://github.com/orgs/cienciadedatos/projects/2/) quem são as pessoas que estão traduzindo e revisando os capítulos.

- Após constar no [Projeto](https://github.com/orgs/cienciadedatos/projects/2/) que irá traduzir o capítulo escolhido, é preciso realizar a tradução em uma nova branch. Atenção: leia a seção à seguir, sobre instruções para o envio da tradução.

- Uma vez concluída a proposta de tradução, deve-se criar um Pull Request.  Atenção: leia a seção à seguir, sobre instruções para o envio da tradução.

- Com o pull request da primeira versão da tradução criado, duas pessoas deverão realizar a tradução, devendo ser indicadas também no [Projeto](https://github.com/orgs/cienciadedatos/projects/2/).

- Os comentários sobre a tradução devem ser feitos no próprio pull request.
    > TO DO: Fazer um guia sobre como fazer a revisão da tradução no GitHub.

- Após a finalização da revisão, os comentários deverão ser resolvidos (aceitos ou respondidos), e quando consolidado, o pull request será aceito.

## Passo-a-passo para enviar a tradução

- Faça um fork do repositório (isso é necessário apenas uma vez, antes de fazer a primeira contribuição).

- Clone o repositório no seu computador, e abra-o no RStudio.

- Crie uma branch para ser usada na tradução do capítulo. Trabalhe apenas em um capítulo por branch.

- A pessoa responsável pela tradução deve trabalhar no arquivo `.qmd` do respectivo capítulo. Não deve fazer commit de arquivos não relacionados ao capítulo, ou desnecessários. Não faça commit de arquivos HTML gerados.

- A tradução deverá ser feita substituindo os textos e códigos existentes, porém sem alterar a estrutura e marcações em markdown.

- Faça commits com a tradução e faça "Git push".

- Uma vez concluída a proposta de tradução, é necessário verificar se é possível gerar o livro em formato html localmente. Os arquivos HTML gerados localmente não devem ser adicionados na branch.

- Após essa verificação, criar um pull request. O nome do pull request deve ser estruturado da seguinte forma: "Tradução: {nome_do_arquivo.qmd}". O pull request deverá ser feito para a branch `main` do repositório `cienciadedatos/pt-r4ds`. CUIDADO: Ao criar o Pull Request, a primeira opcão oferecida é enviar para o repositório original do livro em inglês.


## Orientações gerais sobre a tradução

- Não alterar a indentação dos blocos de código.

- As bases de dados a serem usadas devem ser do [pacote dados](https://github.com/cienciadedatos/dados).

- Evite alterar o significado das frases.

- Evite definir um gênero para a pessoa que está lendo, usando uma linguagem mais neutra. Por exemplo: prefira usar "te orientar" ao invés de "orientá-lo". 

- Não traduzir os outputs do R, como mensagens de erro, warnings, resultados, entre outros. Caso seja necessário, execute o código e copie e cole o output do console atualizado.

- Não traduzir nome de funções do R.

- Não editar as marcações de markdown ao longo do texto.


- Ao traduzir um termo que não é tão comum em português, escreva a versão original também entre parênteses e em itálico. Exemplo: dados faltantes (*missing values*). Exemplos:

| Termo em inglês | Exemplo traduzido |
|-----------------|-------------------|
| missing values| valores faltantes (*missing values*) |
| aesthetic | atributos estéticos (*aesthetic*) |

 **EM CONSTRUÇÃO**