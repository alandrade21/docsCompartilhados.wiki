## APT

Proxy da instalação fica em `/etc/apt/apt.conf`. Algo como:

```txt
Acquire::http::Proxy "http://usuario:senha@proxy:porta/";
```

## Wget

Arquivo `/etc/wgetrc`:

```yaml
use_proxy = on
http_proxy = http://usuario:senha@proxy:porta/
https_proxy = http://usuario:senha@proxy:porta/
ftp_proxy = http://usuario:senha@proxy:porta/
```

## Profile
Arquivo `.profile` na raiz do home directory.

```bash
export http_proxy="http://usuario:senha@proxy:porta/"
export https_proxy="http://usuario:senha@proxy:porta/"
export ftp_proxy="http://usuario:senha@proxy:porta/"
```

## NPM

Arquivo `/root/.npmrc`.

```yaml
proxy = http://usuario:senha@proxy:porta/
https-proxy = http://usuario:senha@proxy:porta/
```

Arquivo `.npmrc` na raiz do home directory.

```yaml
proxy = http://usuario:senha@proxy:porta/
https-proxy = http://usuario:senha@proxy:porta/
```

## Caracteres Especiais na Senha

Caso haja um caractere especial na senha, dependendo do caractere especial escolhido, as configurações acima podem quebrar. Assim, a tabela abaixo fornece o código que deve ser colocado no lugar dos caracteres especiais nos arquivos de configuração de proxy:

| Caractere | Código |
|-----------|--------|
|    @      |  %40   |
|    :      |  %3A   |
|    !      |  %21   |
|    #      |  %23   |
|    $      |  %24   |
