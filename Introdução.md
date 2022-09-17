# Introdução rápida

## Primeiro programa

```
! Primeiro programa em fortran (ex_01.f03)
program ex_01
	print *, "Meu primeiro programa"
end program ex_01
```

O exemplo acima mostra um programa simples em Fortran. 

Na primeira linha temos um exemplo de comentário, esta linha é 
ignorada pelo compilador:

```
! Primeiro programa em fortran (ex_01.f03)
```

Na segunda linha temos ```program``` e na última ```end program```.
Estas declarações, seguidas pelo nome do programa, ex_01, indicam o 
início e o fim do programa. Todos os programas em Fortran iniciam
e terminam desta forma. O nome do programa é definido pelo programador, 
deve iniciar com uma letra, maiúscula o minúscula, e ter no máximo
63 caracteres.

Na terceira linha temos a instrução:

```
print *, "Meu primeiro programa"
```

A instrução ```print```, como o nome sugere, imprime na tela 
a string entre aspas passada como parâmetro depois da virgula. 
O asterisco indica a ```print```
que nenhuma formatação ou disposição está sendo especificada.
Mais detalhes em: **link aqui**

## Variáveis, constantes e expressões aritméticas

O programa abaixo mostra a declaração de uma variável, uma constante e 
a execução de uma expressão aritmética.
Também há um exemplo de leitura de valores por meio do prompt de comando.

```
! Usando variáveis, constantes e expressões aritméticas (ex_02.f03)
! Converte o valor inserido de Fahrenheit para Celsius
program ex_02

	implicit none

	real, parameter :: const = 32.0 
	real :: c, f

	print *, "Digite o valor em F°"
	read(*,*) f

	c = (f - const) * 5.0 / 9.0

	print *, f, "->", c

end program ex_02
```
Neste programa a instrução ```implicit none``` informa ao compilador 
que todas as variáveis utilizadas estarão explicitamente declaradas 
no início do programa. Sem esta instrução, Fortran atribui os tipos das 
variáveis de acordo com a letra inicial de seus identificadores.
É uma boa prática sempre utilizar ```implicit none``` e evitar o uso de
variáveis implicitas.

A instrução ```real, parameter :: const = 32.0``` declara uma constante
nomeada (```cosnt```), por meio da instrução ```parameter```, como sendo 
do tipo ```real``` e atribui a ela o valor ```32.0```.

As constantes, assim como as variáveis devem ser declaradas no início do 
programa.

A declaração de constantes nomeadas seguem o padrão:

```tipo, parameter :: nome = valor```

Em seguida há a declaração das variáveis ```c``` e ```f```. A declaração
de variáveis é semelhante a declaraçãoes de constantes, sendo notavel a 
ausência da instrução ```parameter```. Na declaração de variáveis a
atribuição de valores não é necessária.

As variáveis são declaradas no seguinte padrão:

```tipo :: nome_1, nome_2, ... , nome_n```

O programa faz a leitura de valores por meio do *prompt* de comandos através
da instrução 

```read(*,*) f```

Aqui o valor digitado no teclado é lido e guardado na variável ```f```. 

Depois de ler o valor a converter temos a expressão aritmética que realiza 
os cálculos necessários:

```c = (f - const) * 5.0 / 9.0```

Nesta declaração é a tribuido a ```c``` o valor de 
```(f - const) * 5.0 / 9.0```. É importante notar o uso dos parêntesis para 
garantir a ordem correta da operação de subtração. Em Fortran quando 
uma expressão tem operadores com a mesma precedência eles são analizados
da esquerda para direita, neste caso primeiro é realizada a subtração entre
parêntesis, seguida da multiplicação e depois a divisão.

Por fim vemos uma instrução ```print``` um pouco diferente da utilizada no 
primeiro exemplo e de ```print *, "Digite o valor em F°"```.
Quando se quer imprimir multiplos valores, sejam variáveis ou constantes, 
deve-se separa-los por virgulas.

## Condicional if-then-else

O programa exemplo a seguir mostra o uso do condicional ```if-then-else```.

```
! Instruções de controle if - then - else.
! Converte o valor lido de Fahrenheit e diz se o tempo está 
! frio, agradável ou quente.
program ex_03
	implicit none

	real :: f, c

	print *, 'Digite o valor da temperatura em F°'
	read(*,*) f

	c = (f - 32.0) * 5.0 / 9.0
						
	print *, 'São ', c, 'C°'
	
	if (c <= 0) then
		print *,'Brezzzz!, Que frio!'
	else if (c > 0 .and. c <= 25) then
		print *, 'Que agradável!'
	else 
		print *, 'Que calor!'
	end if
end program ex_03

```

A declaração condicional segue a forma:

```
if (proposição) then
	faz alguma coisa ...
else
	faz alguma coisa ...
end if
```

No exemplo citado, caso a proposição ```c <= 0``` seja verdadeira a instrução
``` print *, 'Brezzzz!, Que frio!'``` será executada.

Caso ```c <= 0``` seja falsa, ou seja ```c > 0```, um outro conjunto de 
instruções é executado, neste caso um novo condicional que avalia se
```c``` está contido no intervalo ]0,25]: ```c > 0 .and. c <= 25```. Caso a
proposição seja verdadeira ```print *, 'Que agradável!'``` é executada.

Se o valor de ```c``` não estiver em nenhum dos intervalos anteriores
a instrução ```print *, 'Que calor!'``` é executada.

Note o uso do operador lógico ```.and.``` na sugunda proposição. 
Operadores lógicos estão explicados [aqui](https://github.com/dbarlavento/FORTRAN/wiki/Operadores-aritm%C3%A9ticos,-l%C3%B3gicos-e-relacionais#operadores-l%C3%B3gicos).
