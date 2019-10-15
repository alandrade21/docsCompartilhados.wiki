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

### Interpolation

Imprime dado do model na view. `{{nome-variavel}}`

Dentro da interpolação pode estar escrito qualquer código java script que será interpretado e o resultado será impresso na tela.

Interpolação não deixa injetar HTML nem script. Trata tudo como texto plano.

### Input Property

Liga um campo da view com um dado da model. Two-way data binding.

```html
<input [value]="data.title">
```

Esse exemplo liga o conteúdo da input ao campo title do objeto data da model. Qdo usa a sintaxe de colchetes no nome da propriedade, o conteúdo da propriedade é código js que será avaliado em tempo de execução.

Se quiser passar uma constante para a propriedade, faz assim: `[value]="'texto plano'"`. Ou seja, coloca aspas simples dentro das aspas duplas. Isso é equivalente a não usar os colchetes.

### Eventos

Liga um evento do browser a um código da model.

```html
<img (click)="onLogoClicked()" ...>
```

O código acima chama o método `onLogoClicked()` da model no evento de click da imagem.

### Template Reference

É possível dar nome a elementos do HTML.

```html
<input #titleInput ...>
```

Agora esse input pode ser referenciado pelo nome `titleInput`. Por exemplo, `titleInput.value` retorna o conteúdo desse input.
