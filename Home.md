Command used to compile code and measure time:
time g++ C.cpp execute.cpp -o execute


Plan:
1. Make it work for 10 lines (for integers and complex numbers)
2. Research what extra "glue" (prologue epilogue) the c compiler use
3. Figure out how to create and index into array in assembly
4. Convert to an object oriented style