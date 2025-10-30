Nesta página:

- [Instalador de pacotes](#instalador-de-pacotes)
- [Inserir chave de repositório](#inserir-chave-de-repositório)
- [Listar todos os discos do sistema](#listar-todos-os-discos-do-sistema)
- [Listar todos os dispositivos montados](#listar-todos-os-dispositivos-montados)
- [Atribuir sudo](#atribuir-sudo)
- [Verificar disco](#verificar-disco)
- [I/O](#io)
- [Mudar o Owner](#mudar-o-owner)
- [Alterar o Mapeamento das Pastas de Sistema](#alterar-o-mapeamento-das-pastas-de-sistema)
- [Criar Links Simbólicos](#criar-links-simbólicos)
- [Resolução da Tela](#resolução-da-tela)
- [Versão do Console](#versão-do-console)
- [Diretório atual no console.](#diretório-atual-no-console)
- [Limpar tela](#limpar-tela)
- [Converter WEBP em PNG](#converter-webp-em-png)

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

Para corrigir o problema:

```bash
fsck -p /dev/device com pau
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

## Versão do Console

O console padrão (bourne again shell) é o `/bin/bash`.

`/bin/bash --version` informa a versão do bash.

## Diretório atual no console.

`pwd` informa o diretório atual com base na raiz do sistema.

## Limpar tela

`clear` limpa a tela.

## Converter WEBP em PNG

É necessário ter o pacote `webp` instalado.

```bash
sudo apt install webp
```

Rode o comando

```bash
dwebp <arquivo webp> -o <arquivo png>
```
