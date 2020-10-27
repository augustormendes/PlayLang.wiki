# Escolhas

Uma escolha na linguagem PlayLang tem a seguinte forma básica:
`[["Texto da escolha"] (comandos)  ]]-> cena`

## Texto

Se comporta da mesma forma que o texto das escolhas, ou seja pode ser composto por strings literais(texto entre aspas) e variáveis:
`"São " horario " da manhã do dia." diaDaSemana`

## Comandos

No momento a linguagem playLang tem dois comandos: Atribuição e Random.

### Atribuicao

O comando de atribuição atualiza o valor da variável. Por exemplo:
`vida = vida - danoCriatura`

### Random
O comando random atribui um valor aleatório em um conjunto à uma variável.
`Random(nomeVendedor,["Jorge","José","Júlio"]`

As chances de cada valor ser atribuído são iguais, mas pode-se colocar um valor mais de uma vez para mudar as chances. Por exemplo, para uma ação que tem 75% de chance de sucesso, faz-se:

`Random(sucesso,[true,true,true,false])`

## if e else
As palavras chave if e else podem ser usados para determinar a qual estado uma escolha irá levar. Por exemplo, se uma ação foi bem sucedida pode levar a um caminho, mas se falhar leva a outro:
```  
[["passar pela sala sem fazer barulho
   (
       Random(sucesso,[true,false,false])
   )
 ]]
if(sucesso)->seguro 
else->alarme 