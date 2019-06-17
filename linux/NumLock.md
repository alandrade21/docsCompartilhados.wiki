Verifique quem é o display manager:

```bash
sudo cat /etc/X11/default-display-manager
```

Vai listar algo como `/usr/sbin/gdm3`.

Instala o `numlockx`.

```bash
sudo apt install numlockx
```

Vai na pasta `/etc/gdm3` (ou a do display manager) e procura o script de inicialização.

Cola o texto abaixo no início do arquivo

```bash
if [ -x /usr/bin/numlockx ]; then
   exec /usr/bin/numlockx on
fi
```
