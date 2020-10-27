# Declarações iniciais

## WINDOW_SIZE
Todo arquivo .plang deve começar com a definição do tamanho inicial da janela do jogo, por meio da palavra chave **WINDOW_SIZE** seguida de dois valores inteiros determinando suas dimensões,separados por vírgulas. Por exemplo, para uma janela de dimensões 400x500 temos:
`WINDOW_SIZE: 400,500`

## Declaracoes de variáveis

Todas as variáveis na linguagem PlayLang são globais, e devem ser instanciadas durante sua declaração. Elas devem começar com uma letra minúscula. Por exemplo:
`BOOL temChave = false`

### Tipos de variáveis

São três tipos de variáveis: `BOOL`,`INT` e `STRING`, que guardam valores booleanos, inteiros e strings respectivamente.
```
INT horarioDia = 7
STRING diaDaSemana = "Segunda"
BOOL chuva = false
```
### Palavra-chave ZERO

Por certas questões de implementação, uma variável inteira inicializada com o valor 0 deve ser inicializada com a palavra-chave `ZERO`
Isso só vale para a inicialização. Para operações de atribuição ou expressões lógicas e aritméticas, utilize `0` normalmente.
```
INT contadorProgresso = ZERO
```