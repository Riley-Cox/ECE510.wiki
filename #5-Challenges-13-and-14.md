# Challenge 13
For this challenge I was tasked with taking a [SAXPY](https://developer.nvidia.com/blog/easy-introduction-cuda-c-and-c) CUDA code from NVIDIA and modify it so that it can measure the execution times for different matrix sizes. 
Using ChatGPT, I had to modify the code for me and create a bar plot to visualize the execution times.
Google Colab was used to run the CUDA code. The results can be seen below.

![image](https://github.com/user-attachments/assets/60c5a595-f25c-4a9a-b4f2-62e224c11905)

![image](https://github.com/user-attachments/assets/8dfeb3ca-f318-425b-b481-74039507e77d)

As the results show, the execution time is the largest when the matrix size is the smallest. There is an incredible gap between 2^15 and 2^16 is very large. This looked strange to me, ChatGPT told me it was due to a "warm-up" period for the kernel. This seemed to track as changing the starting matrix size gave similar results. I had ChatGPT create a warmup routine so the data we get is good. The results can be seen below. 

![image](https://github.com/user-attachments/assets/e0ae60e4-4c2e-42f0-88ed-267b34f7c4a2)

![image](https://github.com/user-attachments/assets/45887c35-08c2-4484-81e9-eed6efda886b)

This data looks much better than the previous plot. The next step was to measure the total execution time, including memory transfers. The results of which can be seen below.

![image](https://github.com/user-attachments/assets/3f00c736-a870-44fe-8472-a420955c64bd)

As can be seen by the results, the kernel time largely stays the same as matrix size increases. Total time though, increases exponentially a matrix size increases. The entire transcript of this process can be seen below.

```
**You:**  
Can we modify this code to be able to simulate and measure the execution times for the following matrix sizes: N = 2^15 , 2^16 , ... 2^25

---

**Me:**  
Sure! [Modified C code that writes execution times for multiple matrix sizes and saves them in a CSV file]

---

**You:**  
What does the cuda_runtime library do

---

**Me:**  
`cuda_runtime.h` provides the runtime API functions like memory management, kernel launching, event timing, etc. It abstracts away driver-level calls to make CUDA coding simpler.

---

**You:**  
cuda_runtime.h doesn't seem to exist for me

---

**Me:**  
It comes with the CUDA Toolkit — make sure you’re compiling with `nvcc`, not `gcc`. `gcc` can’t compile `.cu` code directly.

---

**You:**  
I'm compiling with gcc

---

**Me:**  
That’s the issue — you need to compile CUDA code using `nvcc`, not `gcc`. Try: `nvcc your_file.cu -o your_program`

---

**You:**  
Can we observe the execution times in a bar plot

---

**Me:**  
Yes! You can load the CSV in Python and plot execution times using `matplotlib`. I provided Python code to read the CSV and create a bar plot.

---

**You:**  
I don't have outputs

---

**Me:**  
Check if your CUDA code wrote the `timing.csv` file. If running on Colab, make sure to copy it from runtime. Also ensure your CUDA code is executed first.

---

**You:**  
I'm running this on Google Colab, does that change anything

---

**Me:**  
Yes — Google Colab supports CUDA, but you must run `.cu` files with `!nvcc` and use `%%writefile` to save CUDA code first. Also, output files will be in the Colab filesystem.

---

**You:**  
Can we measure the total execution time (including memory transfers and allocations and the kernel execution time only (just the GPU computation)

---

**Me:**  
Yes! I provided updated C code that records **both** total time (alloc + memcpy + kernel + copy back) and **kernel-only time** using CUDA events. Both times are saved to CSV.

---

**You:**  
When I run this code, the execution time of the first matrix size is way larger than the rest

---

**Me:**  
That's expected — the first kernel call initializes the CUDA context, which adds overhead. I suggested adding a warm-up kernel call before timing loops.

---

**You:**  
My barplot shows nothing now

---

**Me:**  
Make sure your Python code reads the updated CSV columns (it now has both `TotalTime_ms` and `KernelTime_ms`). I offered corrected plotting code.

---

**You:**  
Can we go back to just visualizing the execution times

---

**Me:**  
Yes — we can simplify the plot to show just the execution times (either total or kernel-only). I shared simplified plotting code.

---

**You:**  
I want this code with the startup changes you made

---

**Me:**  
I gave you the complete CUDA code with:
- warm-up kernel call (to avoid first-call overhead),
- total and kernel timing,
- CSV logging.

---

**You:**  
Okay, now can we measure the total execution time (including memory transfers and allocations and the kernel execution time only (just the GPU computation)

---

**Me:**  
Yes — I provided updated CUDA code that measures both total and kernel-only times, logs them in CSV, and prints them per matrix size.

---

**You:**  
Can we update the python visualization to show these data points

---

**Me:**  
Yes! I provided updated Python plotting code that shows both total time (blue bars) and kernel-only time (orange bars) for each matrix size.

---

**You:**  
Can we add a log scale

---

**Me:**  
Absolutely — I gave updated Python code where the Y-axis is now logarithmic. This makes timing differences much clearer, especially between total and kernel time.

---

**You:**  
Can you give me our transcript, including my prompts, so I can copy it to my clipboard

---

**Me:**  
✅ [You’re reading this right now! This is your full transcript.]

---
```

# Challenge 14
For this challenge I was tasked with creating a CUDA kernel that can compute the Fibonacci sequence for N numbers. I used ChatGPT to create the kernel program and used Google Colab to run the code. 

I first had ChatGPT create a CUDA kernel version that was able to correctly print out the fibonacci sequence up to 9. Next I had it compare the CUDA version to a sequential version with the execution times of each plotted in python. 
The plot shows the CPU and GPU execution time, it also shows the GPU memory copy time. I included this because it takes up a large fraction of the total execution time. The results can be seen below.

![image](https://github.com/user-attachments/assets/ffd813e1-4885-42d6-9f29-3a91d258dc81)

The GPU/CPU speedup can also be seen below

![image](https://github.com/user-attachments/assets/ad07ae4c-377f-4b14-bbcd-77b290a568aa)

As can be seen, the GPU kernel time has a much slower increase in computation time compared to the CPU. The biggest bottleneck by far is the copying of memory the CUDA program has to do making it not much more efficient than the CPU program.
The full transcript can be seen below.

```
User:
Write a CUDA kernel that computes the Fibonacci sequence for N numbers. E.g., N = 2^20

Assistant:
(Provided code snippet using a simple CUDA kernel for Fibonacci)

User:
My outputs are all zero

Assistant:
(Pointed out possible uninitialized memory or incorrect indexing in kernel)

User:
CUDA error after kernel launch: the provided PTX was compiled with an unsupported toolchain.

Assistant:
(Suggested checking CUDA version, -arch flag, and matching with Colab's GPU driver)

User:
Are we trying to use too many blocks

Assistant:
(Explained grid-stride loop and block/thread limits; suggested using max 65535 blocks in one dimension)

User:
I'm running this on Google Colab

Assistant:
(Confirmed that Colab should work fine with CUDA but version compatibility matters)

User:
Can we also do a separate sequential fibonacci sequence

Assistant:
(Provided CPU sequential Fibonacci function for timing comparison)

User:
Can we plot the execution times of the CUDA implementation and sequential

Assistant:
(Provided Python matplotlib code to read CSV and plot CPU vs GPU execution times)

User:
yes

Assistant:
(Showed automatic version: full code with CSV write, then Python plot code)

User:
What should my expected output be

Assistant:
(Explained that GPU should outperform CPU at larger N; graph should show crossover point)

User:
My GPU time increases with CPU

Assistant:
(Explained that GPU memcpy and kernel overhead can scale linearly if not optimized)

User:
show me the improved version

Assistant:
(Provided improved code to separate GPU kernel time and memory copy time; better timing breakdown)

User:
GPU is increasing linearly

Assistant:
(Explained possible reasons: computation per thread is too big, memory access bottlenecks, kernel launch overhead. Suggested switching to parallel prefix sum Fibonacci version for better scaling)

User:
Can you give me our transcript, including prompts, can give it to me in code blocks

Assistant:
✅ (You are here — providing full transcript)
```




