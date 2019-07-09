## Instalação

```bash
curl -s https://brave-browser-apt-release.s3.brave.com/brave-core.asc | sudo apt-key --keyring /etc/apt/trusted.gpg.d/brave-browser-release.gpg add -

source /etc/os-release

echo "deb [arch=amd64] https://brave-browser-apt-release.s3.brave.com/ $UBUNTU_CODENAME main" | sudo tee /etc/apt/sources.list.d/brave-browser-release-${UBUNTU_CODENAME}.list

sudo apt update

sudo apt install brave-keyring brave-browser
```

A versão mais nova de Ubuntu baseada no debian 9 é a `artful`, segundo [essa referência](https://askubuntu.com/questions/445487/what-debian-version-are-the-different-ubuntu-versions-based-on).

Antes de rodar o browser, rode:

```bash
sudo sysctl kernel.unprivileged_userns_clone=1
```

### Referência

* <https://support.brave.com/hc/en-us/articles/360018666072-How-do-I-install-Brave-on-Linux-using-the-terminal->
