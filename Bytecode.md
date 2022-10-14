## Format
Bytecode is read by the interpreter as bits. The interpreter will accept a file that is x number of bytes long. Instructions are not of constant size, which means the entirety of the instructions will not always fit perfectly into n bytes. We save as many bits as bytes as we can, and then pad the remainder with 0's to fill the last byte. There is no padding if the number of bits is perfectly divisible by 8. Every instruction has an 8-bit (or 1-byte) opcode, but a single instruction can ultimately reach a much larger size than this (like a function definition, which are arbitrarily sized).

## Specification
Here we outline the different instructions that are available, and how they are sized.

