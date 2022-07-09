Nesta página:

1. [Primeiras instalações e configurações](#primeiras-instalações-e-configurações)
1. [Passos Seguintes](#passos-seguintes)

## Primeiras instalações e configurações

Habilita plataforma i386

```bash
sudo dpkg --add-architecture i386
```

No Debian é necessário instalar firmware e micro códigos do `contrib non-free`. Isso não é necessário no pop.

```bash
sudo apt install intel-microcode amd64-microcode firmware-realtek firmware-misc-nonfree
```

Ferramentas de uso geral

```bash
sudo apt install gnome-system-tools dirmngr rar net-tools gparted gnome-disk-utility nautilus-dropbox menulibre filezilla nixnote2 kpat gnome-tweaks shutter vlc
```

* gnome-system-tools: Ferramentas de administração do gnome.
* dirmngr: Requisito para outros pacotes funcionarem.
* rar
* net-tools: Ferramentas de rede.
* gparted: Particionamento de disco.
* gnome-disk-utility
* nautilus-dropbox: Dropbox integrado no nautilus.
* menulibre: Editor de menus.
* filezilla: Ftp client.
* nixnote2: Cliente evernote.
* kpat: Jogos de cartas.
* gnome-tweaks: Ferramenta de configuração e ajustes do gnome.
* shutter: Captura de tela.
* vlc: player de vídeo.

Abra a ferramenta de discos. Selecione as partições que estão em SSDs e configure os parâmetros de montagem, acrescentando os seguintes modificadores: `noatime,nodiratime,relatime,`.

Instala as seguintes extensões Gnome:

* [Audio Output Switcher by adaxi](https://extensions.gnome.org/extension/751/audio-output-switcher/).
* [Lock Keys by kazimieras.vaina](https://extensions.gnome.org/extension/36/lock-keys/)
* [Proxy Switcher by flannable](https://extensions.gnome.org/extension/771/proxy-switcher/)
* [Toggle Night Light by cansozbir](https://extensions.gnome.org/extension/3933/toggle-night-light/)
* [Tweaks & Extensions in System Menu by philippetroin](https://extensions.gnome.org/extension/1653/tweaks-in-system-menu/)

Instala o synaptic e configura sua barra de busca:

```bash
sudo apt install synaptic apt-xapian-index
sudo update-apt-xapian-index -vf
```

Ferramenta para edição de imagem no nautilus:

```bash
sudo apt install imagemagick
sudo apt install nautilus-image-converter
nautilus -q
```

Usa com botão direito na imagem no nautilus

Instala fontes:

```bash
sudo apt-get install fonts-freefont-ttf ttf-mscorefonts-installer ttf-bitstream-vera fonts-dejavu-extra fonts-liberation fonts-mathjax-extras fonts-stix
```

Se o audio estiver com interferência e estalos:

1. `sudo mkdir /etc/pipewire/`
1. `sudo cp /usr/share/pipewire/client.conf /etc/pipewire/`
1. `sudo cp /usr/share/pipewire/pipewire-pulse.conf /etc/pipewire/`
1. `sudo gedit /etc/pipewire/client.conf`
   1. No gedit, procura a entrada `resample.quality`.
   1. Remove o `#` da frente dela.
   1. Troca o valor de 4 para 10 (ou 15, mas 15 gasta mais processamento de acordo com [essa página](https://wiki.archlinux.org/title/PipeWire#Sound_quality_(resampling_quality)).
1. sudo gedit /etc/pipewire/pipewire-pulse.conf
   1. Repete os 3 passos internos do item anterior.
1. `systemctl --user stop pipewire-pulse.socket && systemctl --user stop pipewire-pulse.service`
1. `systemctl --user start pipewire-pulse.socket && systemctl --user start pipewire-pulse.service`

## Passos Seguintes

1. [Desabilite o Tracker](Desabilitar-Tracker)
1. Configure o estado do [NumLock](NumLock)
1. Instale e configure o [Samba](Samba)
1. Instale e configure o keePassX
1. Configura o acesso ao github:
   1. Verifica se há uma SSH key gerada em [https://github.com/settings/keys]. Se não houver, o guia de geração está em [https://docs.github.com/pt/authentication/connecting-to-github-with-ssh].
   1. Verifique se o ssh gerado já está na máquina. O guia está em [https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys].
   1. Adicione o SSH ao agente do operacional. O guia está em [https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#adding-your-ssh-key-to-the-ssh-agent].
1. Instala o Calibre de [https://calibre-ebook.com/pt/download_linux].
