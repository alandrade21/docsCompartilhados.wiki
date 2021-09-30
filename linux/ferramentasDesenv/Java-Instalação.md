## Índice

1. [Instalando Open JDK](#instalando-open-jdk)
   1. [Instalando versões antigas da OpenJDK](#instalando-versões-antigas-da-openjdk)
1. [Instalando Java Oracle](#instalando-java-oracle)

## Instalando Open JDK

Se o Java da Oracle estiver instalado, é necessário desinstalá-lo primeiro. Caso ele tenha sido instalado pelo pacote `oracle-java8-installer` (não existe mais) ou similares, o processo de instalação está documentado nesta página, na seção [Desinstalando o Pacote oracle-java8-installer](#desinstalando-o-pacote-oracle-java8-installer).

Para instalar o open jdk 11:

```bash
sudo apt install openjdk-11-jdk
```

Para trocar a versão default do java:

```bash
sudo update-alternatives --config java
```

Esse comando vai listar todas as versões instaladas para você escolher qual usar.

Para configurar a variável de ambiente `JAVA_HOME` é necessário alterar o arquivo `/etc/environment`:

```bash
sudo su
echo "JAVA_HOME=JAVA_HOME=$(readlink -f /usr/bin/java | sed "s:bin/java::")" >> /etc/environment
source /etc/environment
exit
```

O código acima configura a variável com base no link simbólico utilizado pelo sistema de alternativas.

Para verificar o conteúdo da variável de ambiente `JAVA_HOME`, use o comando `echo $JAVA_HOME`.

### Outras Libs

```bash
sudo apt-get install libcanberra-gtk-module
```

### Instalando versões antigas da OpenJDK

Adicione o repositório da AdoptOpenJDK:

```bash
wget -qO - https://adoptopenjdk.jfrog.io/adoptopenjdk/api/gpg/key/public | sudo apt-key add -
sudo add-apt-repository --yes https://adoptopenjdk.jfrog.io/adoptopenjdk/deb/
```

Instale a versão desejada:

```bash
sudo apt update
sudo apt install adoptopenjdk-8-hotspot
```

Para trocar a versão default do java:

```bash
sudo update-alternatives --config java
```

Esse comando vai listar todas as versões instaladas para você escolher qual usar.

## Instalando Java Oracle

Baixe o JDK na [página da Oracle](https://www.oracle.com/java/technologies/javase-downloads.html). Será necessário ter uma conta. Nas versões mais novas, já há um instalador `.deb`. Versões muito antigas (7 para trás) precisam ser baixadas da seção `java archives`.

### Instalando via arquivo compactado

Descompacte o arquivo com o comando:

```bash
sudo tar -zxvf jdk-8u251-linux-x64.tar.gz -C /usr/lib/jvm/
```

Faça um update alternatives:

```bash
sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.8.0_251/bin/java 3
sudo update-alternatives --install /usr/bin/javac javac /usr/lib/jvm/jdk1.8.0_251/bin/javac 3
```

Escolha a verão default do operacional:

```bash
sudo update-alternatives --config java
sudo update-alternatives --config javac
```

Verifique a versão do java:

```bash
java -version
```

### Instalando via .deb

### Métodos antigos

**Este processo de instalação está depreciado por restrições de licença da Oracle.**

Para a instalação do Java Oracle, devemos remover o OpenJDK.

```bash
sudo apt remove --purge openjdk-*
```

Agora, vamos instalar o Java Oracle (JDK 8).

```bash
echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu xenial main" | sudo tee -a /etc/apt/sources.list
echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu xenial main" | sudo tee -a /etc/apt/sources.list
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys EEA14886
```

Se der problema no último comando, rode:

```bash
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886
```

A partir da java 10 o repositório muda para:

```bash
sudo add-apt-repository ppa:linuxuprising/java
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys EA8CACC073C3DB2A
```

Após adicionar os repositórios e a key, atualize a lista de pacotes:

```bash
sudo apt update
```

Instale o JDK 8.

```bash
sudo apt install oracle-java8-installer
```

Após o término, verifique a instalação.

```bash
java -version
javac -version
```

#### Desinstalando o Pacote oracle-java8-installer

Verifique a versão instalada:

```bash
sudo dpkg --list | grep -i jdk
```

Desinstale:

```bash
sudo apt purge oracle-java8-installer
sudo apt autoremove
```

Verifique a desinstalação:

```bash
sudo dpkg --list | grep -i jdk
```

Ao final, remova o repositório PPA.
