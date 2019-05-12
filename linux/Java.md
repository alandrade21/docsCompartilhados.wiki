## Instalando Java Oracle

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
javac -versio
```

### Desinstalando

Verifique a versão instalada:

```bash
sudo dpkg --list | grep -i jdk
```

Desisntale:

```bash
sudo apt purge oracle-java8-installer
sudo apt autoremove
```

Verifique a desinstalação:

```bash
sudo dpkg --list | grep -i jdk
```

Ao final, remova o repositório PPA.
