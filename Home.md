# Collatz Conjecture


Usage: ./collatz_c [number]

On a machine in which `unsigned long` is 4 bytes, it will allocate 40000 B (40 kB) or 10000 times the size of `unsigned long` on the heap to store those values. Be weary if you're on a machine that doesn't have that much memory to spare.
