## Teclado

### Redragon Valheim Mecânico

* Fn + Arrow Up: Aumenta brilho.
* Fn + Arrow Down: Diminui brilho.
* Fn + Ins [M]: Trocar o modo de iluminação. 9 modos. Modo 4 é tudo aceso.
* Fn + Win: Desliga/liga tecla win.

## Xbox Controller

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

## Roteadores

### Vivo

Logar em `http://192.168.15.1/padrao`

Usuário: `support`
Senha: (ver etiqueta embaixo do aparelho - mesma de admin)

Acessar `http://192.168.15.1/saveconf.htm`

Salve o arquivo de configuração. Abra no editor de texto.

Altere as seguintes linhas:

De:

```xml
<V N="ENABLE_ADVANCE_PAGE" V="0x0"/>
```

Para:

```xml
<V N="ENABLE_ADVANCE_PAGE" V="0x1"/>
```

De:

```xml
<V N="PADRAO_WIFI_ONLY" V="0x1"/>
```

Para:

```xml
<V N="PADRAO_WIFI_ONLY" V="0x0"/>
```

Salve o arquivo e faça o upload.

Acesse novamente `http://192.168.15.1/padrao`

As configurações devem estar desbloqueadas.

Ps. Caso realize alguma configuração errada basta resetar para as configurações de fábrica (segurar por 5s botão de restet atrás do modem).

## Impressoras

### L355 epson

O primeiro passo é instalar o driver da impressora (epson-inkjet-printer-201207w_1.0.0-1lsb3.2_amd64.deb):

```bash
sudo dpkg -i epson-inkjet-printer-201207w_1.0.0-1lsb3.2_amd64.deb
sudo apt-get install -f
```

Após a instalação, a impressora deve aparecer no aplicativo de configuração de impressoras do operacional.

O passo seguinte é fazer a instalação dos drivers do scanner.

agora há um script .sh que automatiza essa instalação. Antes rodava:

```bash
sudo dpkg -i iscan*deb
```

Vá no roteador e configure um ip dhcp estático para a impressora.

Vá para a pasta `/etc/sane.d/`

Edite o arquivo `epkowa.conf` e acrescento o ip da impressora.

Use o `iscan` (instalado com os drivers) para escanear.
