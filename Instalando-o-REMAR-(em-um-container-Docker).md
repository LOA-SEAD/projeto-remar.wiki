Este documento descreve os passos necessários para instalar e configurar uma versão do **REMAR** em ambiente de produção utilizando um container **Docker**. Na descrição do passo a passo desse documento foi utilizado uma máquina rodando **Ubuntu 16.04 LTS**. Porém acredita-se que esses passos possam ser replicados em outros ambientes pois o Docker possibilita o empacotamento de uma aplicação ou ambiente inteiro dentro de um container, e a partir desse momento o ambiente inteiro torna-se portável para qualquer outro Host que contenha o Docker instalado.

**Nota**: `<SENHA>` deve ter o mesmo valor em todos os comandos utilizados (ou seja, a senha do usuário `admin` no REMAR, do `root` no Tomcat/MySQL/MongoDB deve ser a mesma).

# Instalação das dependências

## Atualização do Ubuntu
```
sudo apt-get update

sudo apt-get upgrade
```

## Instalação do Java e Git
```
sudo add-apt-repository ppa:webupd8team/java

sudo apt-get update

sudo apt-get -y install git zip oracle-java8-installer oracle-java8-set-default
```
## Configuração do JAVA_HOME
```
sed -i '$ a export JAVA_HOME=/usr/lib/jvm/java-8-oracle' ~/.bashrc
```
## Instalação do Grails
```
curl -s get.sdkman.io | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install grails 2.4.5
```
## Instalação do Docker

Tutorial de instalação do Docker: https://www.digitalocean.com/community/tutorials/como-instalar-e-usar-o-docker-no-ubuntu-16-04-pt
```
sudo apt-get update && sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D

sudo apt-add-repository 'deb https://apt.dockerproject.org/repo ubuntu-xenial main' && sudo apt-get update

sudo apt-get install -y docker-engine

sudo systemctl status docker
```
Para verificar se a instalação está ok:
```
docker --version
```
## Instalação do Docker Compose

Os passos aqui apresentados são baseados nos passos presentes no tutorial disponível em https://docs.docker.com/compose/install/
```
sudo -i

<root> curl -L https://github.com/docker/compose/releases/download/1.12.0/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose

<root> exit

sudo chmod +x /usr/local/bin/docker-compose
```
Para verificar se a instalação está ok:
```
docker-compose --version
```
=======================================
Instalação do Docker Convoy

https://github.com/rancher/convoy
=======================================

wget https://github.com/rancher/convoy/releases/download/v0.5.0/convoy.tar.gz

tar xvzf convoy.tar.gz

sudo cp convoy/convoy convoy/convoy-pdata_tools /usr/local/bin/

sudo mkdir -p /etc/docker/plugins/

sudo bash -c 'echo "unix:///var/run/convoy/convoy.sock" > /etc/docker/plugins/convoy.spec'

truncate -s 100G data.vol

truncate -s 1G metadata.vol

(para verificar os já configurados: sudo losetup -a)

sudo losetup /dev/loop5 data.vol

sudo losetup /dev/loop6 metadata.vol

sudo convoy daemon --drivers devicemapper --driver-opts dm.datadev=/dev/loop5 --driver-opts dm.metadatadev=/dev/loop6


Adicione a seguinte chave GPG pública do MongoDB e adicione-o a lista de pacotes disponíveis no `apt-get`:
```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927
echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list
```

Adicione o PPA da Oracle:
```
sudo add-apt-repository ppa:webupd8team/java
```
Execute o script de setup do Node.js:
```
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
```
Instale as seguintes dependências:
```
sudo apt-get update
sudo apt-get -y install git zip mysql-server mongodb-org nodejs oracle-java8-installer oracle-java8-set-default ant wget curl 
sudo npm install --global electron-packager
```
_A senha informada ao instalador do MySQL deve respeitar a nota presente no começo deste artigo._

Crie a database `REMAR` no MySQL: 
```
mysql -uroot -p -e "create database remar"
```
Crie um usuário `root` no MongoDB e ative a autenticação:
```
mongo admin --eval "db.createUser({user: 'root', pwd: '<SENHA>', roles: [{role: 'root', db: 'admin'}]});"
sudo sh -c '(echo "security:"; echo "  authorization: enabled";) >> /etc/mongod.conf'
sudo service mongod restart
```
Crie as pastas `/dev-tools`e `/srv`, e obtenha as permissões necessárias para escrita/leitura:
```
sudo mkdir -p /dev-tools /srv
sudo chown $(whoami) /dev-tools /srv
```

Baixe o Tomcat `v7.0.77`:
```
cd /srv
wget http://ftp.unicamp.br/pub/apache/tomcat/tomcat-7/v7.0.77/bin/apache-tomcat-7.0.77.zip
unzip apache-tomcat-7.0.77.zip
mv apache-tomcat-7.0.77 tomcat && rm apache-tomcat-7.0.77.zip
chmod +x tomcat/bin/catalina.sh
```

Crie um usuário `root` no arquivo `/srv/tomcat/conf/tomcat-users.xml`: 
```
<user username="root" password="<SENHA>" roles="tomcat, manager-gui, admin-script, admin-gui, manager-script, manager-jmx"/>
```
Edite o arquivo `/srv/tomcat/conf/server.xml` para alterar a URIEncoding:
```
<Connector port="8080" protocol="HTTP/1.1"
              connectionTimeout="20000"
              redirectPort="8443" URIEncoding="UTF-8"/>
```

Baixe o Android SDK e instale os pacotes necessários:
```
cd /dev-tools
wget https://dl.google.com/android/android-sdk_r24.4.1-linux.tgz
tar -zxvf android-sdk_r24.4.1-linux.tgz
mv android-sdk-linux/ android && rm android-sdk_r24.4.1-linux.tgz
android/tools/android update sdk --no-ui --filter tools,platform-tools,build-tools-25.0.2,android-22
cd android/build-tools
ln -s 25.0.2 current
```

Baixe o crosswalk:
```
cd /dev-tools
wget https://download.01.org/crosswalk/releases/crosswalk/android/stable/12.41.296.9/crosswalk-12.41.296.9.zip
unzip crosswalk-12.41.296.9.zip 
mv crosswalk-12.41.296.9 crosswalk && rm crosswalk-12.41.296.9.zip 
chmod +x crosswalk/make_apk.py
```

Clone o repositório do REMAR:
```
cd /srv
git clone https://github.com/loa-sead/projeto-remar source
```
Sincronize com o repositório do código-fonte dos jogos:
```
cd source
git submodule init
git submodule update --recursive
```

Crie o arquivo `/srv/source/ProjetoREMAR/grails-app/conf/env.properties` de acordo com o seu ambiente:
```
users.password=<SENHA>
dataSource.username=USERNAME_MYSQL_MONGO
dataSource.password=<SENHA>
recaptchaSecret=RECAPTCHA_SECRET
sendGridApiKey=SENDGRID_API_KEY
```
_A key do reCAPTCHA você pode obter gratuitamente [neste link](https://www.google.com/recaptcha/intro/index.html)._

_A key do SendGrid você pode obter gratuitamente criando uma conta em https://sendgrid.com_

Crie o arquivo `/srv/source/ProjetoREMAR/grails-app/conf/env-dspace.properties` de acordo com o seu ambiente:
```
dspace.mainCommunityId=<ID da comunidade REMAR no DSpace>
dspace.restUrl=<URL do REST do DSpace>
dspace.jspuiUrl=<URL do JSPui do DSpace>
dspace.email=<email(login) do DSpace>
dspace.password=<password do login informado>
```

Instale o Grails 2.4.5: 
```
curl -s get.sdkman.io | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install grails 2.4.5
```

Compile o REMAR e copie o `.war` para a pasta `webapps` do tomcat:
```
cd /srv/source/ProjetoREMAR
grails war
cp target/*.war /srv/tomcat/webapps/ROOT.war
```

Remova os aplicativos padrões que acompanham o Tomcat:
```
cd /srv/tomcat/webapps
rm -r docs examples ROOT
```

Redirecione todo o tráfego da porta `80` para a `8080` adicionando as seguintes linhas ao arquivo `/etc/rc.local`:
```
iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to 8080
iptables -t nat -A OUTPUT -o lo -p tcp --dport 80 -j REDIRECT --to-port 8080
```

Inicialize o Tomcat:
```
cd /srv/tomcat

=======================================
Atualização do Ubuntu
=======================================
sudo apt-get update

sudo apt-get upgrade

=======================================
Instalação do Java e Git
=======================================

sudo add-apt-repository ppa:webupd8team/java

sudo apt-get update

sudo apt-get -y install git zip oracle-java8-installer oracle-java8-set-default

=======================================
Configurar JAVA_HOME
=======================================

sed -i '$ a export JAVA_HOME=/usr/lib/jvm/java-8-oracle' ~/.bashrc

=======================================
Instalação do Grails
=======================================

curl -s get.sdkman.io | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install grails 2.4.5

=======================================
Instalação do Docker

https://www.digitalocean.com/community/tutorials/como-instalar-e-usar-o-docker-no-ubuntu-16-04-pt
=======================================

sudo apt-get update && sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D

sudo apt-add-repository 'deb https://apt.dockerproject.org/repo ubuntu-xenial main' && sudo apt-get update

sudo apt-get install -y docker-engine

sudo systemctl status docker

docker --version

=======================================
Instalação do Docker Compose

https://docs.docker.com/compose/install/
=======================================

sudo -i

<root> curl -L https://github.com/docker/compose/releases/download/1.12.0/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose

<root> exit

sudo chmod +x /usr/local/bin/docker-compose

docker-compose --version

=======================================
Instalação do Docker Convoy

https://github.com/rancher/convoy
=======================================

wget https://github.com/rancher/convoy/releases/download/v0.5.0/convoy.tar.gz

tar xvzf convoy.tar.gz

sudo cp convoy/convoy convoy/convoy-pdata_tools /usr/local/bin/

sudo mkdir -p /etc/docker/plugins/

sudo bash -c 'echo "unix:///var/run/convoy/convoy.sock" > /etc/docker/plugins/convoy.spec'

truncate -s 100G data.vol

truncate -s 1G metadata.vol

(para verificar os já configurados: sudo losetup -a)

sudo losetup /dev/loop5 data.vol

sudo losetup /dev/loop6 metadata.vol

sudo convoy daemon --drivers devicemapper --driver-opts dm.datadev=/dev/loop5 --driver-opts dm.metadatadev=/dev/loop6

=======================================
Clone do repositório REMAR
=======================================

git clone https://github.com/LOA-SEAD/projeto-remar.git

=======================================
Docker-Compose
=======================================

mkdir volume_docker_remar electron_docker

*LEMBRAR DO MANAGER NO volume_docker_remar*

cd projeto-remar/Docker

Alterar o arquivo .env (usuário e senha) (caso queira)

sudo docker-compose up

=======================================
Compilação Projeto REMAR
=======================================

cd projeto-remar

git submodule init
git submodule update --recursive

criar o arquivo ProjetoREMAR/grails-app/conf/env.properties baseado no env-template.properties

grails clean

grails war

sudo cp target/SanjaRunner-0.1.war  ~/volume_docker_remar/SanjaRunner.war

(REMAR): cp target/ProjetoREMAR-0.1.war ~/volume_docker_remar/ROOT.war

==========================================
ENTRAR EM UM DOCKER
========================================
sudo docker exec -it docker_remar_1 bash

(Para o MySQL)
mysql --host=mysql -uroot -proot
ctrl+D para desconectar (mysql e docker)
bin/catalina.sh start
```