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
Estas declaração, seguidas pelo nome do programa (ex_01) indicam o 
início e o fim do programa. Todos os programas em Fortran iniciam
e terminam desta forma. O nome do programa é definido pelo programador, 
deve iniciar com uma letra, maiúscula o minúscula, e ter no máximo
63 caracteres.

Na terceira linha temos a instrução:

```
print *, "Meu primeiro programa"
```

a instrução ```print```, como o nome sugere, imprime a string entre aspas 
passada como parâmetro depois da virgula. O asterisco indica a ```print```
que nenhuma formatação ou disposição está sendo especificada.
Mais detalhes em: **link aqui***
