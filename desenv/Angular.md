## Instalação

* Instalar nodeJs

Veja [página específica](NodeJs).

* Instala o angular cli

```bash
sudo npm install -g @angular/cli
```

* Se der loop infinito, instala o node-gyp e tenta de novo

```bash
sudo npm install -g node-gyp
```

* testa

```bash
ng -v
```

* Instala o typescript

Veja [página específica](VsCode).

## CLI

Digitar `ng` no terminal retorna uma página de ajuda.

## Interações entre Model e View

* Interpolation: Imprime dado do model na view. `{{nome-variavel}}`