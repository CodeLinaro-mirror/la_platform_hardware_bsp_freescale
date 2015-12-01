metagen_host : metagen.o
	gcc -o metagen_host metagen.o -lz

metagen.o : metagen.c
	gcc -c metagen.c -I../ -I../../../../../../

clean :
	rm metagen.o metagen_host
