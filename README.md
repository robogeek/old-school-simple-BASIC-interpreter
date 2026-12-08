# Simple BASIC interpreter

The content of this repository is a simple BASIC interpreter that I wrote in the early 1980s during college.

This was written in C on a LSI 11/23 (PDP 11) running Unix V7.  The C code is written for 16 bit integers, and will not compile/run on a 32-bit or 64-bit system.

It was good enough to get me an A in the class.

The architecture is two parts:

1. A "compiler" from BASIC to an intermediate language I developed for this project
2. The interpreter just mentioned

The user first parses the BASIC program to the intermediate language, then uses the interpreter to run the compiled program.

The interpreter design comes from an article in a computer science journal at the time which discussed "Threaded Interpreted Languages".  The FORTH language was given as an example.  "Threaded" doesn't mean it supports threads in the modern sense for parallel processing.  C'mon, this was Unix in the early 1980s.  We were barely out of using teletypes as the user interface.  That computing lab used Heathkit H19 terminals connected to this 11/23 system with like 32KB of memory.  Modern ESP32 chips have more capacity than that 11/23 system, but it supported 16 users at a time.

But, I digress.

"Threaded" meant something completely different, which I do not remember now 44 years or so later.

[Threaded code](https://en.wikipedia.org/wiki/Threaded_code) (Wikipedia) says:

> In computer science, threaded code is a programming technique where the code has a form that essentially consists entirely of calls to subroutines.

The interpreter was designed to take an array of operators and data.  Each entry in the array was a call to a handler function.

_Historical note_: Later in my career I had the opportunity to work on porting both Visual Test and Internet Explorer v4 to Unix.  I was an employee of Mainsoft at the time, and we had projects to do both ports.  Both of them had an embedded BASIC interpreter related to Visual BASIC.  In both cases, the BASIC interpreter converted program text into an array of opcodes and data in a form very similar to this interpreter.  Which gave me instant familiarity with which to test and fix bugs in the interpreter.  For example, Microsoft engineers did not envision their BASIC interpreter to be executed on SPARC and therefore have certain endian issues.

Another aspect of the design is that the intermediate language used Polish Numeration (PN), meaning all data was pushed onto the stack, then operators popped things off the stack to run an operation and then push the result back on the stack.  PN is the opposite direction from RPN, the system used in HP calculators.

As for the BASIC grammar, I must have had a TRS-80 Color Computer at the time, and perhaps used its grammar.  I vaguely remember reading a BASIC manual to get a formal grammar.


# Obligatory example program

```basic
10 loop
20    input a,b
30 exitif a==b
40    a% = rtoi(a)
50    b% = rtoi(b)
60    print "a:";(a);" a%:";(a%);" b:";(b);" b%:";(b%)
70 pool
80 print "Done."
90 end
```

Hurm, this is a loop construct, and "input a,b" must have presented a prompt to ask the user to enter the two values.  The `rtoi` function is a simple cast operation to convert from real to integer.  A variable `a%` must have been an integer variable specifier.
 

