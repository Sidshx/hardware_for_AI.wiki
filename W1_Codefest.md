## Tasks:
1. Pick 3 different Python programs/workloads. E.g.,
a. Differential equation solver
b. Convolutional neural network
c. Traveling Salesman Problem (TSP)
d. Quicksort
e. Matrix multiplication
f. A cryptography algorithm, e.g., AES
g. ...
2. Either write your own code (probably not enough time), download some code, or ask your LLM to
generate examples.
3. Compile the code into Python bytecode. Ask your LLM how to do that. Or look it up. Hint:
py_compile.
4. Disassemble the bytecode and look at the instructions. Hint: dis
1. Can you guess what virtual machine Python uses just by looking at the bytecode?
2. How many arithmetic instructions are there? Hint:
http://vega.lpl.arizona.edu/python/lib/bytecodes.html
3. Write a script that counts the number of each instruction. Hint: ask your LLM.
4. Compare the instruction distribution for your 3 workloads.
5. Use a profiler to measure the execution time and resource usage of your codes. Hint:
cProfile. Hint: snakeviz allows for interactive visualization.
6. Ask your LLM to write you some code to analyze the algorithmic structure and data dependencies
of your code to identify potential parallelism.
7. Now, knowing all these details, what instruction architectures would you build for each of these
workloads?
10. Document all your findings and insights carefully. What did you learn?