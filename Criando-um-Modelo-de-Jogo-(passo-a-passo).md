Este documento descreve os passos necessários para criar um novo modelo de jogo a ser integrado à plataforma **REMAR**.

# Template -- base para novos modelos de jogos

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

	app.name=Template

por

	app.name=Demo


### Config.groovy

No arquivo **grails-app/conf/Config.groovy**, substitua o contexto da aplicação. Ou seja, substitua
	
	grails.app.context = "/TemplateName"

por

	grails.app.context = "/demo" (há duas ocorrências no arquivo) 

### DataSource.groovy
   
No arquivo **grails-app/conf/DataSource.groovy**, substitua a *url* do acesso ao banco de dados. Ou seja, substitua

	url = "jdbc:mysql://localhost/TemplateName"

por

	url = "jdbc:mysql://localhost/demo" (há 3 ocorrências no arquivo)

### main.gsp

No arquivo **grails-app/views/layouts/main.gsp**, substitua a *uri* da aplicação. Ou seja, substitua

	<link type="text/css" rel="stylesheet" href="/TemplateName/css/materialize.css" media="screen,projection"/>
	<script type="text/javascript" src="/TemplateName/js/materialize.min.js"></script>

por

	<link type="text/css" rel="stylesheet" href="/demo/css/materialize.css" media="screen,projection"/>
	<script type="text/javascript" src="/demo/js/materialize.min.js"></script>

# Definição dos pontos de customização

No diretório **Demo/web-app/remar/** podemos encontrar o arquivo **process.json** que possui a seguinte estrutura:
```json
{
    "name": "TemplateName",
    "uri": "templatename",
    "version": 1,
    "tasks": [
        {
            "name": "Task Template 1",
            "uri": "tasktemplate1",
            "description": "Description of task template 1.",
            "type": "text_database",
            "dependencies": null,
            "outputs": [
                {
                    "name": "tasktemplate.json",
                    "type": "json",
                    "path": ""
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
Todos os modelos de jogos integrados à plataforma REMAR devem conter um processo de customização (representado pelo arquivo **process.json**). Um processo é composto por diversas tarefas (*tasks*), que por sua vez possuem uma ou mais saídas (*outputs*). As saídas (*outputs*) representam arquivos, presentes no código-fonte do jogo, que serão substituídos durante o processo de customização. Para maiores informações sobre o conteúdo do arquivo **process.json**, acesse o [Manual de Desenvolvedor REMAR](https://github.com/LOA-SEAD/projeto-remar/blob/master/Template/Manual.pdf).

Um tipo de tarefa (*task*) que pode ser ilustrada, é por exemplo a criação de um banco de questões para o jogo, tal como o código ilustrado a seguir:
```json
"tasks": [
    {
        "name": "Banco de Questões",
        "uri": "question",
        "description": "Criar/editar/selecionar um banco de questões para o jogo.",
        "type": "text_database",
        "dependencies": null,
        "outputs": [
            {
                "name": "palavras.json",
                "type": "json",
                "path": "json"
            }
        ]
    }
]
```
Estas tarefas têm, então, a responsabilidade de implementar as atividades de customização que são previstas no respectivo jogo. Elas devem uma **interface web** (associada ao controlador), de forma que as informações de cada customização sejam informadas. Além isso precisam **criar os outputs** customizados e **enviá-los à plataforma REMAR**, para que ele produza e publique uma nova.

Assim, podemos agora começar a modelar o nosso exemplo, que se baseará, de forma adaptada de um jogo, no gerenciamento de **frases** e **imagens de fundo**, em um exemplo simples. O link para download do código-fonte base, que seria equivalente ao código equivalente HTML, Javascript e demais dependências do jogo, é o seguinte: [código-fonte](https://drive.google.com/file/d/1YO2mu7IXHqu7mn2Nd5p-MKOEAKVxoQ9e/view?usp=sharing)

Assim, teremos duas *tasks* a serem desenvolvidas, que são o **Banco de Frases** e o **Banco de Imagens**.

Primeiramente, definindo o Banco de Frases, de acordo com os exemplos abordados anteriormente:

```json
{
	"name": "Banco de Frases",
	"uri": "phrase",
	"description": "Criar/editar/selecionar frases para o exemplo.",
	"type": "text_database",
	"dependencies": null,
	"outputs": [
		{
			"name": "frases.json",
			"type": "json",
			"path": "json"
		}
	]
}
```

Feito isso, podemos definir também a *task* do Banco de Imagens:
```json
{
	"name": "Banco de Imagens",
	"uri": "image",
	"description": "Criar/editar/selecionar imagens para o exemplo",
	"type": "image",
	"dependencies": null,
	"outputs": [
		{
			"name": "backgrounds.png",
			"type": "image",
			"path": "imgs"
		}
	]
}
```
O próximo passo é editar o arquivo **env.properties**. Este é um arquivo que contém as principais variáveis de ambiente utilizadas, para a definição, por exemplo, dos acessos ao banco de dados da plataforma em questão.

```properties
#auto generated from REMAR's env.properties
#Mon Jul 24 15:46:37 BRT 2017
dataSource_remar.username=root
dataSource.dbHost=localhost
dataSource.password=root
dataSource_remar.password=root
dataSource.url=jdbc\:mysql\://localhost\:3306/TemplateName
dataSource_remar.url=jdbc\:mysql\://localhost\:3306/remar
dataSource.username=root
```

Nele são definidos o usuário e senha do banco de dados, sua *url* de acordo com a porta em uso e outros dados atrelados à este aspecto de armazenamento de dados por parte da aplicação.

Feito isso, é hora de gerar o controlador (*controller*) e as visões (*views*) para administrar o jogo, de acordo com a classe de domínio (*domain class*) em questão. Essa classe de domínio deve ser criada dentro da pasta `grails-app/domain`.

Assim, para que os arquivos sejam gerados com base nesta classe de domínio, basta procedermos com o seguinte comando:

    grails generate-all *domain class*