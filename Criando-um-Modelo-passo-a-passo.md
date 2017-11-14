O Projeto REMAR contém um projeto Template no repositório que pode ser utilizado como base para novos Modelos. Esse passo a passo aconselha que novos Modelos sejam iniciados do projeto Template.

Para isso, o primeiro passo é clonar o repositório do Projeto REMAR colocando o seguinte comando no terminal:

    git clone https://github.com/LOA-SEAD/projeto-remar.git

Caso você não tenha o GIT instalado em sua máquina, basta instala-lo utlizando o comando:

   sudo apt-get install git

Após a clonagem do repositório, é possível encontrar o projeto Template na pasta raiz:

 ![Localização do projeto Template](https://user-images.githubusercontent.com/2916159/32781201-505a5946-c92b-11e7-958c-80fc830acb40.png)

Podemos copiar todo seu conteúdo para uma pasta com o nome do novo modelo (como exemplo usaremos Demo):

    cd projeto-remar
    cp -r Template Demo

