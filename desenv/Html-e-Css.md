## HTML

### HTML 5

No começo do documento coloca <!DOCTYPE html>

### Estrutura

* Coloca `<title></title>` no `<head>`.
* Negrito: `<strong></strong>`.
* Italico: `<em></em>`.
* Underline: `<u></u>`.
* Break line: `<br>`.

### Imagens

```html
<img src="path to image" alt="texto que descreve a imagem">
```

### Links

```html
<a href="endereço linkado">texto do link</a>
```

se colocar a propriedade target, é possível dizer em qual aba ou janela será aberto o link. `target="_blak"` abre em uma nova aba.

## CSS

* A carga do CSS vai no header `<link rel="stylesheet" type="text/css" href="caminho para o arquivo">`.
* O seletor pode ser um elemento HTML, uma classe (.classe) ou um id (#id).
* O seletor asterisco afeta todos os elementos da página.

### Box Model

```txt
 ------------------------------------------------------
 \
 \             __________________________________
 \             |    ^                            |
 \             |    |                            |
 \             |    | padding                    |
 \ <-------->  |    |                            |
 \   margin    |    V                            |
 \             |   --------------------------    |
 \             |   :     width           ^   :   |
 \             |   : <-------------------|-> :   |
 \             |   :                     |   :   |
 \             |   :              height |   :   |
 \             |   :                     |   :   |
 \             |   :                     |   :   |
 \             |   : CONTENT             |   :   |
 \             |   :                     V   :   |
 \             |   ---------------------------   |
 \             |                                 |
 \             | Border                          |
 \             |_________________________________|
 \
 --------------------------------------------------------
 ```

### Centralizar uma div

```css
.container {
  width: 1140px;
  margin-left: auto;
  margin-right: auto;
}
```

### Margens

```css
margin: top right bottom left;
```

```css
.container {
  width: 1140px;
  margin: 20px auto o auto;
}
```

### Bordas

```css
border: width line-tipe color;
```

```css
.author-box {
  border-top: 1px solid gray;
}
```

### Cores

Cinzas tem o RGB com valores iguais.

### Dicas

Utiliza `normalize.css` para fazer com que os browsers renderizem os elementos de forma mais consistente.

## Design

### Tipografia

* Use uma fonte enter 15 e 25 px para o corpo do texto.
* Use fontes grandes em títulos, mas diminua a font weight.
* Use espaço entre linhas de 120% a 150% do tamanho da fonte.
* Use 45 a 90 caracteres por linha. Use 2-3 alfabetos em caixa baixa para fazer a contagem.
* Olhe google fonts

#### Combinações de Fontes

![Combinação de Julius Sans One com Archivo Narrow](img/juliusArchiva.png)

Referências:

* [Update or Die](https://www.updateordie.com/2017/04/18/30-pareamentos-de-fontes-para-deixar-seus-projetos-harmonicos/)

### Cores

* Use apenas uma cor de base.
* Crie uma cor mais escura e uma mais clara que a base, junto com uma cor escura (preta) e uma clara (branca).
* nunca use preto.
* Vermelho: Força, poder, paixão, excitação. Tons claros são energéticos, tons escuros são mais poderosos e elegantes.
* Laranja: Chama atenção sem ser tão *overpowering* como o vermelho. Significa alegria e criatividade. Amizade, confiança e coragem.
* Amarelo: Energia, felicidade, vitalidade. Curiosidade, inteligência, brilhantismo.
* Verde: Harmonia, natureza, vida e saúde. Dinheiro. Tem um efeito balanceador e harmonizador no design.
* Azul: Paciência, paz, confiança e estabilidade. Profissionalismo e honra.
* Púrpura (roxo): Poder, nobreza e riqueza. Sabedoria, realeza, luxo e mistério.
* Rosa: Romance, passividade, cuidado, paz e afeição.
* Marrom: relaxamento e confiança. Terra, natureza, durabilidade, conforto e confiabilidade.

### Passos de Design de Site

1. Defina o objetivo do projeto.
1. Defina o público.
1. Planeje o conteúdo.
   * Planeje textos, imagens, videos, ícones, etc.
   * Planeje a hierarquia visual.
   * Defina a navegação.
   * Defina a estrutura do site (mapa do site).
1. Rascunhe as idéias de design (papel e lápis).
1. Comece o design com html e css.
1. Otimização de performance e search engines.
1. Lançamento.
1. Manutenção e monitoramento de uso.

### Media Queries e Breakpoints

* 480px para celulares (old iphones 4 e 5)
* 768px para tablets
* 1024px para tablets paisagem
* 1200px para computadores.

### Otimizações

* Reduza as dimensões de todas as imagens para o dobro do maior tamanho utilizado de cada imagem.
* Use `optimizilla` para reduzir o tamanho de imagens que não podem ter as dimensões reduzidas.

### SEO

Tag meta não pode ter mais de 160 characters.
