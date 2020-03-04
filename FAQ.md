## How is TMG implemented? 

Internally, TMG uses the [threaded code](https://en.wikipedia.org/wiki/Threaded_code) technique and consists of both *interpreter* and a *compiler*.

Compiler translates TMGL programs into an intermediate representation (also known as the *driving table*). The TMGL compiler is implemented in TMGL itself.

The interpreter executes the intermediate representation during the runtime. In this port it is implemented in C.

The interpreter and the intermediate representation are both contained in a single executable.

## What is this driving table?

The driving table is an intermediate representation of a TMGL program. Basically, it is an array which consists of labels, [literals](https://en.wikipedia.org/wiki/Object_literal) and addresses of builtins.

In the original implementation the driving table was just a subset of assembly code. In this implementation, the driving table consists of two C arrays: one for the actual code and another for labels within the first one.

## Can TMG produce machine code directly?
No, TMG cannot directly produce machine code, as it can 
only output printable ASCII characters. 

TMG was always meant to translate one programming language to another. 
For example, you can translate your code in a high-level programming 
language into assembly code. Then a third-party tool is used to translate that to the machine code.

## How does TMG produce an executable?

When you are using TMG, your TMGL program gets translated (compiled) into an intermediate representation first. Then the intermediate representation gets compiled together with the interpreter code into a single executable by a third-party compiler (C compiler in our case).

## Can TMG compile itself? 

Yes, but it still relies on third-party tools, as well as a the interpreter part, which is implemented not in TMG.

Strictly speaking, TMG can only compile itself only into an intermediate representation. To produce an actual executable, it requires on assembler (in case of the original TMG implementation) or C compiler (in case of this port). So TMG is not entirely self-hosting compiler.

## What languages can be parsed by TMG?

In 1970, Alexander Birman showed that TMG can parse all deterministic context-free languages (CFL), as well as some context-sensitive languages (non-CFL), in linear time.

## Can TMG compile ambiguous grammars?

This version of TMG has some (badly documented and untested) builtins for LR-parsing which can help you parse ambiguous grammars. If you ever achieve successful parsing of an ambiguous grammar using TMG, please, let us know!