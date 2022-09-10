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

No programa abaixo mostra a declaração de uma variável, uma constante e 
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


