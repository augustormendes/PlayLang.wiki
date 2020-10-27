### GlobalEvent

Case se deseje executar um conjunto de comandos a cada mudança de cena, pode-se definir uma função globalEvent antes da declaração da primeira cena. Por exemplo, caso o jogador tenha um número limitado de ações antes que perca, pode-se incrementar um contador. Outro exemplo pode ser caso se use muitos eventos aleatórios, pode-se gerar um número aleatório a cada mudança de cena. Combinando os exemplos temos:

```
//Declarações

globalEvent { 
acoes = acoes + 1
Random(randomValue,[1,2,3,4])

}
//Cenas
```