Informações retiradas do artigo [Solid State Optimization](https://www.baeldung.com/linux/solid-state-drive-optimization).

Os SSDs devem ser formatados com o sistema de arquivos `f2fs`, que é desenhado para tirar vantagem das características do SSD, pra isso instala o pacote `f2fs-tools`.

No arquivo `/etc/fstab`, o SSD deve ser montado com a opção `noatime`.

É recomendado, uma vez por semana, rodar o comando `sudo fstrim -av` para otimização de espaço (liberação de blocos não utilizados). Todos os dispositivos que suportam trim são afetados.

O pop já tem um serviço semanal para isso. Verifica o status com `systemctl status fstrim.timer`. Se estiver desligado, liga com `sudo systemctl enable --now fstrim.timer`.






Install `sysfsutils`.

```bash
echo "block/sdX/queue/scheduler = deadline" >> /etc/sysfs.conf
```

Verifica se o sistema reconheceu SSD

```bash
for f in /sys/block/sd?/queue/rotational; do printf "$f is "; cat $f; done
```

O resultado será algo como:

```bash
/sys/block/sda/queue/rotational is 1
/sys/block/sdb/queue/rotational is 1
/sys/block/sdc/queue/rotational is 0   <=== Only this is SSD!
```

- Verifica sucesso do deadline

```bash
for f in /sys/block/sd?/queue/scheduler; do printf "$f is "; cat $f; done
```

O resultado será algo como:

```bash
/sys/block/sda/queue/scheduler is noop deadline [cfq]
/sys/block/sdb/queue/scheduler is noop deadline [cfq]
/sys/block/sdc/queue/scheduler is noop [deadline] cfq  <== That is!
```
