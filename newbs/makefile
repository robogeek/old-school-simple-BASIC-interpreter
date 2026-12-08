operat2.o: mkop.sh op rop sop
	mkop.sh >operat2.c
	cc -c operat2.c
	rm operat2.c
	: done operat2.o
op: mkop.c
	cc mkop.c -o op
rop: mkrbop.c
	cc mkrbop.c -o rop
sop: mksop.c
	cc mksop.c -o sop
