# Preparando o ambiente 

## Compilador e bibliotecas

Estou utilizando o compilador GNU GFortran. 

Para instalar o GFortran no OpenBSD:
	
	$doas pkg_add g95
 
Eu instalei a versão mais nova disponível (26/08/2022): 11.2.0.
	
	$egfortran -v

*ATENÇÃO:* no Openbsd 7.0 e 7.1 pode haver um conflito entre as bibliotecas
de versões anteriores do gcc, no meu caso, da versão 8.xx.
Isso faz com que alguns programas não compilem por erro na ligação das
bibliotecas necessárias.

Para resolver este problema é necessário remover o pacote g95:

	$doas pkg_delete g95

Também devem ser removidas as bibliotecas relacionadas a versões anteriores, no meu caso: gcc-libs-8.4.0p11:
	
	$doas pkg_delete gcc-libs-8.4.0p11

## Compilando seus programas

GFortran utiliza a mesma sintaxe do GCC. Para compilar, exceto casos específicos, usarei:
	
	$egfortran arq.f90 -o arq.out
	$egfortran arq.f95 -o arq.out
	$egfortran arq.f03 -o arq.out

## Editor de texto

Todos os programas são escritos utilizando o VIM.
