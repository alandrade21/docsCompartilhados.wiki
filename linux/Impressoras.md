## L355 epson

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
