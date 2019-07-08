1. [Verificando Versão Instalada](#verificando-versão-instalada)
1. [Desinstalação](#desinstalação)
1. [Instalação](#instalação)
1. [Senha Primeiro Acesso](#senha-primeiro-acesso)
1. [Impedindo Start Automático](#impedindo-start-automático)
1. [Serviço](#serviço)
1. [Mover Diretório de Dados de lugar](#mover-diretório-de-dados-de-lugar)
1. [Preparar servidor para acesso remoto](#preparar-servidor-para-acesso-remoto)

## Verificando Versão Instalada

```bash
dpkg -l | grep postgres
```

## Desinstalação

```bash
sudo apt remove --purge <lista de pacotes>
```

## Instalação

Adiciona no sources.list

```bash
deb http://apt.postgresql.org/pub/repos/apt/ stretch-pgdg main
```

Importar a chave do repositório

```bash
sudo wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
```

Instalação:

```bash
sudo apt update
sudo apt install postgresql-11
sudo apt install pgadmin4
```

## Senha Primeiro Acesso

```bash
sudo passwd postgres
su postgres
psql -c "ALTER USER postgres WITH PASSWORD 'nova_senha'" -d template1
```

## Impedindo Start Automático

Abra o arquivo `/etc/postgresql/11/main/start.conf` e troque a entrada `auto` por `manual`.

## Serviço

```bash
sudo pg_ctlcluster 11 main status
sudo pg_ctlcluster 11 main stop
sudo pg_ctlcluster 11 main start
```

## Mover Diretório de Dados de Lugar

Confere o lugar atual

```bash
$ sudo -u postgres psql
postgres=# SHOW data_directory;
```

vai aparecer algo como

```bash
       data_directory
------------------------------
/var/lib/postgresql/11/main
(1 row)
```

Saia do console postgres

```bash
postgres=# \q
```

Para o postgres

```bash
sudo systemctl stop postgresql@11-main
sudo systemctl status postgresql@11-main
```

Copia a pasta

```bash
sudo rsync -av /var/lib/postgresql /opt/
```

Renomeia a antiga, por segurança

```bash
sudo mv /var/lib/postgresql/11/main /var/lib/postgresql/11/main.bak
```

Abra o arquivo /etc/postgresql/11/main/postgresql.conf e altere o diretório.

Reinicia o server

```bash
sudo systemctl start postgresql@11-main
sudo systemctl status postgresql@11-main
sudo pg_ctlcluster 11 main start
sudo pg_ctlcluster 11 main status
```

Verifica a configuração

```bash
$ sudo -u postgres psql
postgres=# SHOW data_directory;
postgres=# \q
```

Remove o diretório anterior

```bash
sudo rm -Rf /var/lib/postgresql/11/main.bak
```

## Preparar Servidor para Acesso Remoto

edite /etc/postgresql/11/main/postgresql.conf e localize a entrada listen_addresses e descomente-a. Configure-a para: `listen_addresses = '*'`

Edite o arquivo /etc/postgresql/11/main/pg_hba.conf e altere a entrada host all para: `host all all 0.0.0.0/0 md5`

Reinicie o servidor.
