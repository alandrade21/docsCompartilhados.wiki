## Redirect de Áudio

Find number of sound cards present in your machine

```bash
cat /proc/asound/cards
```

How to get card manufacture details using `lspci` command.

```bash
lspci -v | grep -i audio
```

 ou

```bash
alsamixer
```

Para redirecionar o mic para a saída

```bash
pactl load-module module-loopback latency_msec=1
```

Retorna um número. Para parar o redirecionamento faz

```bash
pactl unload-module n
```

Onde n é o número retornado pelo comando de load.
