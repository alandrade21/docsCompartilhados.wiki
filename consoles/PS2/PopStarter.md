A maneira de rodar jogos de PS1 via OPL no PS2 é utilizando o **POPS** (*PlayStation One Portable Station* - ou SLBB-00001), que é um emulador de PS1 oficial da Sony para PS2. O **POPSTARTER** é um lançador para o POPS, que facilita a integração do POPS com o OPL.

Nesta página:

1. [Convertendo .cue + .bin para .vcd](#convertendo-cue--bin-para-vcd)
1. [Instalando o PopStarter no HD interno do PS2](#instalando-o-popstarter-no-hd-interno-do-ps2)
1. [Instalando Rodando Jogos de PS1 com PopStarter via OPL](#instalando-e-rodando-jogos-de-ps1-com-popstarter-via-opl)
   1. [Instalando Jogos](#instalando-jogos)
   1. [Rodando Jogos](#rodando-jogos)
   1. [IGR no PopStarter](#igr-no-popstarter)
1. [Jogos Multi Disco no PopStarter](#jogos-multi-disco-no-popstarter)
   1. [Compartilhando os VMC's](#compartilhando-os-vmcs)
   1. [Trocando os Discos](#trocando-os-discos)

## Convertendo .cue + .bin para .vcd

O PopStarter só reconhece jogos no formato VCD.

Antes de começar o processo de conversão, verifique se o jogo é compatível com POPS na [lista de compatibilidade](https://docs.google.com/spreadsheets/d/1ERB4SIXTTgsUCqOcoRPIseh2jnRfZWnGITOd_qz7s8E/edit#gid=0), publicada pelo [PSX Place](https://www.psx-place.com/threads/popstarter.19139/).

Para a conversão, é necessário utilizar o `cue2pops`. Para Linux ele pode ser baixado da [PS2-home](https://www.ps2-home.com/forum/viewtopic.php?t=2133). Há um repositório no [github](https://github.com/makefu/cue2pops-linux) com o código fonte, mas o repositório não é do desenvolvedor original.

`cue2pops` não consegue trabalhar com um .cue que faça referência a vários arquivos .bin. Para juntar esse formato em apenas um par de .cue .bin é necessário utilizar o `binmerge`.

`binmerge`, um script python, pode ser encontrado no [github](https://github.com/putnam/binmerge).

1. Caso o .cue faça referência a vários .bin, converta para apenas um par .cue .bin com o `binmerge`:

   ```bash
   ./binmerge -o <pasta de saída> <arquivo_cue> <base_name>
   ```

   Por exemplo, se os arquivos originais estiverem na pasta `./cue`, e a pasta de saída for a própria `./`, um exemplo de comando fica:
  
   ```bash
   ./binmerge -o . ./cue/Resident_Evil_2.cue Resident_Evil_2
   ```

1. Converta o par .cue .bin para o formato vcd com o `cue2pops`:

   ```bash
   ./cue2pops <arquivo_cue>
   ```

   Por exemplo:

   ```bash
   ./cue2pops Resident_Evil_2.cue
   ```

  No linux, é necessário que o .cue faça referência ao caminho absoluto do arquivo .bin. Basta abrir o .cue com um editor de texto e acrescentar o caminho absoluto ao node do .bin.

  Caso isso não seja feito, o seguinte erro será retornado:

  ```bash
  Error: Cannot find Resident_Evil_2.bin that is linked to the cue sheet

  NOTE: If you\'re using Linux environment, just edit the full path of bin file in the cue sheet
  ```

## Instalando o PopStarter no HD interno do PS2

Primeiro é necessário baixar os binários do POPS. Eles podem ser baixados da página do [hard level](https://hardlevel.com.br/tudo-sobre-popstarter-converta-jogos-de-ps1-para-o-formato-vcd/) ou de um repositório [github](https://github.com/AnimMouse/POPS-binaries).

Também serão necessários os binários do PopStarter, que podem ser baixados do [PSX Place](https://www.psx-place.com/threads/popstarter.19139/).

1. Em um pendrive formatado como fat32, crie as pastas `APPS` e `POPS`.
1. Baixe os binários do POPS do lugar indicado no topo desta secção e copie os arquivos `POPS.ELF`, `IOPRP252.IMG`, `IGR_BG.TM2`, `IGR_NO.TM2` e `IGR_YES.TM2` para a pasta POPS do pendrive.
1. Baixe os binários do POPSTARTER do lugar indicado no topo desta secção e copie o arquivo `POPSTARTER.ELF` para a pasta POPS do pendrive.
1. Ainda do pacote de binários do POPSTARTER, copie o arquivo `packed_BOOT.ELF` para uma subpasta da pasta APP do pendrive, configurando esse ELF para rodar como um APP no OPL, de acordo com a página [OPL desta wiki](OPL#colocando-elfs-na-aba-apps-do-opl).

   Esse app é um wLe modificado pelos desenvolvedores do PopStarter para rodar arquivos VCD (jogos do PopStarter), além de arquivos .elf.
1. Coloque o pendrive no PS2 e dê boot no OPL.
1. Rode o wle. Pode ser essa versão dos desenvolvedores do PopStarter que está no pendrive.
1. Verifique se seu HD já tem as partições `__common` e `__.POPS`. Se não possuir alguma dessas partições, crie-as utilizando o app `HddManager`, que pode ser encontrado no device `MISC/` do wLe. O nome de cada uma dessas partições começa com dois caracteres *underline* (sublinhado). Atenção para o case das letras de cada nome.
1. Acesse a partição `__common`. Crie uma pasta `POPS` nessa partição e copie para essa nova pasta todos os arquivos que foram copiados para a pasta POPS do pendrive no passo 2.
1. Acesse a partição `+OPL` do HD e instale o `packed_BOOT.ELF` (que está como um APP no pendrive) como um APP no HD, de acordo com o explicado em [OPL desta wiki](OPL#colocando-elfs-na-aba-apps-do-opl).

Tanto a partição `__.POPS` quanto o `packed_BOOT.ELF` instalado como um APP no HD, serão utilizados para rodar os jogos de PS1 via PopStarter. Como instalar e rodar os jogos será explicado na próxima seção.

O tutorial oficial de instalação pode ser encontrado no [PS2-home](https://www.ps2-home.com/forum/viewtopic.php?f=54&t=2295) ou no [bit bucket](https://bitbucket.org/ShaolinAssassin/popstarter-documentation-stuff/wiki/hdd-mode).

Todos os modos de instalação e uso do PopStarter podem ser encontrado no [PS2-home](https://www.ps2-home.com/forum/viewtopic.php?f=19&t=144).

## Instalando e Rodando Jogos de PS1 com PopStarter via OPL

### Instalando Jogos

Os jogos precisam estar no formato VCD. Como fazer a conversão pode ser conferida no tópico [Convertendo .cue + .bin para .vcd](#convertendo-cue--bin-para-vcd) desta página.

Caso o jogo seja multi disco, também será necessário providenciar o compartilhamento dos *memory cards virtuais* (VMC's), de acordo com a seção [Compartilhando os VMC's](#compartilhando-os-vmcs).

Os jogos devem ser copiados para a raiz da partição `__.POPS` do HD interno do PS2.

O jeito mais fácil é copiar os VCD's para um pendrive formatado em fat32, e utilizar o wle para copiar do pendrive para o HD interno. É lento. 700MB demoraram pouco mais 20 min.

Segundo vários tutoriais, é possível fazer a cópia via rede. O wle possui um app chamado PS2Net no device `MISC/` (antes de rodar é preciso configurar a rede nas configurações do wle). Com esse app rodando, é possível utilizar o `RadHostClient` para compartilhar pastas do PC a serem acessadas a partir do device `host:/` do wle. A cópia dos arquivos é feita pelo wle, de `host:/` para qualquer outro device.

No entanto, apesar de o `RadHostClient` possuir uma build para linux, essa build é de 32 bits e depende de uma lib já descontinuada pelos linux mais recentes (2022), de forma que não foi possível rodar esse app.

No [gitlab](https://github.com/gdomingues/ps2-klient) foi possível encontrar uma reimplementação do `RadHostClient`, o `ps2-klient`, feito em Kotlin, rodando na JVM 8 (não funciona em Open JDK). No entanto não consegui estabelecer conexão de rede com o PS2.

Ainda resta fazer o teste usando a conexão NBD dos novos OPL.

### Rodando Jogos

Copiado o VCD do jogo para a raiz da partição `__.POPS`, existem duas formas de executar o jogo (usando OPOL oficial e não o DB):

1. Utilizando o wLe modificado pelos desenvolvedores do PopStarter (`packed_BOOT.ELF` instalado como APP no HD interno no passo anterior), navegue até a raiz da partição `__.POPS`, selecione o VCD do jogo e aperte bola, para executá-lo (o wle normal não vai reconhecer esse arquivo, apenas o modificado pelos devs do PopStarter).
1. Instalando o jogo como uma entrada na aba APPS do OPL:
   1. Utilizando o wle, crie uma sub pasta da pasta APPS, da partição `+OPL` do HD interno. Coloque o nome do jogo como nome da pasta (para facilitar a identificação do que tem ali dentro).
   1. Copie (não mova) para essa nova pasta o arquivo `POPSTARTER.ELF` que está na pasta POPS da partição `__common`.
   1. Renomeie o arquivo recém copiado para o mesmo nome do VCD do jogo, mantendo a extensão .ELF.
  
      Por exemplo, se o VCD do jogo se chama `Resident_Evil_2.VCD`, então o `POPSTARTER.ELF` copiado para a sub pasta de APPS deve ser renomeado para `Resident_Evil_2.ELF`.
   1. Este passo deverá ser feito no PC, uma vez que não há como editar arquivos no wle. Crie um arquivo `title.cfg` configurando o arquivo elf renomeado como um app (de acordo com o explicado na página [OPL desta wiki](OPL#colocando-elfs-na-aba-apps-do-opl)). Seguindo o exemplo acima, o `title.cfg` seria preenchido com:
  
       ```properties
       title=Resident Evil 2
       boot=Resident_Evil_2.ELF
       ```

   1. Copie o `title.cfg` do PC para a mesma pasta do HD interno do PS2 onde está o `Resident_Evil_2.vcd`.

   Talvez seja mais fácil fazer todo esse processo direto no PC, e só copiar tudo pronto para o HD interno do PS2.

   Isso fará com que o lançador do jogo apareça na aba apps do OPL.

### IGR no PopStarter

É possível utilizar IGR (R1 + L1 + select + start) a partir de jogos de PS1, mas para o IGR funcionar corretamente, é necessário alguns ajustes nas configurações do OPL.

1. Configure o IGR do OPL para `mc0:/BOOT/BOOT.ELF` (também poderia ser mc1).
1. Esse `BOOT.ELF` do memory card precisa, obrigatoriamente, ser o do wle.
1. Para voltar ao OPL, configure uma tecla de atalho para rodar o elf do OPL.

## Jogos Multi Disco no PopStarter

Precisamos tratar de dois assuntos quando falamos de jogos multi disco no PopStarter: o compartilhamento dos *memory cards virtuais* (VMC) entre todos os discos, e a troca do disco em si quando o jogo solicitar essa troca.

Para toda essa seção, os arquivos VCD de cada disco já devem estar instalados no PS2, seguindo o que foi explicado nas seções anteriores desta página.

Vamos utilizar o jogo `Metal Gear Solid` como exemplo durante toda essa seção. Esse jogo possui dois discos. Para esse exemplo, vamos supor que os arquivos VCD desse jogo foram nomeados como `MGS_DISCO_1.VCD` e `MGS_DISCO_2.VCD`.

### Compartilhando os VMC's

A primeira vez que você rodar o VCD de um jogo, o Pops vai criar uma pasta na raiz da pasta `POPS` com o mesmo nome do arquivo VCD sem a extensão. Assim, ao rodar o `MGS_DISCO_1.VCD`, o Pops vai criar a pasta `MGS_DISCO_1`. Essa pasta conterá dois arquivos: `SLOT0.VMC` e `SLOT1.VMC`. Esses são os memory cards virtuais.

Ao rodar o segundo disco, ou seja, ao rodar o `MGS_DISCO_2.VCD`, o Pops vai criar a pasta `MGS_DISCO_2`, contendo dois outros VMC's. Dessa forma, o disco 2 não vai enxergar os VMC's do disco 1.

Para fazer com que todos os discos de um jogo enxerguem os mesmos VMC's, os seguintes passos devem ser acrescentados à instalação dos VCD's:

1. Caso ainda não existam as pastas dos VMC's de cada disco, crie essas pastas num pendrive formatado em fat32.

   Conforme explicado acima, crie uma pasta para cada arquivo VCD. Cada pasta terá o mesmo nome de cada VCD, sem a extensão. 
  
   Assim, seguindo o exemplo do jogo `Metal Gear Solid`, cujos arquivos VCD são `MGS_DISCO_1.VCD` e `MGS_DISCO_2.VCD`, devem ser criadas as pastas `MGS_DISCO_1` e `MGS_DISCO_2`.
1. Dentro da pasta do VMC do primeiro disco, ou seja, dentro da pasta `MGS_DISCO_1`, crie um novo arquivo de texto com nome `VMCDIR.TXT`.
1. Na primeira linha desse arquivo, cole o nome do arquivo VCD do primeiro disco, sem a extensão. Ou seja, a primeira linha desse arquivo conterá `MGS_DISCO_1`. Salve o arquivo.
1. Copie esse arquivo para as pastas de VMC de cada disco do jogo
1. Coloque o pendrive no PS2 e copie todas as pastas de VMC que vc criou para o mesmo lugar onde ficam os arquivos VCD.

O que o arquivo `VMCDIR.TXT` faz é informar ao Pops que, ao invés de criar novos VMC's para um disco, ele deve utilizar os VMC's existentes na pasta apontada na primeira linha desse arquivo.

Na prática, seguindo esse raciocínio, é possível compartilhar o VMC com outros jogos. Basta mover os arquivos dos VMC para uma pasta separada, e referencia essa pasta no `VMCDIR.TXT` de cada jogo.

Se o `VMCDIR.TXT` ficar na raiz da pasta POPS (no mesmo lugar onde ficam os VCD's), todos os jogos instalados vão compartilhar os mesmos VMC's. O único problema dessa estratégia é que o memory card do PS1 tem só 15 posições, e não achei informação sobre como o Pops vai lidar com essa limitação.

Essas informações estão no vídeo [Tudo sobre o Popstarter - Como compartilhar o Memory Card Virtual (VMC) com outros discos (VCD)](https://www.youtube.com/watch?v=BtnLVEPwaoM).

### Trocando os Discos

Quando o jogo solicitar uma troca de disco, é necessário simular todos os passos dessa troca em um PS1, ou seja, é necessário abrir a tampa do console, inserir o novo disco e fechar a tampa do console. Para executar cada um desses passos no Pops:

* Abrir a tampa: `SELECT + L2 + R2 + TRIÂNGULO`
* Inserir o Disco 1: `SELECT + L2 + R2 + CIMA`
* Inserir o Disco 2: `SELECT + L2 + R2 + DIREITA`
* Inserir o Disco 3: `SELECT + L2 + R2 + BAIXO`
* Inserir o Disco 4: `SELECT + L2 + R2 + ESQUERDA`
* Fechar tampa: `SELECT + L2 + R2 + QUADRADO`

Essas informações estão no vídeo [Tudo sobre o Popstarter - Como trocar o cd do jogo de PS1 que tem mais de um cd!](https://www.youtube.com/watch?v=J8jfXoiXMpc).
