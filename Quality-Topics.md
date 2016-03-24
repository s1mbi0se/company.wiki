# Table of Contents
<!-- MarkdownTOC autolink=true bracket=round depth=4 -->

- [Regras atuais](#regras-atuais)
    - [Versioning e Branching](#versioning-e-branching)
        - [Padronização](#padronização)
        - [Ferramenta git flow](#ferramenta-git-flow)
            - [Nota sobre a inicialização](#nota-sobre-a-inicialização)
            - [GUI](#gui)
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

### Padronização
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


# Pautas Futuras
- Organização de tarefas (trello, asana, pivotal, etc)
- Planejamento de tarefas (dificuldade e tempo)
- Padrão de documentação
- Padronização de código (nas várias linguagens)

# Pautas sugeridas pela equipe

- Exemplo 1

