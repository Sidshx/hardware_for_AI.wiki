# Introduction to CUDA C and C++
- The CUDA programming model is a heterogeneous model in which both the CPU and GPU are used. 
- In CUDA, the _host _refers to the CPU and its memory, while the _device _refers to the GPU and its memory. 
- **Parallelism**: Kernels run across many GPU threads simultaneously.

### Typical CUDA C Workflow
1. Declare and allocate host (CPU) and device (GPU) memory  
2. Initialize data on the host  
3. Copy data from host → device  
4. Launch and execute one or more kernels on the device  
5. Copy results from device → host  
 