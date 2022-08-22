Nesta página:

1. [Instalador de pacotes](#instalador-de-pacotes)
1. [Inserir chave de repositório](#inserir-chave-de-repositório)
1. [Listar todos os discos do sistema](#listar-todos-os-discos-do-sistema)
1. [Listar todos os dispositivos montados](#listar-todos-os-dispositivos-montados)
1. [Atribuir sudo](#atribuir-sudo)
1. [Verificar disco](#verificar-disco)
1. [I/O](#io)
1. [Mudar o Owner](#mudar-o-owner)
1. [Alterar o Mapeamento das Pastas de Sistema](#alterar-o-mapeamento-das-pastas-de-sistema)
1. [Criar Links Simbólicos](#criar-links-simbólicos)
1. [Resolução da Tela](#resolução-da-tela)

## Instalador de pacotes

Forçar reinstalação de um pacote

```bash
sudo apt install --reinstall <pacote>
```

Instalar pacotes sugeridos

```bash
sudo apt install --install-suggest <pacote>
```

Forçar o `DPKG` a sobrescrever um arquivo instalado por outro pacote

```bash
sudo apt install -o Dpkg::Options::="--force-overwrite" <pacote>
```

Instala pacode `.deb`:

```bash
sudo dpkg -i <<pacote>>
```

Se o pacote ficou desconfigurado por falta de alguma dependência:

```bash
sudo apt -f install
```

## Inserir chave de repositório

```bash
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys <<chave>>
```

ou

```bash
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys EEA14886
```

## Listar todos os discos do sistema

```bash
sudo fdisk -l
```

## Listar todos os dispositivos montados

```bash
df -h
```

## Atribuir sudo

```bash
sudo adduser andre sudo
```

## Verificar disco

Em caso de falha de inicialização, roda:

```bash
e2fsck -y /dev/device com pau
```

## I/O

Para verificar o que está comendo io

```bash
sudo iotop
```

## Mudar o Owner

```bash
chown -R <usuário>:<grupo> <arquivo ou pasta>
```

## Alterar o Mapeamento das Pastas de Sistema

Vá em `~/.config/user-dirs.dirs` e altere o caminho das pastas.

Será necessário reinicializar a seção do usuário após a alteração.

## Criar Links Simbólicos

`ln -s <pasta origem> <pasta destino>`

## Resolução da Tela

Depois de rodar um jogo velho, tipo dosbox ou similar, que altere a resolução para valores muito pequenos para os padrões atuais, tais jogos não voltam a resolução para o padrão configurado em seu desktop. Para voltar a resolução rode o comando:

```bash
xrandr -s 0
```

Caso o jogo seja rodado via um script sh, insira esse comando no final do script.
