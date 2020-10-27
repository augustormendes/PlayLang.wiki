
# Cenas

Cada cena tem a si associados um nome, texto e uma ou mais escolhas. Támbem pode ter imagens ou arquivos de áudio associados.No trecho abaixo estão exemplificadas várias coisas importantes:

``` 
WINDOW_SIZE: 400,500
BOOL visaoAjustada = false;
Scene inicio (
"Você acorda em uma caverna mal-iluminada por uma pequena lanterna. Você escuta o som de água corrente em algum ponto à sua direita. Na sua frente se encontra um senhor de idade estudando uma formação rochosa."
[["Perguntar onde estou"]]->inicio
IF(!visaoAjustada){
[["Esperar minha visão se ajustar"(visaoAjustada = true)]]->escuro
}
ELSE{
	[["Olhar em direção ao som de água" ]]->agua
}
);

Scene conversa(
	"O velho parece ter audição ruim, ou ele está te ignorando..."
	[["..."]]->inicio
);

Scene agua(
	
	"Uma pequena tenda foi montada ao lado no que parece ser um rio subterrâneo."
	<"/imagens/rio.png",100,100>
	PlaySound("/sons/aguaCorrente.wav")
	[["voltar"]]->inicio
);

Scene escuro(
	"Você consegue ver alguma forma indistinta na direção da água, mas não mais que isso."
 	<"/imagens/escuro1.png",100,100>
	[["...OK"]]->inicio
);
```

## Texto
O texto associado à uma cena vem primeiro. Ele pode ser uma string literal(entre aspas), uma variável, ou combinações das duas, fazendo concatenação, como neste exemplo:
`"São " horario " da manhã do dia." diaDaSemana`

## Imagens
Cada cena pode ter uma imagem associada a ela. Uma imagem é declarada da seguinte forma:
`<"caminho/da/imagem",largura,comprimento>`
A largura e comprimento podem ser omitidos se não for necessário escalar a imagem.

## Clipes
Cada cena pode ter um clipe de áudio associado a ela. Esse clipe toca toca vez que se visita a cena.Um clipe é declarado da segunte forma:
`PlaySound("caminho/do/audio")`
São suportados os formatos AIFC, AIFF, AU, SND e WAVE.

## Escolhas
As escolhas serão vistas em mais detalhes em sua própria seção, mas é importante entender que cada escolha leva a um ou mais estados e essa relação é estabelecida pelo operador `->`

## IF e ELSE
As palavras chave IF e ELSE definem quais escolhas serão exibidas. No caso do exemplo, no inicio a variavel visaoAjustada tinha valor falso, então as escolhas exibidas foram "Perguntar onde estou"(aparece independentemente do valor da variável visaoAjustada) e  "Esperar minha visão se ajustar". Depois, visaoAjustada recebeu valor verdadeiro e "Olhar em direção ao som de água" apareceu no lugar de "Esperar minha visão se ajustar".