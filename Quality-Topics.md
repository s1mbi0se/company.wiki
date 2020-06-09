# Table of Contents
<!-- MarkdownTOC autolink=true bracket=round depth=4 -->

- [Regras atuais](#regras-atuais)
    - [Versioning e Branching](#versioning-e-branching)
        - [Padronização dos nomes dos branches](#padronização-dos-nomes-dos-branches)
    - [Boas práticas de programação](#boas-práticas-de-programação)
        - [Nomes](#nomes)
        - [Espaçamento](#espaçamento)
        - [Estruturas de controle](#estruturas-de-controle)
        - [Variáveis globais](#variáveis-globais)
        - [Idioma e padronização](#idioma-e-padronização)
    - [Boas práticas em Pull Requests](#boas-práticas-em-pull-requests)
        - [Padrão dos nomes dos PRs](#padrão-dos-nomes-dos-prs)
        - [Uso de labels](#uso-de-labels)
        - [Padrão de mensagem de commit](#padrão-de-mensagem-de-commit)
    - [Test Driven Development](#test-driven-development)
    - [Produtividade](#produtividade)
        - [Alias](#alias)
            - [Exemplo 1](#exemplo-1)
            - [Exemplo 2](#exemplo-2)
            - [Exemplo 3](#exemplo-3)
            - [Exemplo 4](#exemplo-4)
        - [ctrl + r](#ctrl--r)
        - [Refactor](#refactor)

<!-- /MarkdownTOC -->


# Regras atuais
Essas são regras definidas para guiar nossos projetos de uma forma padronizada, afim de manter qualidade e consistência em toda a empresa.

As regras não foram criadas para impôr preferências pessoais de quaisquer membros da equipe.

Como consequência das regras serem usadas para melhorar o trabalho, qualidade e consistência, elas podem ser mudadas, caso uma maneira mais interessante e produtiva apareça, portanto, não são absolutas. Caso tenha sugestões para melhoras de nosso processo, basta entrar em contato e iremos todos discutir em conjunto.

Todos os padrões devem ser seguidos conforme orientado em cada um, para qualquer dúvida, sinta-se a vontade para fazer perguntas no chat da empresa ou enviando e-mail para: joaop AT simbioseventures DOT com

## Versioning e Branching

O modelo que devemos usar para desenvolver nossos projetos e organizar os repositórios é o Git Flow.  

O modelo Git Flow é descrito em detalhes nesse link, é necessário ler e entender ele por completo:  
http://nvie.com/posts/a-successful-git-branching-model/

Para auxiliar a seguir esse modelo, iremos usar a ferramenta git flow, segue um guia rápido para instalação e uso dessa ferramenta:  
http://danielkummer.github.io/git-flow-cheatsheet/index.pt_BR.html

Descrição mais detalhada da ferramenta:  
https://github.com/nvie/gitflow

### Padronização dos nomes dos branches
Para manter a organização dos repositórios de forma consistentes entre todos os projetos, devemos aplicar o padrão seguinte (nos baseamos [nesta padronização](https://deepsource.io/blog/git-branch-naming-conventions/)):

- **Production releases branch:** `master`
- **Development branch:** `develop`
- **Feature branches:** `feature/123-nome-da-feature`
- **Tests branches:** `tests/123-nome-do-teste-ou-pacote`
- **Fixbugs branches:** `fixbug/123-bug-sendo-resolvido`
- **Release branches:** `release/x.x.x`

Obs.: Note que os números representam os IDs das tarefas sendo desenvolvidas
## Boas práticas de programação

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

## Boas práticas em Pull Requests
### Padrão dos nomes dos PRs
Os nomes dos PRs devem ser compostos por uma frase sucinta de até 120 caracteres que resuma bem qual funcionalidade está sendo adicionada ou qual bug está sendo resolvido naquele Pull Request. Abaixo você pode visualizar exemplos de um nome ruim e de um bom nome para determinado PR. 

```
// RUIM
feature/create a new tool to the API query flow

// BOM
Create a SQL parser method on the data access flow
```

### Uso de labels
Nos repositórios da Simbiose é uma regra que sejam definidas labels em seu PR, para facilitar a identificação do status do seu trabalho. Isso ajuda o revisor a compreender o que ele deve ou não revisar e também dá uma visibilidade para toda a equipe sobre o andamento de cada atividade definida. Abaixo você pode ver cada label possível de ser adicionada em um PR separada em dois grupos: tipo e estado. Portanto, todo PR deve conter uma label de cada grupo definido.

Tipo do PR:
- **Bug**: informa que o PR foi criado para a resolução de um bug do sistema;
- **Feature**: informa que o PR foi criado para adicionar uma nova funcionalidade ou melhorar alguma já existente;
- **Test**: informa que o PR foi criado para adicionar, corrigir ou melhorar testes existentes no sistema;
- **Documentation**: informa que o PR foi criado para adicionar alguma documentação necessária no código;

Estado do PR:
- **Changes Requested**: informa que o PR foi revisado e algumas mudanças foram requisitadas;
- **In progress**: informa que o PR ainda possui trabalho em desenvolvimento;
- **Ready**: informa que o trabalho executado no PR está finalizado e pode ser revisado;
- **Temporary**: informa que o PR é temporário e será deletado quando não estiver sendo mais usado;
- **Waiting**: informa que o PR depende de outra tarefa para que seja mergeado;

### Padrão de mensagem de commit

A motivação de ter um padrão de mensagem advém da necessidade de reler as mesmas para entender o que aconteceu recentemente em um repositório a um nível mais granular.

O padrão de commit que será seguido está disponível online em [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#specification). 

Para toda mensagem de commit deve-se definir um dos prefixos abaixo:
- **Feat**: add translation method to 
- **Fix**: solve bug on insertion flow
- **Test**: add test for replication message
- **Docs**: add parameter on query docstring

Outro ponto importante é a língua na qual essas mensagens estão escritas, que deve ser a mesma que o projeto usa, no nosso caso sempre o inglês. O padrão é explicitar claramente e de maneira unitária o que foi alterado naquele commit como `Feat: add core data replication structure`.

Exemplos:
```bash
# RUIM
I have changed the data replication structure

# BOM
Feat: add core data replication structure
```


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
