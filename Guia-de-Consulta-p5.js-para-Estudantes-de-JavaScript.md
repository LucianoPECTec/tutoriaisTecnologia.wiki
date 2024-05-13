# Comandos Básicos:
 **### createCanvas()**
Uso: Cria um canvas (área de desenho) no qual os elementos gráficos serão desenhados.
Exemplo:<br>
`createCanvas(400, 400); // Cria um canvas de 400x400 pixels> `<br>

**###  background()**
Uso: Define a cor de fundo do canvas.
Exemplo:<br>
`background(255); // Define o fundo do canvas para branco`<br>
 fill()
Uso: Define a cor de preenchimento para formas desenhadas subsequentemente.
Exemplo:<br>
`fill(255, 0, 0); // Define a cor de preenchimento para vermelho`<br>
4. rect()
Uso: Desenha um retângulo no canvas.
Exemplo:1,br>
`rect(50, 50, 100, 100); // Desenha um retângulo de 100x100 pixels na posição (50, 50)`<br1.
5. ellipse()
Uso: Desenha uma elipse no canvas.
Exemplo<br>
`ellipse(200, 200, 50, 50); // Desenha uma elipse de 50x50 pixels na posição (200, 200)`

## Linhas Básicas de Comando:
Configuração Inicial:
`function setup() {`
  `createCanvas(400, 400);`
`}`
<br>
Função de Desenho:<br>
function draw() {
  background(255);
  fill(255, 0, 0);
  rect(50, 50, 100, 100);
}
<br>













