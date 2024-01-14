# Anaconda Python

Instala Anaconda Phyton de [https://www.anaconda.com/download](https://www.anaconda.com/download).

Baixa o `.sh` do instalador.

Antes de rodar, vai em [https://docs.anaconda.com/free/anaconda/install/linux/](https://docs.anaconda.com/free/anaconda/install/linux/) e verifica se há pacotes adicionais a serem baixados antes da instalação.

Roda o `.sh` (sem sudo).

Para testar roda o comando `anaconda-navigator`.

Pode dar um problema similar a:

```sh
libGL error: MESA-LOADER: failed to open crocus: /usr/lib/dri/crocus_dri.so: cannot open shared object file: No such file or directory (search paths /usr/lib/x86_64-linux-gnu/dri:\$${ORIGIN}/dri:/usr/lib/dri, suffix _dri)
libGL error: failed to load driver: crocus
```

Se esse for o caso, a soução reportada no [stackoverflow](https://stackoverflow.com/questions/72110384/libgl-error-mesa-loader-failed-to-open-iris) é:

```sh
cd /home/andre/anaconda/lib

mkdir backup  # Create a new folder to keep the original libstdc++

mv libstd* backup  # Put all libstdc++ files into the folder, including soft links

cp /usr/lib/x86_64-linux-gnu/libstdc++.so.6  ./ # Copy the c++ dynamic link library of the system here

ln -s libstdc++.so.6 libstdc++.so

ln -s libstdc++.so.6 libstdc++.so.6.0.19 # use o número de versão igual ao dos arquivos copiados para backup
```
