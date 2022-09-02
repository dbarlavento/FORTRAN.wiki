# Descrição e exemplos dos tipos de dados intrinsecos a Fortran.

## Integer
Representa números inteiros.
São escritas da mesma forma que números inteiros na matemática.
Uma constante integer é uma string contendo apenas números de 0 a 9.
Uma constante integer pode ser seguida por um caracter '_' e um nome
para designar o parâmetro KIND.

Ex.:   

        23 0 123456789 -10 42_long 42_short

## Real
Representa os números reais.
Fortran permite duas formas de representar constantes reais:
1. Positional Form (forma posicional): igual a representação decimal
   mais comum onde o ponto '.' define o valor de cada algarismo.
   assim como o tipo integer é permitido o uso de '_' seguido de um
   nome para representar um tipo para o parâmetro KIND.

Ex.: 	

        13.5 0.12345 123.45678 00.30_double 0.123456_quad

2. Exponetial form (forma exponencial): a famosa notação cientifica.
   Consiste de um número real seguido pela letra 'e' e um inteiro
   com ou sem sinal que representa a posição real do ponto decimal.
   Também pode ser usado a notação para o parâmetro KIND.

Ex.: 	
        
        23.4e5 para 2340000
        1.0e-9 para 0,000000001
        1.0e-3_double

## Complex
Representa números complexos.
São representados por um par ordenado de números na forma (x, y), onde
x e y são do tipo real conforme definição anteiro.

Ex.: 	

        (1.0, -1.0) (-1.0, 3.1e-27) (3.14_double, -7.0_double)

## Operadores aritméticos 
Os operadores aritméticos são utilizados em combinação com os tipos 
integer, real e complex para formarem expressões matemáticas.
Os operadores aritméticos em Fortran são:
			+ - * / **
O operador ** é utilizado para a pontenciação.

Ex.: 	

        4**2 equivale a 4²

Os operadores + e - podem ser utilizados como operadores unários
indicando as operações de identidade e negação respectivamente.
A divisão inteira remove qualquer parte fracionária do resultado,
25 / 2, resulta 12 e não 12.5.
Para que o resultado seja um número real devem ser usados números reais
na divisão: 25.0 / 2, resulta 12.5.
Caso o dividendo ou divisor sejam negativos o resultado será negativo.

## Operadores relacionais

Em fortran 2003 são:

        	<		Menor que
	        <= 	        Menor ou igual a
	        == 	        Igual a
	        /=		diferente de
	        >=		Maior ou igual
	        >		Maio que
