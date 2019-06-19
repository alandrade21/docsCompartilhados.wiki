No pós install, loga como root e roda `update` e `upgrade`.

Os próximos passos são executados com a conta root.

## config do hostname

Como root:

```bash
echo "alandrade21.eti.br" > /etc/hostname
hostname -F /etc/hostname
```

testa a mudança com o comando `hostname`.

```bash
nano /etc/hosts
```

Coloca o ip do servidor e o hostname na terceira entrada desse arquivo.

## Configurando o locale

Como root:

Verifica as variáveis de ambiente

```bash
env | grep LANG
```

Troca a lang

```bash
export LANG=pt_BR.UTF-8
```

Configura o locale

```bash
dpkg-reconfigure locales
```

Pode ser necessário um boot.

## Configurando timezone

Como root:

```bash
dpkg-reconfigure tzdata
```

testa com `date`

## Criação de novo usuário

Como root:

```bash
adduser andre
adduser andre sudo
```

Nesse ponto faz o logon como o novo usuário.

## Cópia de segurança de sources.list

Como novo usuário criado:

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bkp
```

## Verificar serviços de rede

Como novo usuário criado:

```bash
sudo apt-get install net-tools
sudo netstat -tulpn
```

## TOMCAT 8

Como novo usuário criado:

Instalação:

```bash
sudo apt install tomcat8 tomcat8-docs tomcat8-admin
```

Administração do serviço:

```bash
sudo systemctl start tomcat8
sudo systemctl stop tomcat8
sudo systemctl restart tomcat8
sudo systemctl status tomcat8
```

diretório do tomcat `/var/lib/tomcat8`.

Edite o arquivo `/var/lib/tomcat8/tomcat-users.xml` e acrescente as linhas abaixo para ser capaz de usar o console de administração via browser:

```xml
<role rolename="manager-gui"/>
<role rolename="admin-gui"/>
<user username="username" password="password" roles="manager-gui,admin-gui"/>
```

Reinicie o servidor.

Só lembre que isso é um risco de segurança.

## Redirecionar tráfego da 80 para 8080

Como novo usuário criado:

```bash
sudo apt-get install iptables-persistent
iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
```

Verifica com

```bash
iptables -t nat -L
```

o resultado é algo como

```bash
REDIRECT   tcp  --  anywhere             anywhere            tcp dpt:http redir ports 8080
```

Para desfazer:

```bash
iptables -t nat -D PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
```

Para salvar:

```bash
sudo iptables-save  > /etc/iptables/rules.v4
```

## Conectando via Filezilla

usar porta 22
