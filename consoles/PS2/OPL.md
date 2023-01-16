OPL pode ser encontrado em:

* [ps2-home](https://www.ps2-home.com/forum/viewforum.php?f=13)
* [github](https://github.com/ps2homebrew/Open-PS2-Loader)

Informações sobre OPL:

* [HardLevel Open PS2 Loader tag](https://hardlevel.com.br/category/open-ps2-loader/)
* [Como atualzar OPL](https://www.youtube.com/watch?v=2PeivX4Swfo)
* [Como instalar OPL do zero](https://www.youtube.com/watch?v=aPRK2aV2_Og)

## Atualizando OPL

1. Baixe e descompacte a nova versão do OPL e renomeie o ELF (`OPNPS2LD-v1.1.0.ELF`) para `BOOT.ELF`.
1. Pegue um pendrive formatado como `fat 32` e crie uma pasta `APPS` na raiz.
1. Dentro da pasta `APPS` crie uma pasta para o novo OPL e copie o `BOOT.ELF` do passo 1 para ela.
1. Na pasta do OPL do passo anterior, crie um arquivo chamado `title.cfg` com o seguinte conteúdo:

   ```properties
   title=OPLupdate
   boot=BOOT.ELF
   ```

1. Será necessário utilizar o `uLaunchELF`. Ele pode ser encontrado nos seguintes lugares:
   * [ps2-home](https://www.ps2-home.com/forum/viewtopic.php?t=3542)
   * [github](https://github.com/ps2homebrew/wLaunchELF)
1. Baixe o `uLaunchELF` ELF e copie-o para uma nova pasta do pendrive, dentro da pasta `APPS`.
1. Na pasta criada no passo anterior, crie um arquivo chamado `title.cfg` com o seguinte conteúdo:

   ```properties
   title=uLaunchELF
   boot=BOOT.ELF
   ```

1. Coloque o pendrive no PS2 e de boot via versão antiga do OPL. Para enxergar os apps no pendrive pode ser necessário fazer as seguintes configurações no OPL (apertando `select`):
   * USB start mode em AUTO
   * APP start mode em AUTO
1. Rode o uLaunchELF a partir da aba apps do OPL do PS2. O pendrive é o dispositivo massX no ule.
1. Caso o OPL dê boot pelo memory card (dispositivo mc1 ou mc2 no ule usando a opção DEV1 do matrix), copie o `BOOT.ELF` da nova versão do pendrive para a pasta BOOT do memory card (sobrescrevendo o arquivo).
1. Caso o OPL dê boot pelo HD (dispositivo hdd0 no ule usando a opção DEV2 do matrix), copie o `BOOT.ELF` da nova versão do pendrive para a partição `__boot` do HD. Nesse caso será necessário renomear o `BOOT.ELF` para `boot.elf` (apagando o arquivo antigo).

Se a versão do OPL for muito antiga, pode ser que ele não reconheça os arquivos `title.cfg`. Nesse caso será necessário utilizar um arquivo `conf_apps.cfg` na raiz do pendrive com um conteúdo similar a:

```properties
uLaunchELF=mass0:/APPS/ule/BOOT.ELF
OPL-v1.1.0=mass0:/APPS/opl-v.1.1.0/BOOT.ELF
```

Cada entrada segue o formato `nome-app=local-ELF`.
