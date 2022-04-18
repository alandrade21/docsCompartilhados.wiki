## Pendrive

### Várias isos em um PenDrive

É possível ter um pendrive de boot com várias isos usando o [ventoy](https://www.ventoy.net/en/download.html).

Baixe o pacote para linux da página do [github](https://github.com/ventoy/Ventoy/releases) e o descompacte em algum lugar.

Rode o binário `VentoyGUI.x86_64`, espete o pendrive e clique em instalar. O pendrive deve estar desmontado.

O pendrive será formatado e serão criadas duas partições, uma é a partição bootável, que carrega um menu montado dinamicamente. A outra é onde as isos devem ser copiadas.

Ao dar boot com esse pendrive, ele mostra um menu com todas as isos copiadas no pendrive.

### Debian

```bash
sudo cp debian.iso /dev/sdX
sync
```

### Windows via Linux

O pendrive é criado utilizando o `WoeUSB-ng`, que é uma aplicação em python, instalada usando o gerenciador de pacotes `pip3`.

Para instalar o python e o pip3:

```bash
sudo apt install git p7zip-full python3-pip python3-wxgtk4.0 grub2-common grub-pc-bin
```

Para instalar o app:

```bash
sudo pip3 install WoeUSB-ng
```

Depois é só abrir o app via operacional.

Para gerar o pendrive, baixe a ISO do windows do [site da microsoft](https://www.microsoft.com/pt-br/software-download/windows10ISO) e use o app.

## UEFI e GPT

Antes do windows 10, fazer um *dual boot* com Debian podia ser feito com a bios em modo *legacy*.

A partir do windows 10 é obrigatório utilizar UEFI.

Além disso, ao utilizar a tabela de partições do disco rígido em `MBR`, era necessário instalar primeiro o windows (para não ter o grub removido da MBR), e caso os dois sistemas fossem instalados no mesmo HD, a MBR permitia a criação de apenas 4 partições primárias, o que obrigava colocar algumas partições do linux em uma partições lógicas.

Isso muda com o uso de `GPT` no lugar da MBR. Com GPT não há limite para o número de partições primárias e não importa a ordem de instalação dos operacionais.

### GPT

Para colocar a tabela de partições em GPT, utilize o `GParted`. Pode ser necessário ter um live pendrive com o GParted, que pode ser baixado [daqui](https://gparted.org/index.php).

No GParted, selecione o dispositivo a colocar em GPT, vá no menu `Dispositivo` e escolha a opção `Criar tabela de partição...`. Todos os dados do dispositivo serão apagados neste processo.

### UEFI

Entre na BIOS e localize o `Boot Options Menu`. Se houver uma opção `CSM` (uma espécie de modo de compatibilidade), ative-a. Por fim, coloque o controle de boot em `UEFI Only`.

Ao instalar o Debin em mode UEFI, é necessário criar uma partição adicional (além de `/`, `swap` e `home`). Essa é uma partição de dados UEFI, e deve ter 412 MB.

Se já houver um windows 10 instalado, deve haver uma outra partição desse tipo criada pelo windows. Pode ser que o gerenciador de partições do instalador Debian selecione a partição do windows para uso, ao invés da que vc criou no passo anterior. Se esse for o caso, o passo de instalação do GRUB, no final da instalação do Debian, vai falhar.

Assim, selecione a partição criada pelo windows e certifique-se que ela está marcada como `não utilizada`. Certifique-se que a partição UEFI em uso é a que você criou.
