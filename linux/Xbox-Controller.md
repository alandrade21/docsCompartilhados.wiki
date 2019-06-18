Para a Steam:

```bash
sudo apt install libsdl2-2.0
```

Outra opção:

Instalar os drivers:

```bash
sudo apt install --install-recommends jstest* joystick xboxdrv
```

Garantir que o xpad do kernel não seja carregado:

```bash
echo "blacklist xpad" | sudo tee -a /etc/modprobe.d/blacklist.conf
sudo rmmod xpad  # unload module if already loaded
```

Rodar o driver:

```bash
sudo xboxdrv
```

Configurar o controle dentro da steam, nas opções do modo big picture.
