# Collatz Conjecture


Usage: ./collatz_c [number]

On a machine in which `unsigned long` is 4 bytes, The program above can take values starting from 0 (though it will not be accepted) to 1.024 * 10^4. It will allocate 40000 B (40 kB) on the heap to store those values, so be weary if you're on a machine that doesn't have that much memory to spare.
