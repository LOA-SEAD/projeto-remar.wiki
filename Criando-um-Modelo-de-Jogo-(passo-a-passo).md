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

Todos os modelos de jogos integrados à plataforma REMAR devem conter um processo de customização (representado pelo arquivo **process.json**). Um processo é composto por diversas tarefas (tasks), que por sua vez possuem uma ou mais saídas (outputs). As saídas (outputs) representam arquivos, presentes no código-fonte do jogo, que durante o processo de customização, são substituídos com o objetivo de se adequarem aos diferentes conteúdos e/ou necessidades. Para maiores informações, acesse o [Manual de Desenvolvedor REMAR](https://github.com/LOA-SEAD/projeto-remar/blob/master/Template/Manual.pdf).

No caso desse tutorial, iremos alterar os campos "name", "uri" e as "tasks":
