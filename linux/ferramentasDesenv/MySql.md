## Instalação

Faça o download do configurador do repositório apt do site mysql.

Instale o pacote deb com o `dpkg` e depois rode:

```bash
sudo apt update
sudo apt install mysql-server
sudo apt-get install mysql-workbench
```

## Serviço

Impedir que mysql rode com o boot

```bash
sudo update-rc.d mysql disable
```

Comandos de inicialização

```bash
sudo service mysql status
sudo service mysql stop
sudo service mysql start
```

## Mover Diretório de Dados de Lugar

Verifica onde está o diretório atual:

```bash
$ mysql -u root -p
mysql> select @@datadir;
```

Deve mostrar algo como:

```bash
+-----------------+
| @@datadir       |
+-----------------+
| /var/lib/mysql/ |
+-----------------+
1 row in set (0.00 sec)
```

Para o serviço mysql

Copia o diretorio

```bash
sudo rsync -av /var/lib/mysql /opt
```

Renomeia o diretório original para evitar problemas

```bash
sudo mv /var/lib/mysql /var/lib/mysql.bak
```

Edita o arquivo de configuração do my sql

```bash
sudo gedit /etc/mysql/mysql.conf.d/mysqld.cnf
```

ou

```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Acha a entrada `datadir=` e altera para o novo local

```yaml
datadir=/opt/mysql
```

Restarta o server

Verifica se o server achou o novo diretório

```bash
$ mysql -u root -p
mysql> select @@datadir;
```

Apaga o diretório antigo

```bash
sudo rm -Rf /var/lib/mysql.bak
```

Restarta o server mais uma vez por garantia.

## Desinstalação

```bash
sudo apt remove --purge mysql-server mysql-client mysql-common -y
sudo apt autoremove -y
sudo apt autoclean
```

Lembra de apagar o diretório de dados se ele não estiver no lugar padrão.
