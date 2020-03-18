## Openvpn

Instala com:

```bash
sudo apt install openvpn
```

Não tem gui. Instala também:

```bash
sudo apt install network-manager-openvpn network-manager-openvpn-gnome
```

Roda com:

```bash
sudo openvpn --config <<caminho para arquivo .ovpn>>
```

## VPN Conab

A Conab fornece um arquivo de configuração para OpenVPN (arquivo .ovpn) e um conjunto de chaves para criptografia do tráfego de rede. O arquivo de configuração deve ser colocado no mesmo diretório dos arquivos de chave, e esse caminho deve ser passado para o OpenVPN.

Para resolver os nomes da rede interna, a seguinte configuração deve ser colocada no arquivo `/etc/resolv.conf`.

```txt
nameserver 10.1.0.58
domain conab.gov.br
```
