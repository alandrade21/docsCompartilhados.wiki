Adiciona a seguinte entrada no `sources.list`:

```txt
deb http://www.deb-multimedia.org bullseye main non-free
```

Roda os comandos abaixo:

```bash
sudo apt update oAcquire::AllowInsecureRepositories=true
sudo apt install deb-multimedia-keyring
sudo apt update
sudo apt dist-upgrade
```

A lista de comandos abaixo era utilizada antes do `apt-key` ser descontinuado:

```bash
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 5C808C2B65558117
sudo apt install deb-multimedia-keyring
sudo apt update
sudo apt dist-upgrade
```
