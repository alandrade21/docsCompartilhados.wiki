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

Inserir chave de um ppa no repositório APT (trocar o último elemento do comando abaixo pela chave a ser inserida)

```bash
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys EEA14886
```

## Inserir chave de repositório

```bash
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys <<chave>>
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
