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
