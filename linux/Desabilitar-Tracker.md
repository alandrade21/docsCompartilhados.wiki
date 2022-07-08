O tracker é um indexador de buscas que consome muito recurso do sistema.

A maneira mais efetiva de desabilitar o tracker é via terminal. Rode o comando:

```bash
systemctl --user mask tracker-miner-fs.3 tracker-store.service tracker-miner-fs.service tracker-miner-rss.service tracker-extract.service tracker-miner-apps.service tracker-writeback.service
```

Para reabilitar o tracker, rode:

```bash
systemctl --user unmask tracker-store.service tracker-miner-fs.service tracker-miner-rss.service tracker-extract.service tracker-miner-apps.service tracker-writeback.service
```

Outras maneiras que não se mostraram efetivas:

Global:

* vá para `/etc/xdg/autostart/` e edite todos os arquivos `.desktop` que contenham tracker.
* adicione `Hidden=true` no final do arquivo.

Para desabilitar em um usuário:

* vá para o diretório `~/.config/autostart` (ou crie-o caso não exista).
* crie um arquivo `.desktop` para os arquivos `.desktop` citados acima que vc quer desligar.
* O conteúdo desses arquivos deve ser o seguinte:

```yaml
[Desktop Entry]
Encoding=UTF-8
Name=Tracker
Hidden=true
```

Finalmente, é possível desligar a pesquisa no menu de configuração do Gnome, na opção pesquisa.
