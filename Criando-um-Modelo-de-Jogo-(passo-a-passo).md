O Projeto REMAR contém um projeto **Template** no repositório que pode ser utilizado como base para novos modelos de jogos. Esse passo a passo aconselha que novos modelos de jogos utilizem o projeto **Template** como base.

Para isso, o primeiro passo é clonar o repositório do Projeto REMAR colocando o seguinte comando no terminal:

    git clone https://github.com/LOA-SEAD/projeto-remar.git

Caso você não tenha o GIT instalado em sua máquina, basta instalá-lo utlizando o comando:

    sudo apt-get install git

Após a clonagem do repositório, é possível encontrar o projeto **Template** na pasta raiz:

 ![Localização do projeto Template](https://user-images.githubusercontent.com/2916159/32781201-505a5946-c92b-11e7-958c-80fc830acb40.png)

Podemos copiar todo seu conteúdo para uma pasta com o nome do novo modelo (como exemplo utilizaremos **Demo**):

    cd projeto-remar
    cp -r Template Demo

No diretório **Demo/web-app/remar/** podemos encontrar o arquivo **process.json** que possui a seguinte estrutura:

 ![Estrutura do process.json](https://user-images.githubusercontent.com/2916159/32783996-b9e0f97a-c934-11e7-9b02-18c1c9e7a662.jpg)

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
Estas tarefas tem, então, a responsabilidade de implementar as atividades de customização que são previstas no respectivo jogo. Elas devem uma **interface web** (associada ao controlador), de forma que as informações de cada customização sejam informadas. Além isso precisam **criar os outputs** customizados e **enviá-los à plataforma REMAR**, para que ele produza e publique uma nova.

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