Índice:

1. [Pré-requisitos](#pré-requisitos)
1. [Ferramentas](#ferramentas)
   1. [Uso corrente](#uso-corrente)
   1. [Game Engine](#game-engine)
   1. [Outros](#outros)
   1. [Arte, Modelagem, etc.](#arte-modelagem-etc)
   1. [Barra de busca do synaptics](#barra-de-busca-do-synaptics)
   1. [Edição de imagens](#edição-de-imagens)
   1. [Fontes](#fontes)
   1. [Spotify](#spotify)
1. [Empacotamentos](#empacotamentos)
   1. [AppImage](#appimage)
   1. [Snap](#snap)
   1. [Flatpack](#flatpack)
1. [Ferramentas de Desenv](#ferramentas-de-desenv)
1. [Emuladores e Jogos](#emuladores-e-jogos)
   1. [Mapeador de teclado para joystick](#mapeador-de-teclado-para-joystick)
   1. [PCSXr](#pcsxr)

## Pré-requisitos

```bash
sudo dpkg --add-architecture i386
sudo apt install intel-microcode amd64-microcode firmware-realtek firmware-misc-nonfree
```

## Ferramentas

### Uso corrente

```bash
sudo apt install gnome-system-tools dirmngr rar net-tools gparted gnome-disk-utility deepin-screenshot nautilus-dropbox menulibre filezilla nixnote2 kpat
```

* gnome-system-tools: Ferramentas de administração do gnome.
* dirmngr: Requisito para outros pacotes funcionarem.
* rar
* net-tools: Ferramentas de rede.
* gparted: Particionamento de disco.
* gnome-disk-utility
* deepin-screenshot: Captura de tela.
* nautilus-dropbox: Dropbox integrado no nautilus.
* menulibre: Editor de menus.
* filezilla: Ftp client.
* nixnote2: Cliente evernote.
* kpat: Jogos de cartas.
* heimer: mapa mental (sudo snap install heimer)

### Game Engine

* Unity 3D: Paga, tem para linux.
* Godot

### Outros

* shutter: Captura de tela. (Foi removido do debian por não atualizar a versão do pyton).
* acetoneiso: Gravador de iso's.
* wps-office: Pacote office free.
* bum: Bootup manager.
* uget: Gerenciador de downloads.
* TestDisk: Recuperar partições.
* PhotoRec: Recuperar arquivos apagados.
* MUMBLE: Voice chat (Team speak)
* keybase: Messager
* Xournal: Notas manuais, rascunho.
* antiMicroX: Mapeador de teclado e controle.

### Arte, Modelagem, etc.

* CINELERRA: Edição de vídeo (adobe premiere)
* shotcut: Edição de vídeo. Mais simples que o cine.
* Audacity: Editor de áudio.
* Inkscape: Opção ao adobe ilustrator.
* Freecad: Programa de cad.
* BLENDER: Modelagem 3D.
* >>>> [Krita](https://krita.org/en/): painting program. (photoshop, ilustrator)
* Scribus: page layout program (pagemaker)
* ImageMagic: command line tool para manipulação de imagens.
* Shotwell: photo manager.
* [RawTherapee](https://rawtherapee.com/): Photo editor para iniciantes. Open source.

### Barra de busca do synaptics

```bash
sudo apt install apt-xapian-index
sudo update-apt-xapian-index -vf
```

### Edição de imagens

```bash
sudo apt install imagemagick
sudo apt install nautilus-image-converter
nautilus -q
```

usa com botão direito na imagem no nautilus

### Fontes

```bash
sudo apt-get install fonts-freefont-ttf ttf-mscorefonts-installer ttf-bitstream-vera fonts-dejavu-extra fonts-liberation mathematica-fonts fonts-mathjax-extras fonts-stix
```

Instala a ferramenta `typecatcher` para instalar fontes do google.

```bash
sudo add-apt-repository ppa:andrewsomething/typecatcher
sudo apt update
sudo apt install typecatcher
```

Para instalar as fontes para o WPS office:

* `git clone https://github.com/iamdh4/ttf-wps-fonts.git`
* Rode o script `install.sh` como sudo.
* Apague o diretório criado peo clone.

### Spotify

* Instale os seguintes pacotes essenciais:

```bash
sudo apt install curl wget apt-transport-https dirmngr gdebi
```

* Adicione o repositório do programa em `/etc/apt/sources.list`:

```bash
deb http://repository.spotify.com stable non-free
```

* Ative a chave pública do repositório:

```bash
curl -sS https://download.spotify.com/debian/pubkey_0D811D58.gpg | sudo apt-key add -
```

* Instale o Spotify:

```bash
sudo apt update
sudo apt install spotify-client
```

## Empacotamentos

### AppImage

É uma aplicação linux empacotada com todas as dependências, para rodar em qq sistema linux.

Para usar:

1. Baixar o .AppImage.
1. Marcá-lo como executável.
1. Executar o .AppImg.

### Snap

```bash
sudo apt install snapd
```

Pesquisar pacote

```bash
snap search <search string>
```

Inslatar pacotes snap com:

```bash
sudo snap install <pacote>
```

Rodar programa instalado com:

```bash
snap run <pacote>
```

Listar pacotes instalados

```bash
snap list
```

Listar pacotes com atualização

```bash
snap refresh --list
```

Remover pacote

```bash
snap remove <pacote>
```

### Flatpack

O exemplo abaixo mostra a instalação do citra.

```bash
sudo apt install flatpak
sudo apt install gnome-software-plugin-flatpak
sudo flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
sudo flatpak remote-add --if-not-exists kdeapps --from https://distribute.kde.org/kdeapps.flatpakrepo
sudo flatpak install flathub org.kde.Platform//5.11
flatpak --user install https://flatpak.citra-emu.org/citra-nightly.flatpakref
flatpak run org.citra.citra-nightly
```

## Ferramentas de Desenv

* gitg: Clente GIT.
* jdraw: Desenhador de ícones (java).
* screenruler ou kruler: Régua para medir tela.
* squirrel sql: Disparador de queries (java).
* razorsql: Administração de banco (java).
* Pencil: Prototipador wireframe (Download .deb na páina oficial).
* StarUML: Modelagem UML (Download .imgapp na página oficial).
* Calligra: Desenhador de fluxos (no unstable).

## Emuladores e Jogos

* zsness: -> Emulador de Superness.
* visualboyadvance: Emulador de GBA.
* visualboyadvance-gtk: Interface para o vba.
* mGBA: Emulador de game boy advance (mgba-qt e mgba-sdl).
* citra: Emulador de 3DS (Instala vis flatpack - veja instruções mais abaixo).
* desmume: Emulador de DS.

### Mapeador de teclado para joystick

```bash
sudo add-apt-repository ppa:mdeguzis/libregeek
sudo apt update
sudo apt install antimicro
```

### PCSXr

Emulador de play 1

Instala o emulador.

```bash
sudo apt install pcsxr
```

Copia as bios de `~/Instaladores/consoles/PSX/BIOS` para `~/.pcsxr/bios`

Configura em `Configuração >> Extensões e BIOS`.

* usa a BIOS 7001
* Em misc seleciona `Scanlines, unfiltered mdecs`.
