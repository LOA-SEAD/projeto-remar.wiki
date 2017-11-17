Este documento descreve os passos necessários para criar um novo modelo de jogo a ser integrado à plataforma **REMAR**.

O Projeto REMAR contém um projeto **Template** no repositório que pode ser utilizado como base para novos modelos de jogos. Esse passo a passo aconselha que novos modelos de jogos utilizem o projeto **Template** como base.

## Clone do repositório:

Para isso, o primeiro passo é clonar o repositório do Projeto REMAR colocando o seguinte comando no terminal:

    git clone https://github.com/LOA-SEAD/projeto-remar.git

Caso você não tenha o GIT instalado em sua máquina, basta instalá-lo utlizando o comando:

    sudo apt-get install git

## Cópia:

Após a clonagem do repositório, é possível encontrar o projeto **Template** na pasta raiz:

 ![Localização do projeto Template](https://user-images.githubusercontent.com/2916159/32781201-505a5946-c92b-11e7-958c-80fc830acb40.png)

Podemos copiar todo seu conteúdo para uma pasta com o nome do novo modelo (como exemplo utilizaremos **Demo**):

    cd projeto-remar
    cp -r Template Demo
    rm Demo/Manual.pdf Demo/README.md

## Configuração:

Abra os seguintes arquivos e realize as seguintes configurações:

### application.properties

No arquivo **application.properties**, substitua o nome da aplicação. Ou seja, substitua
```properties
app.name = Template
```
por
```properties
app.name = Demo
```

### Config.groovy

No arquivo **grails-app/conf/Config.groovy**, substitua o contexto da aplicação. Ou seja, substitua

```properties	
grails.app.context = "/TemplateName"
```
por
```properties
grails.app.context = "/demo" (há duas ocorrências no arquivo) 
```

### DataSource.groovy
   
No arquivo **grails-app/conf/DataSource.groovy**, substitua a *url* do acesso ao banco de dados. Ou seja, substitua

```properties
url = "jdbc:mysql://localhost/TemplateName"
```
por
```properties
url = "jdbc:mysql://localhost/demo" (há 3 ocorrências no arquivo)
```

### main.gsp

No arquivo **grails-app/views/layouts/main.gsp**, substitua a *uri* da aplicação. Ou seja, substitua
```html
<link type="text/css" rel="stylesheet" href="/TemplateName/css/materialize.css" media="screen,projection"/>
<script type="text/javascript" src="/TemplateName/js/materialize.min.js"></script>
```
por

```html
<link type="text/css" rel="stylesheet" href="/demo/css/materialize.css" media="screen,projection"/>
<script type="text/javascript" src="/demo/js/materialize.min.js"></script>
```
### env.properties

Por fim, é necessário editar o arquivo **grails-app/conf/env.properties**. Este é um arquivo que contém as principais variáveis de ambiente utilizadas, para a definição, por exemplo, dos acessos ao banco de dados da plataforma em questão.

```properties
dataSource_remar.username=root
dataSource.dbHost=mongodb
dataSource.password=root
dataSource_remar.password=root
dataSource.url=jdbc\:mysql\://mysql/demo
dataSource_remar.url=jdbc\:mysql\://mysql/remar
dataSource.username=root
```

Nele são definidos o usuário e senha do banco de dados, sua *url* de acordo com a porta em uso e outros dados atrelados à este aspecto de armazenamento de dados por parte da aplicação.


# Definição dos pontos de customização

Assim, podemos agora começar a modelar o nosso exemplo, que se baseará, de uma aplicação *demo* web em que o conteúdo pode ser customizado (**conjunto de frases** e a **imagem de fundo**). O link para download do código-fonte base (HTML, Javascript etc), é o seguinte: [código-fonte](https://drive.google.com/file/d/1YO2mu7IXHqu7mn2Nd5p-MKOEAKVxoQ9e/view?usp=sharing). O código-fonte base necessita ser copiado para a pasta **Demo/web-app/remar/source**.

Todos os modelos de jogos integrados à plataforma REMAR devem conter um processo de customização (representado pelo arquivo **process.json**). Um processo é composto por diversas tarefas (*tasks*), que por sua vez possuem uma ou mais saídas (*outputs*). As saídas (*outputs*) representam arquivos, presentes no código-fonte do jogo, que serão substituídos durante o processo de customização. Para maiores informações sobre o conteúdo do arquivo **process.json**, acesse o [Manual de Desenvolvedor REMAR](https://github.com/LOA-SEAD/projeto-remar/blob/master/Template/Manual.pdf).

As tarefas são implementados como controladores Grails e possuem a responsabilidade pela implementação das atividades de customização previstas em um jogo. Ou seja, é responsabilidade das tarefas:

* disponibilizar uma interface web (visões associadas ao controlador) para que as informações associadas a cada customização prevista sejam informadas;

* criar os outputs customizados; e

* enviar os outputs à plataforma REMAR para que este produza e publique uma nova
instância customizada do jogo.

Dessa forma, definiremos, no diretório **Demo/web-app/remar/**, o arquivo **process.json** que possui a seguinte estrutura:
```
{
    "name": "Demo",
    "uri": "demo",
    "version": 1,
    "tasks": [
        {
            "name": "Banco de Frases",
            "uri": "phrase",
            "description": "Criar/editar/selecionar frases para o demo.",
            "type": "text_database",
            "dependencies": null,
            "outputs": [
                {
                    "name": "frases.json",
                    "type": "json",
                    "path": "json"
                }
            ]
        },
        {
            "name": "Imagem de Fundo",
            "uri": "theme",
            "description": "Criar/editar/selecionar imagem (background) para o demo.",
            "type": "image",
            "dependencies": null,
            "optional": true,
            "outputs": [
                {
                    "name": "bg.png",
                    "type": "image",
                    "path": "img"
                }
            ]
        }
    ],
    "outputs": [
        "web"
    ],
    "vars": {
        "width": 1280,
        "height": 720
    }
}
```
Conforme pode-se observar, o processo de customização, representado pelo arquivo **process.json**, é composto por 2 tarefas (sendo 1 opcional). Cada tarefa (controlador discutido na próxima seção) é responsável pela implementação das
atividades de customização previstas (**conjunto de frases** e a **imagem de fundo**).

# Desenvolvimento da aplicação web

Feito isso, é hora de gerar o controlador (*controller*) e as visões (*views*) para administrar o jogo, de acordo com a classe de domínio (*domain class*) em questão. Essa classe de domínio deve ser criada dentro da pasta `grails-app/domain`.

Assim, para que os arquivos sejam gerados com base nesta classe de domínio, basta procedermos com o seguinte comando:

    grails generate-all *domain class*