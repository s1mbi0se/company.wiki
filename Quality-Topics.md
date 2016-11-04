# Table of Contents
<!-- MarkdownTOC autolink=true bracket=round depth=4 -->

- [Regras atuais](#regras-atuais)
    - [Versioning e Branching](#versioning-e-branching)
        - [Padronização dos nomes dos branches](#padronização-dos-nomes-dos-branches)
        - [Ferramenta git flow](#ferramenta-git-flow)
            - [Nota sobre a inicialização](#nota-sobre-a-inicialização)
            - [GUI](#gui)
    - [Code Review](#code-review)
        - [Processo](#processo)
        - [Quantidade de reviewers](#quantidade-de-reviewers)
        - [O que avaliar em um Code Review](#o-que-avaliar-em-um-code-review)
        - [Referências](#referências)
    - [Code Styling Guide](#code-styling-guide)
        - [Python](#python)
        - [Javascript](#javascript)
    - [Boas práticas de programação](#boas-práticas-de-programação)
        - [Nomes](#nomes)
        - [Espaçamento](#espaçamento)
        - [Estruturas de controle](#estruturas-de-controle)
        - [Variáveis globais](#variáveis-globais)
        - [Idioma e padronização](#idioma-e-padronização)
    - [Princípios de desenvolvimento: 12-Factor Apps](#princípios-de-desenvolvimento-12-factor-apps)
    - [Organização de tarefas](#organização-de-tarefas)
        - [Listas](#listas)
            - [Lista bônus](#lista-bônus)
        - [Tipos de tarefas e etiquetas](#tipos-de-tarefas-e-etiquetas)
        - [Ordem, prioridade e versão](#ordem-prioridade-e-versão)
        - [Detalhe de uma tarefa](#detalhe-de-uma-tarefa)
        - [Exemplo de fluxo de uma versão](#exemplo-de-fluxo-de-uma-versão)
        - [Software](#software)
    - [Padrões de API](#padrões-de-api)
        - [Padrões de status HTTP](#padrões-de-status-http)
        - [Mensagem de retorno de sucesso](#mensagem-de-retorno-de-sucesso)
        - [Mensagem de retorno de erro](#mensagem-de-retorno-de-erro)
            - [Especificação](#especificação)
            - [Exemplos](#exemplos)
    - [Arquivo de Changelog](#arquivo-de-changelog)
    - [Informações confidenciais e/ou sensíveis](#informações-confidenciais-eou-sensíveis)
    - [Arquivo de configuração](#arquivo-de-configuração)
        - [Descrição e motivação](#descrição-e-motivação)
        - [Formato do arquivo](#formato-do-arquivo)
        - [Arquivo sample](#arquivo-sample)
        - [Acesso às configurações dentro do projeto](#acesso-às-configurações-dentro-do-projeto)
    - [Padrão de mensagem de commit](#padrão-de-mensagem-de-commit)
    - [Revisão posterior de código](#revisão-posterior-de-código)
    - [Test Driven Development](#test-driven-development)
    - [Produtividade](#produtividade)
        - [Alias](#alias)
            - [Exemplo 1](#exemplo-1)
            - [Exemplo 2](#exemplo-2)
            - [Exemplo 3](#exemplo-3)
            - [Exemplo 4](#exemplo-4)
        - [ctrl + r](#ctrl--r)
        - [Refactor](#refactor)
- [Pautas Futuras](#pautas-futuras)
- [Pautas sugeridas pela equipe](#pautas-sugeridas-pela-equipe)

<!-- /MarkdownTOC -->


# Regras atuais
Essas são regras definidas para guiar nossos projetos de uma forma padronizada, afim de manter qualidade e consistência em toda a empresa.

As regras não foram criadas para impôr preferências pessoais de quaisquer membros da equipe.

Como consequência das regras serem usadas para melhor o trabalho, qualidade e consistência, elas podem ser mudadas, caso uma maneira mais interessante e produtiva apareça, portanto, não são absolutas. Caso tenha sugestões para melhores de nosso processo, basta entrar em contato e iremos todos discutir em conjunto.

Todos os padrões devem ser seguidos conforme orientado em cada um, para qualquer dúvida, sinta-se a vontade para fazer perguntas no chat da empresa ou enviando e-mail para: maximiliano AT simbioseventures DOT com

## Versioning e Branching

O modelo que devemos usar para desenvolver nossos projetos e organizar os repositórios é o Git Flow.  

O modelo Git Flow é descrito em detalhes nesse link, é necessário ler e entender ele por completo:  
http://nvie.com/posts/a-successful-git-branching-model/

Para auxiliar a seguir esse modelo, iremos usar a ferramenta git flow, segue um guia rápido para instalação e uso dessa ferramenta:  
http://danielkummer.github.io/git-flow-cheatsheet/index.pt_BR.html

Descrição mais detalhada da ferramenta:  
https://github.com/nvie/gitflow

### Padronização dos nomes dos branches
Para manter a organização dos repositórios de forma consistentes entre todos os projetos, devemos aplicar o padrão seguinte (o mesmo sugerido pelo git flow):

- **Production releases branch:** `master`
- **Development branch:** `develop`
- **Feature branches:** `feature/nome-da-feature`
- **Release branches:** `release/x.x.x`
- **Hotfix branches:** `hotfix/nome-do-bug`

### Ferramenta git flow
Embora não seja obrigatório, é sugerido que se use a ferramenta `git flow` para gerenciar o trabalho no repositório, pois ela disponibiliza alguns comandos para diminuir o "trabalho braçal" que o modelo impõe.

#### Nota sobre a inicialização
Ao iniciar o git flow com o comando `git flow init` (ver link anterior), ele mesmo já sugere os padrões discutidos acima. Para não ter que apertar `enter` ou digitar cada padrão, use o comando a seguir, o que vai garantir que usará nossos padrões:  

`git flow init -d`

#### GUI
Uma sugestão de ferramenta de GUI para o Git Flow é o http://www.gitkraken.com/

## Code Review

O Code Review é o processo em que integrantes do time revisam o código feito "a olho nu", em busca de falhas na qualidade, padronização, bugs ou mesmo erro na lógica da feature implementada.

É algo importantíssimo para assegurar a qualidade e padronização do código e prevenir erros antes mesmo deles chegarem no branch de desenvolvimento, e consequentemente em produção.

### Processo
Adotaremos o seguinte processo:

1. Ao finalizar uma `feature` ou `hotfix`, antes de dar o `git flow feature finish xxx` você deve fazer `push` do seu `branch` (se ainda não o fez), e no github criar um Pull Request (Chamarei de PR daqui pra frente).
    - Dica: Se não sabe como criar um PR, veja esse link: https://help.github.com/articles/using-pull-requests/.
2. O PR deve ser do `branch` que você acabou de desenvolver para o branch `develop`.
3. Tendo criado o PR, repasse o link para os outros integrantes do projeto para que eles possam fazer o Review.
4. Cada integrante deve revisar o código e fazer comentários acerca de possíveis falhas, sempre marcando o dono do código na linha em que encontrou a falha (isso pode ser feito digitando o `@` e procurando pelo nome do usuário do github). Todo esse processo deve ser feito na própria página do PR, facilitando tanto a leitura do código quanto os comentários direcionados ao dono.
5. Ao termino do review - caso tenha encontrado algum erro - o reviewer deve comunicar seu colega, e pedir que ele verifique os comentários e corrija os erros, e que depois o comunique para que ele possa revisar novamente.
6. O dono do código deve fazer correções em seu `branch` e dar um `push`, o PR será modificado automaticamente, bastando os reviewers acessarem a página de novo para ver as modificações.
7. Caso, após as modificações, o reviewer encontrar mais erros, execute novamente o passo 5 e 6.
8. Em caso de não existir mais nenhum erro no PR, o reviewer comunica ao dono que o código está OK e que ele pode finalizar sua `feature` ou `hotfix`. Para isso, basta que o dono do PR continue o seu `git flow` normalmente, o PR vai ser finalizado automaticamente quando o dono fizer `push` do branch `develop` modificado. Importante: Não fazer merge ou fechar o PR manualmente, pois pode atrapalhar o `flow`.

### Quantidade de reviewers
Conforme vimos no passo 8 da lista anterior, somente após o "OK" do reviewer é que o dono do branch pode finalizar sua feature.

Mas quantos reviewers é necessário? Só um basta?

Em times pequenos de 2 a 3 pessoas, estipulamos que o "OK" de 1 reviewer é suficiente.

Em times de 4 ou mais integrantes é ideal que pelo menos 2 pessoas façam o code review.

### O que avaliar em um Code Review
Existe uma série de coisas que deve-se avaliar durante o review. Sem entrar em muitos detalhes, listo abaixo os tópicos que você deve prestar atenção:

- **Padronização/Código Idiomático:** O código está fora do padrão estabelecido na empresa ou na linguagem escolhida? Ex: O código python fere princípios do PEP8?
- **Nome**: Os nomes das funções, variáveis, etc são claros o suficiente e denotam sua utilidade? Os nomes seguem as convenções adotadas? Ex: CamelCase para javascript e java, snake_case para python.
- **Testes do código novo:** O código acompanha testes apropriados? Ainda mais se a função é complexa e requer um cuidado especial nos valores de retorno. Ex: Uma função que faz diversos cálculos complexos deve acompanhar testes unitários para conferir se retorna os valores corretos para diversas entradas diferentes.
- **Testes atualizados:** Se já existiam testes para o código que foi modificado, eles foram atualizados para se adequar ao novo código? Ou permaneceram os mesmos e agora podem não passar?
- **Comentários inúteis:** Existem comentários inúteis que não deveriam estar ali?
- **Comentários atualizados:** O código mudou mas o comentário não mudou e portanto não faz mais sentido?
- **Performance**: O código apresenta claramente falhas de performance? Ou seja, poderia facilmente ser alterado para ser mais otimizado? (Esclarecendo: Não falo para otimizar prematuramente, mas também para não usar coisas que claramente poderiam ser substituidas facilmente e apresentar ganho de velocidade).
- **Typos**: Um nome de variável/método/classe que está errado e claramente vai quebrar o código, mas de alguma maneira passou desapercebido.
- **Bugs**: Algum código que por não ter sido bem testado ou ser obscuro passou desapercebido ao desenvolvedor, mas que o reviewer só ao olhar já identifica que aquilo vai gerar um erro.
- **Erros silênciosos**: O código apresenta erros silênciosos? Ou seja, erros que não levantam exceção nem retornam mensagem para o usuário. É mesmo algo bom que esse erro em particular seja silêncioso?
- **Código morto**: Por causa de um refactor, algum código deixou de ser usado e seria melhor remover?
- **Documentação**: Caso exista uma documentação para uma funcionalidade do produto ou mesmo do código interno, ela foi atualizada de acordo com o novo código?

### Referências
- https://blogs.msdn.microsoft.com/cdndevs/2014/05/07/what-should-i-be-looking-for-during-code-reviews/
- http://www.cio.com/article/2431554/developer/what-to-look-for-in-a-code-review.html
- http://mikehadlow.blogspot.com.br/2009/05/what-i-look-for-in-code-review.html
- http://blog.jetbrains.com/upsource/2015/07/23/what-to-look-for-in-a-code-review/
- http://blog.fullstory.com/2016/04/code-reviews-arent-just-for-catching-bugs/
- Livro grátis: https://leanpub.com/whattolookforinacodereview

## Code Styling Guide
O estilo de código é algo muito importante para a qualidade da empresa, pois ele define padrões que todos devem adotar quando programam em linguages específicas, criando um senso de unidade entre todos os projetos e facilitando enormemente o entendimento de qualquer indivíduo sobre qualquer código da empresa.

Estilos de código apresentam regras sobre documentação, espaçamento, definição de nomes, etc.

Usar esses padrões é o MÍNIMO que se espera de alguém programando nessas linguagens, mas não quer dizer que somente usa-los é suficiente para garantir que seu código está bom.

Para ajudar a manter o estilo correto, os editores contam com funcionalidades e plugins que marcam e avisam quando o código não está em conformidade com eles.

Abaixo listamos padrões universais de estilo para linguagens específicas. E plugins que podem ajudar a mantê-las.

### Python
O estilo de código mais conhecido do python é o [PEP8](https://www.python.org/dev/peps/pep-0008/).

Para o Sublime Text, existe o plugin [Sublime Linter](http://www.sublimelinter.com/).

A IDE PyCharm já vem com recursos para indicação de erros de padrão no código.

### Javascript
O estilo de código mais conhecido do javascript é o [JSLint](http://www.jslint.com/help.html).

Para o Sublime Text, existe o plugin [Sublime Linter](http://www.sublimelinter.com/).

## Boas práticas de programação
O principal propósito das linguagens de programação é fazer a comunicação entre humanos e máquinas. É fácil escrever código que a máquina entende, não é tão trivial escrever código que humanos entendem.

O propósito dessa seção é ilustrar boas práticas de programação que deixam o código mais legivel, aumentando a facilidade de entede-lo e mantê-lo no futuro. Não é suficiente fazer um código que a máquina entende, já que 75% do tempo de trabalho de um programador é ler código, é imprescindível que o código seja organizado e fácil de entender e alterar.

Estas são práticas para se adotar além dos padrões de linguagens já indicados na seção anterior.

Todas as situações abaixo seriam interpretadas e compiladas corretamente por computadores, mas iremos marcar umas como BOA e outras como RUIM.

### Nomes
Para o significado dos nomes, como regra geral, é bom adotar o formato:
- Variáveis e classes são substantivos
- Funções e métodos são verbos

O nome de uma variável deve descrever o que a variável representa de forma clara e não ambígua.

Adote nomes que revelem a intenção da função.

```python
# RUIM
send_http_data()

# BOM
post_twitter_status()
```

SEMPRE coloque nomes descritivos em funções, variáveis, classes, módulos, pacotes, etc.


EVITE abreviações a todo custo.

```python
# RUIM
x = ['cat', 'dog']
for i in x:
    i.spk()

# BOM
animals = ['cat', 'dog']
for animal in animals:
    animal.speak()
```

Respeite o padrão de nomes da linguagem de forma consistente, não misture estilos de programação. Ex: variáveis em python se escrevem com snake_case e em Java com camelCase.

```python
# RUIM
QtyOfCats = 4
quantt_OF_Dogs = 2

# BOM
quantity_of_cats = 4
quantity_of_dogs = 2
```

### Espaçamento
SEMPRE use espaço após `,`, `:` e entre operadores como `+`, `-`, `*`, etc.

```python
# RUIM
some_list = [1,2,3]
some_dict = {'key1':1, 'key2':2}
expression = var1+var2 -var3* var4

# BOM
some_list = [1, 2, 3]
some_dict = {'key1': 1, 'key2': 2}
expression = var1 + var2 - var3 * var4
```

### Estruturas de controle
A "lógica" inversa dificulta o entendimento grandemente. Dê preferênca a testar pela "verdade" primeiro, e não no `else`.

```python
# RUIM
if not ready:
    do_something_else()
else:
    do_something()

# BOM
if ready:
    do_something()
else:
    do_something_else()
```

Evite código muito nested ao fazer validações e retornos no início da lógica. Isso também ajuda a separar o entendimento do que é a parte principal do código e o que são validações, verificações ou coisas que não tem a ver como fluxo principal da função.
Isso pode parecer contraditório com o exemplo anterior, mas são situações diferentes.

```python
# RUIM
def do_something():
    if ready():
        # This is the really important part of the code
        # It's the core of "do_something()"
        # Do a lot of stuff
        # Do a lot of stuff
        # Do a lot of stuff
        return something
    else:
        # This is just some validation
        return not_valid

# BOM
def do_something():
    if not ready:
        # This is just some validation
        return not_valid

    # This is the really important part of the code
    # It's the core of "do_something()"
    # Do a lot of stuff
    # Do a lot of stuff
    # Do a lot of stuff
    return something
```

### Variáveis globais
Regra geral: Não use, a não ser que seja realmente o único jeito de fazer ou que fazer de outra maneira aumentaria muito a complexidade ou mesmo teria que ser feito através de gambiarra.

Regra especial para Javascript: Nessa linguagem as vezes é mais difícil fugir do uso de variáveis globais. Como maneira de limitar o dano causado por isso, utilize uma única variável global chamada `GLOBALS`, que deve ser um objeto, e coloque nela quais outras variáveis que você precisaria usar globalmente.

```javascript
// RUIM
GLOBAL_VARIABLE_A = 'something a'
globalVariableB = 'something b'

console.log(GLOBAL_VARIABLE_A);

// BOM
GLOBALS = {
    'variable_a': 'something a',
    'variable_b': 'something b',
}
console.log(GLOBALS.variable_a);
```


### Idioma e padronização
Se o código está todo em um idioma (ex: inglês), ao alterar ou adicionar novo código, mantenha o idioma padrão, isso vale para tudo, deste comentários até parâmetros API.


## Princípios de desenvolvimento: 12-Factor Apps

Na era moderna, software é comumente entregue como um serviço: denominados web apps, ou software-como-serviço. A aplicação doze-fatores é uma metodologia para construir softwares-como-serviço que:

- Usam formatos declarativos para automatizar a configuração inicial, minimizar tempo e custo para novos desenvolvedores participarem do projeto;
- Tem um contrato claro com o sistema operacional que o suporta, oferecendo portabilidade máxima entre ambientes que o executem;
- São adequados para implantação em modernas plataformas em nuvem, evitando a necessidade por servidores e administração do sistema;
- Minimizam a divergência entre desenvolvimento e produção, permitindo a implantação contínua para máxima agilidade;
- E podem escalar sem significativas mudanças em ferramentas, arquiteturas, ou práticas de desenvolvimento.

A metodologia doze-fatores pode ser aplicada a aplicações escritas em qualquer linguagem de programação, e que utilizem qualquer combinação de serviços de suportes (banco de dados, filas, cache de memória, etc).

A seguir listamos um resumo dos princípios:

1. **Base de Código:** Uma base de código com rastreamento utilizando controle de revisão, muitos deploys
2. **Dependências:** Declare e isole as dependências
3. **Configurações:** Armazene as configurações no ambiente
4. **Serviços de Apoio:** Trate os serviços de apoio, como recursos ligados
5. **Build, release, run:** Separe estritamente os builds e execute em estágios
6. **Processos:** Execute a aplicação como um ou mais processos que não armazenam estado
7. **Vínculo de porta:** Exporte serviços por ligação de porta
8. **Concorrência:** Dimensione por um modelo de processo
9. **Descartabilidade:** Maximizar a robustez com inicialização e desligamento rápido
10. **Dev/prod semelhantes:** Mantenha o desenvolvimento, teste, produção o mais semelhante possível
11. **Logs:** Trate logs como fluxo de eventos
12. **Processos de Admin:** Executar tarefas de administração/gerenciamento como processos pontuais

Tudo que foi dito acima foi um resumo do artigo a seguir, **leia todo o artigo** para ter compreensão total sobre o assunto:
- http://12factor.net/pt_br/

Esse outro artigo explica de forma geral e menos técnica (ainda assim é mais importante ler o anterior):
- http://www.clearlytech.com/2014/01/04/12-factor-apps-plain-english/

## Organização de tarefas

Para padronizar a organização de tarefas e evitar que ao início de um projeto cada time tenha que pensar num modo próprio, vamos descrever nesse tópico uma estrutura de organização de tarefas para aumentar a produtividade e se encaixar com o modelo do Git Flow. Para isso, usaremos o Trello, que conta com boa parte das funcionalides que precisamos para que o desenvolvimento seja fluido.

OBS: O fluxo e o formato das listas foi em sua maior parte inspirado no PivotalTracker, um ótimo gerenciador de tarefas de projetos tecnológicos. Que utiliza um fluxo rígido, focado e bem estruturado.

### Listas
A imagem abaixo ilustra as listas ou colunas que usamos para a nossa estrutura.

[[images/quality-topics/Board_lists1.png]]

- **Backlog:** Contem todas as tarefas a serem feitas.
- **In Progress:** Contem todas as tarefas sendo feitas atualmente.
- **Done - Develop:** Contem tarefas que foram finalizadas e se encontram no branch `develop` (vide Git Flow), ou seja, ainda não foram lançadas em uma versão
- **Done - Master:** Contem tarefas que foram finalizadas e se encontram no branch `master`, ou seja, já foram lançadas em uma versão

O fluxo das tarefas devem seguir a seguinte ordem:  
Backlog -> In Progress -> Done - Develop - Done - Master

#### Lista bônus

A lista "Icebox" serve para armazenar idéias e pensamentos de funcionalidades futuras do produto, que PODEM ou NÃO entrar no "Backlog", para aí sim, vir a serem executadas. É interessante sempre que alguma idéia surgir, coloca-la no "Icebox", assim ela não será "perdida".

[[images/quality-topics/Board_lists2.png]]

### Tipos de tarefas e etiquetas
Para melhor ilustrar o que cada tarefa é, vamos usar um conjunto padronizado de cores. A imagem abaixo mostra tarefas cadastradas com uma etiqueta associada, uma etiqueta é representada por uma cor.

[[images/quality-topics/Tasks_board.png]]

Significado das etiquetas:

[[images/quality-topics/Tags.png]]

- **FEATURE:** Representa uma nova funcionalidade a ser adicionada ao produto.
- **RELEASE:** Representa uma versão específica, não é uma tarefa a ser feita, mas um marco a ser alcançado (mais detalhes sobre seu uso a seguir).
- **BUG:** Um defeito existente no produto que precisa ser corrigido.
- **DOC:** Uma parte da documentação que precisa ser escrita na wiki.
- **CHORE:** Uma tarefa pontual, não necessariamente ligado ao código, por exemplo: Configuração de um servidor, criação do Dockerfile, cadastro de SSL no domínio.

### Ordem, prioridade e versão

A ordem em que as tarefas estão dispostas devem representar a prioridade em que devem ser executadas, conforme a seta vermelha da imagem:

[[images/quality-topics/Tasks_priority1.png]]

Mais especificamente, as tarefas devem ser feitas tendo como meta alcançar a próxima versão. Conforme a seta verde da imagem:

[[images/quality-topics/Tasks_priority2.png]]

Logo, na imagem de exemplo, você não deveria começar a fazer a "Feature 3" se todas as tarefas antes da "Versão 0.1" não tiverem sido concluídas e chegado até o "Done - Master".

Imagem para ser usada como exemplo nas dúvidas abaixo:
[[images/quality-topics/Tasks_priority3.png]]

**Dúvida:** Como vou saber em qual versão está a tarefa que estou fazendo?  
**Resposta:** Seguindo o exemplo da imagem acima: Se existem features na lista "In Progress" e a "Versão 0.1" está no "Backlog", isso quer dizer a "Versão 0.1" ainda não foi lançada e que você está trabalhando nela.

**Dúvida:** E se todas as tarefas da "Versão 0.1" já estiverem alocadas, não posso pegar uma seguinte?  
**Resposta:** Pode sim, só tenha em mente que você estará fazendo algo de uma versão futura, e portanto ela não poderá ser colocada em "Done - Develop" e "Done - Master" até que as tarefas da "Versão 0.1" tenham sido lançadas.

### Detalhe de uma tarefa
O Trello já conta com diversas funcionalidades que podemos usar para trabalhar melhor com uma tarefa. Confira a imagem:

[[images/quality-topics/Task_detail.png]]

Você pode (e deve) fornecer o máximo de detalhes possível sobre a tarefa na descrição, para auxiliar outros desenvolvedores e você mesmo no futuro.

A tarefa também conta com a opção de:

- Adicionar checklists
- Data de entrega
- Membros que fazem parte da tarefa
- Comentários e menções entre os membros da equipe
- Anexação de arquivos

### Exemplo de fluxo de uma versão

**Passo 1:** Tarefas "Feature 1" e "Feature 2" passam da lista "Backlog" para "In Progress" e começam a serem executadas.

[[images/quality-topics/Task_flow_1.png]]

**Passo 2:** Tarefas "Feature 1" e "Feature 2" são finalizadas e passam da lista "In Progress" para "Done - Develop". Tarefa "Documentação Instalação" passa da lista "Backlog" para "In Progress" e começa a serem executadas.

[[images/quality-topics/Task_flow_2.png]]

**Passo 3:** Tarefa "Documentação Instalação" é finalizada e passa da lista "In Progress" para "Done - Develop"

[[images/quality-topics/Task_flow_3.png]]

**Passo 4:** Como todas as tarefas da "Versão 0.1" foram finalizadas (já estão no branch `develop`, elas passam da lista "Done - Develop" para "Done - Master", e a tarefa RELEASE "Versão 0.1" passa do "Backlog" para o "Done - Master". Isso deve ser feito em conjunto com a ferramente de lançamento de versão do Git Flow. E assim, oficialmente a "Versão 0.1" está finalizada e lançada. Detalhe: A versão passa a ficar na parte superior da lista "Done - Master" para deixar claro que é a mais recente.

[[images/quality-topics/Task_flow_4.png]]

**Outro fluxo:** Nessa imagem os passos são pulados direto para o último, para exemplificar uma nova versão lançada. Dessa vez, a "Versão 0.5" é a mais nova, e para ser alcançada foram feitas as tarefas "Feature 3" e "Feature 4", evidentemente tendo passado por todo o fluxo normal.

[[images/quality-topics/Task_flow_5.png]]

### Software
O Software usado para desenhar as imagens acima foi o Skitch:  
https://evernote.com/intl/pt-br/skitch/

## Padrões de API
Nesta seção serão descritos diversos padrões para uso de APIs.  
**Motivação:** Conformidade entre todos os projetos da Simbiose, tendo como consequência um conhecimento coletivo sobre o assunto. Se a pessoa sabe como funciona a API de um produto, consequentemente já sabe como funciona todos os outros.

### Padrões de status HTTP
Independe dos padrões internos de mensagem de retorno de API (descritos abaixo), sua aplicação deve seguir a risca os padrões de status de requisições HTTP. Ou seja, se um link não foi encontrado, status deve ser `404`, se a requisição teve sucesso, deve ser `200`, e assim por diante.

Segue uma lista de referência para se estudar os status HTTP:

- https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html
- https://httpstatuses.com/
- http://falcon.readthedocs.org/en/latest/api/status.html


### Mensagem de retorno de sucesso
A mensagem de retorno de uma chamada a API deve ser sempre um `JSON`.  
As chaves e valores retornadas nesse `JSON` são totalmente dependentes de cada aplicação.

### Mensagem de retorno de erro
A mensagem de retorno de uma chamada a API - quando resulta em erro - deve ter um formato específico.

O formato foi inspirado em diversos formatos usado no mercado, em especial ao formato do twitter: https://dev.twitter.com/overview/api/response-codes

#### Especificação
O retorno deve ser um `JSON` com a chave `errors` contendo uma lista de `objects` (ou `dict`, `hashtable`, etc, depende da linguagem).  

Cada `dict` da lista deve possuir as chaves: `message` e `code` obrigatoriamente.

Os valores de `code` e `message` são dependentes de cada aplicação. Apesar disso, alguns valores podem ser definidos para serem usados como padrão em algumas situações comuns a todos os projetos, como por exemplo erros de autenticação e autorização.

As chaves `more_info` e `reference` são opcionais.

O valor de `more_info` pode ser de qualquer tipo (`string`, `JSON`), e deve conter informações que deixem mais claro o erro, por exemplo: para qual entidade ou id de objeto aconteceu aquele erro.

O valor de `reference` deve ser um link para a documentação da API com uma descrição mais detalhada do erro e possíveis soluções.

**Resumo:**  

- `code`: Obrigatório. Inteiro. Faixa de valores: 0 a 99.
- `message`: Obrigatório. String. Tamanho máximo: 200 caracteres.
- `more_info`: Opcional. Qualquer objeto (`string`, `JSON`, etc).
- `reference`: Opcional. String. Tamanho máximo: 200 caracteres.

#### Exemplos

*Somente com chaves obrigatórias.*

```json
{
    "errors":
        [{
            "message": "Missing token",
            "code": 10
        }]
}
```

*Com chaves opcionais*

```json
{
    "errors":
        [{
            "message": "Sorry, that page does not exist",
            "code": 30,
            "more_info": {"resource_id": 42},
            "reference": "http://product.site/doc/api/errors/30"
        }]
}
```

*Com múltiplos erros*
```json
{
    "errors":
        [{
            "message": "Sorry, that page does not exist",
            "code": 30,
            "more_info": {"resource_id": 40},
            "reference": "http://product.site/doc/api/errors/30"
        },
        {
            "message": "Sorry, that page does not exist",
            "code": 30,
            "more_info": {"resource_id": 41},
            "reference": "http://product.site/doc/api/errors/30"
        }
        ,{
            "message": "Sorry, that page does not exist",
            "code": 30,
            "more_info": {"resource_id": 42},
            "reference": "http://product.site/doc/api/errors/30"
        }]
}
```

## Arquivo de Changelog

À medida que um projeto vai crescendo e ficando maduro, é imprescindível manter um registro das versões existentes, com detalhamento de quando bugs foram corrigidos, features foram adicionadas, etc.

Para manter a consistência e o entendimento geral desses arquivos, devemos seguir o padrão explicado nesse artigo:

http://keepachangelog.com/pt-BR/

## Informações confidenciais e/ou sensíveis

**Regra obrigatória e não negociável:** Informações confidenciais não devem em hipótese alguma serem commitadas ou adicionadas ao repositório.

Tipos de informações confidenciais ou sensíveis:

- Usuário e senha de bancos e serviços (ex: usuário e senha de um banco SQL)
- Endereços IP de bancos e serviços (ex: IP de um banco SQL)
- Chaves de APIs e serviços (ex: chave de acesso a uma API de envio de e-mail)

Essas informações devem ficar em um arquivo de configuração não commitado (padrão descrito a seguir).

Esse arquivo de configuração vai ficar na máquina dos desenvolvedores contendo informações de serviços teste, mas não de produção. O arquivo que contém informações de produção deve ficar nos servidores de produção.

## Arquivo de configuração

### Descrição e motivação
O arquivo de configuração serve para armazenar qualquer informação que depende do ambiente onde a aplicação é executada.

Por exemplo: nos ambientes de desenvolvimento, teste, staging e em produção os dados de acesso a um banco de dados são diferentes.
- Em **produção** os dados são "reais" e o banco roda o tempo todo, não devendo ser usado para testes.
- Em **desenvolvimento** os dados são inseridos pelo programador em um banco rodando em sua máquina.
- Em **teste** os dados são mais voláteis, sendo criados e apagados a medida que os testes automatizados são executados.

Para que essa orquestra toque sem conflitar uns ambientes com os outros, é importante utilizar recursos diferentes, e que requerem portanto, acessos diferentes.

### Formato do arquivo
Para propósitos de padronização, o formato que deve ser usado para configuração é o `JSON`.

### Arquivo sample
Apesar do arquivo com dados reais não ser colocado no repositório, deve ser colocado um arquivo de exemplo com dados pré-preenchidos para funcionar em um ambiente de desenvolvimento.

Exemplo de arquivo: `config.json.sample`

```json
{
    "backend_api_address" : "http://localhost:8080",
    "service_xyz_key": "a0b1c2d3",
    "database": {
        "host": "127.0.0.1",
        "port": 3306,
        "database": "project_db",
        "user": "root",
        "password": "1234",
        "sqlalchemy_driver": "mysql+mysqldb",
    },
    "aerospike": {
        "hosts": [
            ["0.0.0.0", 3000]
        ],
        "namespace": "test",
    }
}
```

Ao iniciar o desenvolvimento de um projeto, o primeiro passo é copiar o arquivo de exemplo e criar um arquivo de configuração novo:

`$ cp config.json.sample config.json`

O `config.json` **não** deve ser versionado e já pode ficar configurado no `.gitignore`.

### Acesso às configurações dentro do projeto

Para acessar as configurações definidas no arquivo, primeiramente você deve colocar o caminho do arquivo em uma variável de ambiente, exemplo:

`$ export PROJECTX_CONFIG=/path/to/config.json`

Então, em um arquivo da aplicação você deve carregar o arquivo de configuração:

*(preferencialmente em um `__init__.py`, somente no start da aplicação)*

```python
import json
import os

CONFIG_FILE = os.environ.get('PROJECTX_CONFIG', 'config.json')
with open(CONFIG_FILE) as file_pointer:
    config = json.load(file_pointer)
```

Para acessar as configurações, basta utilizar a variável `config` como um `dict` comum. Você normalmente vai acessa-la importando através de outros módulos. Exemplo:

```python
from myproject import config

service = ExternalService(config.get("service_xyz_key"))

aerospike_client = aerospike.client(config.get('aerospike')).connect()
```

Com isso, o código sempre se manterá o mesmo, e você poderá mudar os recursos utilizados em cada ambiente diferente.

## Padrão de mensagem de commit

A motivação de ter um padrão de mensagem advém da necessidade de reler as mesmas para entender o que aconteceu recentemente em um repositório a um nível mais granular do que o do arquivo de CHANGELOG no geral.

O padrão de commit que será seguido está disponível online em [How to write a Git Commit Message](http://chris.beams.io/posts/git-commit/). Os pontos seguidos à risca são 3, 4 e 5, tanto para mensagens curtas como longas. As mensagens mais longas, que tem um corpo, devem seguir os padrões 1, 2, 6 e 7 também.

Segue abaixo o que cada um dos pontos diz. Deve-se ler o link fornecido para se entender cada um desses pontos em detalhes.

1. Separar título do corpo da mensagem com uma linha em branco
2. Limitar o título a 50 caracteres
3. Iniciar título com letra maiúscula
4. Não termine o título com um ponto final
5. Utilize o imperativo no título do commit
6. Limite as linhas do corpo da mensagem a 72 caracteres
7. Utilize o corpo da mensagem para explicar o que e o por quê ao invés de como foi feito

Outro ponto importante é a língua na qual essas mensagens estão escritas, que deve ser a mesma que o projeto usa. No inglês, o padrão do título é basicamente completar `This commit will ` com o que você fez. Tal como `Change core data structures`. No português, basta completar `Este commit `, que resultaria em uma mensagem `Muda a estrutura de dados do core`.

Exemplos:
```bash
# RUIM
Modifiquei a estrutura de posting list

# BOM
Modifica a estrutura de posting list
```

## Revisão posterior de código

Muitas vezes um código é escrito rapidamente, é testado e funciona, mas deixa a desejar em alguns pontos e simplesmente falta tempo para revisá-lo e refatorá-lo. A cada duas semanas, deve-se reservar meio período (3 horas), para executar mudanças no código, caso necessárias. A recomendação é que as mudanças desejadas sejam anotadas previamente para se aproveitar bem o tempo reservado.

Próximas datas:
* 11/11/2016

## Test Driven Development

[Test driven development](https://en.wikipedia.org/wiki/Test-driven_development) (TDD, ou, em português, [desenvolvimento guiado a testes](https://pt.wikipedia.org/wiki/Test_Driven_Development)) é um processo de desenvolvimento de código. Nele, deve-se primeiro criar um teste e então escrever código que faça este teste passar. Depois, repete-se para novas funcionalidades. O ciclo está apresentado abaixo.

1. Adicione um teste
2. Execute os testes e veja se o novo teste falha
3. Escreva o código
4. Execute os testes
5. Refatore o código
6. Repita

Ao iniciar pelos testes, o programador deve entender bem os requerimentos para que o teste seja completo, evitando deixar um caso importante passar. Caso os testes falhem na primeira escrita de código, devem ser modificados até que passem, somente. Otimizações serão realizadas na etapa de refatoração do código. O tamanho das etapas deve ser pequeno, de forma que se possa notar rapidamente se alguma modificação quebrou outros testes.

Importante: Leiam a página da wiki que foi passada no primeiro parágrafo, escolha a língua de sua preferência. Há uma explicação para cada uma das etapas apresentadas, o que é importante no desenvolvimento.

## Produtividade
Dicas e ferramentas para ajudar na sua produtividade no dia a dia.

### Alias
No dia a dia digitamos muitos comandos, alguns bem longos. Para otimizar esse processo uma boa maneira é definir alias no sistema, ou seja, uma string que representa um atalho para um comando completo.

Esses alias funcionam no Linux e no Mac e onde você os define depende do sistema e distribuição, geralmente pode ser no arquivo `~/.bashrc` ou `~/.zshrc`.

#### Exemplo 1

Se você desenvolve em django por exemplo, muitas vezes vai utilizar o comando `python manage.py <something>`.
Para otimizar esse trabalho você pode criar o alias:

```bash
alias pman="python manage.py"
```

E assim só precisa escrever `pman <something>`.

#### Exemplo 2
Este exemplo serve para facilitar o trabalho de entrar na pasta dos projetos e ativar ambientes virtuais. Você pode resumir dois comandos longos em poucos caracteres:

```bash
alias proj='cd ~/workspace/my_project; source ~/workspace/venvs/my_project/bin/activate'
```

#### Exemplo 3
Ao usar o git, constantemente você usa diversos comandos, e apesar de serem curtos, podem tomar um tempo e paciência razoável. Criar os seguintes alias pode ajudar muito:

```bash
alias gs='git status'
alias ga='git add'
alias gd='git diff'
alias gda='git diff --staged'
alias gc='git commit'
alias gl='git log'
alias gps='git push'
alias gpl='git pull'
alias gco='git checkout'
alias gf='git fetch'
alias gr='git rebase'
alias gpr='git pull --rebase'
```

É evidente que isso são exemplos e você pode definir como desejar, depende um pouco de seu gosto pessoal também.

#### Exemplo 4
Exemplos de alias para o gitflow:

```bash
alias gffs='git flow feature start'
alias gfff='git flow feature finish'
alias gffps='git flow feature publish'
alias gffpl='git flow feature pull'
alias gfrs='git flow release start'
alias gfrps='git flow release publish'
alias gfrt='git flow release track'
alias gfrf='git flow release finish'
alias gfhfs='git flow hotfix start'
alias gfhff='git flow hotfix finish'
```

### ctrl + r
Ainda no sentido de diminuir o esforço de digitar e se lembrar de comandos, uma ferramente muito importante é o `ctrl + r`. Essa ferramente pode ser usada no terminal do Linux e Mac, e o que faz é buscar no histórico de comandos. Assim você pode achar facilmente aquele comando `grep` que você usou uma vez e foi muito útil, mas que não lembra mais.

A busca do ctrl + r se limita aos comandos armazenados no seu histórico de comandos, por isso é importante aumentar a quantidade de linhas que podem ser armazenadas, isso pode ser feito adicionando essas duas variáveis de ambiente (no mesmo arquivo que você define os alias, por exemplo):

```bash
export HISTFILESIZE=10000
export HISTSIZE=10000
```

Aqui nós definimos que o histórico armazena até 10 mil linhas por vez, sempre apagando as mais antigas.

### Refactor
Como regra especial, fica definido que você não pode fazer um refactor de mais de 50% de um código sem antes consultar o gestor do projeto e os responsáveis pelo código que você quer refatorar. Isso é importante para dar visibilidade a todos de uma mudança tão grande e também para se avaliar em conjunto a necessidade desse refactor, pois várias horas de produtividade foram gastas ali.


# Pautas Futuras
- Planejamento de tarefas (dificuldade e tempo)
- Padrão de documentação
- Padrão para arquivo de [changelog](http://semver.org/)

# Pautas sugeridas pela equipe
- Produtividade
- Padronização dos containers Docker
- Recomendações sobre commits (mensagens e tamanhos)
