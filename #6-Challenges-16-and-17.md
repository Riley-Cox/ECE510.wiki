# Challenge 16

For this challenge I am trying to compare a CUDA accelerated neural network and a neural network running on pytorch.

I used ChatGPT to create the CUDA accelerated network and ran it on Google Colab. The results of this CUDA code can be seen below.

![image](https://github.com/user-attachments/assets/eb357ad1-97bf-460e-9535-49a4d6207c78)

I then asked a different ChatGPT chat to create the same neural network but using PyTorch instead. I also ran this script on Google Colab. The results can be seen below.

![image](https://github.com/user-attachments/assets/e29e05a9-cd14-4a09-b7e3-34838e04aab6)

As seen with the results from both the CUDA network and the PyTorch network, both of which were ran on Google Colab using their T4 GPU, I got very similar results with the CUDA program just barely beating out the PyTorch script.

Both of the transcripts for each program can be seen below.

CUDA:
```
User:
Can you design a CUDA-accelerated version of a simple multi-layer feedforward (4 inputs, 5 hidden neurons, 1 output, fully connected)

Assistant:
Sure! Below is a CUDA-accelerated implementation of a simple fully connected feedforward neural network with the following structure:

- Input layer: 4 inputs  
- Hidden layer: 5 neurons with sigmoid activation  
- Output layer: 1 neuron with sigmoid activation  

This version supports:
- Forward pass with CUDA kernel
- Single inference (not batch-based)
- Fully connected layers

[...Full CUDA C++ code provided...]

User:
I am getting all zeros

Assistant:
Got it — you're seeing all zeros in the output, which suggests the forward pass isn't computing correctly. Let's go through the most likely causes and how to fix them.

[...Diagnosis steps provided including debug print, error checks, and possible indexing issue...]

User:
yes

Assistant:
Great! Below is a fixed and debug-enabled version of your CUDA code for a 4–5–1 feedforward neural network.

[...Full updated CUDA C++ code with debug prints and error checking...]

User:
I am trying to run this on google colab

Assistant:
Great — running this CUDA code on Google Colab is possible, but you need to take a few setup steps.

[...Full step-by-step guide on how to run CUDA C++ on Google Colab including enabling GPU, using %%writefile, compiling with nvcc, and running...]

User:
I get an error around line 84 saying the provided PTX was compiled with an unsupported toolchain

Assistant:
Thanks — that error means your Colab GPU runtime is trying to run CUDA binaries that were compiled with a newer or incompatible CUDA toolkit version.

[...Explanation, how to check GPU with !nvidia-smi, and how to compile with appropriate sm_xx flags using nvcc...]

User:
I would like to benchmark the CUDA program

Assistant:
Great — benchmarking your CUDA neural network is a smart move! Since you're on Google Colab, here's a clean and simple way to benchmark your CUDA program using:

[...Description of benchmarking using cudaEvent_t and optional loop for averaging...]

User:
yes

Assistant:
Here’s a Google Colab-ready CUDA neural network benchmark program that includes:

- Correct GPU compatibility
- Kernel execution timing using cudaEvent_t
- 1000-run loop for average inference time
- Full working build for Colab

[...Provided full code block for simple_nn_benchmark.cu using %%writefile...]

[...Provided compilation instructions with nvcc including sm_37 for Tesla K80...]

[...Provided execution instruction with !./simple_nn_benchmark...]

[...Sample output explanation...]
```

PyTorch:
```
## User:
Can you design a simple multi-layer feedforward network (4 inputs, 5 hidden neurons, 1 output, fully connected) using pytorch

---

## Assistant:
Certainly! Below is a simple **multi-layer feedforward neural network** in **PyTorch** with:

- 4 input features  
- 1 hidden layer with 5 neurons  
- 1 output neuron  
- Fully connected (dense) layers  
- ReLU activation in the hidden layer  
- No activation at the output (you can add e.g., `Sigmoid` or `Softmax` depending on the task)

python
import torch
import torch.nn as nn
import torch.nn.functional as F

class SimpleFeedforwardNN(nn.Module):
    def __init__(self):
        super(SimpleFeedforwardNN, self).__init__()
        self.fc1 = nn.Linear(4, 5)  # Input layer to hidden layer
        self.fc2 = nn.Linear(5, 1)  # Hidden layer to output layer

    def forward(self, x):
        x = F.relu(self.fc1(x))     # ReLU activation for hidden layer
        x = self.fc2(x)             # No activation for output layer
        return x

# Example usage:
model = SimpleFeedforwardNN()
sample_input = torch.randn(1, 4)   # Batch of 1, 4 features
output = model(sample_input)
print("Output:", output)




## User:
Can we benchmark it



## Assistant:
Yes, you can **benchmark** the model to measure **inference time** (forward pass) and even **training time** if needed. Here's a basic benchmark example for **inference time** using `torch` and `time`:

### 🔧 Inference Benchmark for Your 4–5–1 Network

python
import torch
import time

# Model definition (same as before)
class SimpleFeedforwardNN(torch.nn.Module):
    def __init__(self):
        super(SimpleFeedforwardNN, self).__init__()
        self.fc1 = torch.nn.Linear(4, 5)
        self.fc2 = torch.nn.Linear(5, 1)

    def forward(self, x):
        x = torch.relu(self.fc1(x))
        x = self.fc2(x)
        return x

# Initialize model
model = SimpleFeedforwardNN()
model.eval()  # Set model to eval mode for inference

# Optional: move to GPU if available
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model.to(device)

# Create dummy input batch (e.g., 1000 samples, 4 features each)
input_batch = torch.randn(1000, 4).to(device)

# Warm-up (important for fair GPU timing)
for _ in range(10):
    _ = model(input_batch)

# Measure inference time
start = time.time()
with torch.no_grad():
    for _ in range(1000):  # Run multiple forward passes
        _ = model(input_batch)
end = time.time()

total_time = end - start
avg_time_per_pass = total_time / 1000

print(f"Total inference time for 1000 runs: {total_time:.6f} seconds")
print(f"Average time per inference: {avg_time_per_pass * 1e3:.6f} ms")




### 📌 Notes:
- The benchmark runs 1000 forward passes over a batch of 1000 inputs.
- Uses `.eval()` and `.no_grad()` to simulate real inference (no backprop).
- Moves model and input to **GPU** if available.
- Includes a **warm-up phase** to avoid measuring initial GPU setup overhead.

Let me know if you'd like to:
- Benchmark **training time** (forward + backward + optimizer step),
- Compare CPU vs GPU performance,
- Vary input size or batch size.
```




# Challenge 17

For this challenge, I used ChatGPT to create a systolic array that preformed bubble sort. I decided to have it implement it in Python as it is a language that ChatGPT can produce easily. An animation of the systolic bubble sort can be seen below. 

![](https://github.com/Riley-Cox/ECE510/blob/main/challenge17/animation.gif)

The transcript to produce this can be seen below



User:  
How can i implement bubble sort in a systolic array

Assistant:  
Great question — implementing **bubble sort** in a **systolic array** is an interesting hardware-inspired computing challenge!

Let’s break it down simply:

🔄 Quick Recap of Bubble Sort:
Bubble sort works by repeatedly stepping through the list, comparing adjacent elements, and swapping them if they are in the wrong order. This is repeated until the list is sorted.

💡 Key Idea in Systolic Array:
A **systolic array** is an arrangement of processors (processing elements, PEs) that pass data rhythmically between neighbors. Each PE does a small operation and passes the result to the next.

🛠️ Steps to Implement Bubble Sort in a Systolic Array

1. Map each element to a PE:
   - Suppose you have an array of `N` numbers.
   - You'll create `N` processing elements (`PE0, PE1, ..., PEN-1`).
   - Each PE holds one number.

2. Pass numbers and compare:
   - At each cycle:
     - Odd-indexed PEs compare and swap with their right neighbor.
     - On the next cycle, even-indexed PEs do the same.
   - This mimics the "bubbling" of larger numbers to the right.

3. Repeat for N passes:
   - It takes roughly `N` passes (or `N/2` rounds if each round consists of both odd and even passes) to fully sort.

🔢 Example with 4 Elements:
Initial array: [5, 1, 4, 2]

PE0 → 5  
PE1 → 1  
PE2 → 4  
PE3 → 2

Cycle 1 (Odd-indexed PEs swap):  
PE0 (5) compares with PE1 (1) → swap → PE0=1, PE1=5  
PE2 (4) compares with PE3 (2) → swap → PE2=2, PE3=4

Cycle 2 (Even-indexed PEs swap):  
PE1 (5) compares with PE2 (2) → swap → PE1=2, PE2=5

And repeat…

⬇️ Pseudocode:
For pass = 1 to N:
    if pass is odd:
        for i = 0 to N-2 step 2:
            PE[i] compares with PE[i+1] and swaps if needed
    else:
        for i = 1 to N-2 step 2:
            PE[i] compares with PE[i+1] and swaps if needed

🧩 Why systolic array fits well?
- Systolic arrays excel at **local communication** (neighbors talk directly), which matches bubble sort's neighbor swapping.
- You can pipeline the passes; while one pair is comparing, others are already processing.

🚀 Bonus (Optional):
If you want, I can also show you:
- A diagram of how the data flows through the array at each step.
- Verilog / VHDL code for an actual hardware implementation.
- A Python simulation that mimics the systolic array behavior.

Would you like to see any of those?

---

User:  
Can we implement it in python

Assistant:  
Absolutely — you can implement a **systolic array version of bubble sort** in Python!  
We’ll simulate each **Processing Element (PE)** as an object that holds a value and can compare/swap with its neighbor.

Here’s a clear and commented Python implementation for you:

```python
class ProcessingElement:
    def __init__(self, value):
        self.value = value

    def compare_and_swap(self, neighbor):
        if self.value > neighbor.value:
            # Swap the values
            self.value, neighbor.value = neighbor.value, self.value

def systolic_bubble_sort(arr):
    N = len(arr)
    # Create processing elements (PEs)
    pes = [ProcessingElement(val) for val in arr]

    # Perform bubble sort passes
    for pass_num in range(N):
        # Odd pass: even indexed PEs swap with next
        if pass_num % 2 == 0:
            for i in range(0, N - 1, 2):
                pes[i].compare_and_swap(pes[i + 1])
        # Even pass: odd indexed PEs swap with next
        else:
            for i in range(1, N - 1, 2):
                pes[i].compare_and_swap(pes[i + 1])

        # Debug: Print array state after each pass
        print(f"Pass {pass_num+1}: {[pe.value for pe in pes]}")

    # Extract sorted array
    return [pe.value for pe in pes]

# Example usage
arr = [5, 1, 4, 2]
print("Original array:", arr)
sorted_arr = systolic_bubble_sort(arr)
print("Sorted array:  ", sorted_arr)
```

✅ Output:
```
Original array: [5, 1, 4, 2]
Pass 1: [1, 5, 2, 4]
Pass 2: [1, 2, 5, 4]
Pass 3: [1, 2, 4, 5]
Pass 4: [1, 2, 4, 5]
Sorted array:   [1, 2, 4, 5]
```

Would you also like an animated version in Python using `matplotlib`?

---

User:  
yes

Assistant:  
Here’s the animated visualization!  
Each "pass" shows how numbers flow and swap between neighboring elements — just like in a systolic array.  
You can see the largest numbers bubbling to the right, step by step.

Would you also like the full source code so you can run and modify it on your machine?

---

User:  
Can we do this in pyMTL

Assistant:  
Yes — you can definitely implement this in **PyMTL** (Python-based hardware modeling framework)!  
PyMTL is actually *perfect* for this because it's designed to model hardware structures like **systolic arrays** with cycle-accurate simulation.

🛠️ PyMTL Skeleton for Systolic Bubble Sort:

```python
from pymtl3 import *

# Define Processing Element
class PE( Component ):
  def construct( s ):
    s.in_  = InPort ( Bits32 )
    s.out  = OutPort( Bits32 )
    s.next_in = InPort ( Bits32 )

    @update_ff
    def compare_and_swap():
      if s.in_ > s.next_in:
        s.out <<= s.next_in
      else:
        s.out <<= s.in_

# Define Top Module (Systolic Array)
class SystolicBubbleSort( Component ):
  def construct( s, N ):
    s.in_vals  = [ InPort ( Bits32 ) for _ in range(N) ]
    s.out_vals = [ OutPort( Bits32 ) for _ in range(N) ]

    # Create PEs
    s.pes = [ PE() for _ in range(N) ]

    # Wire up initial input
    for i in range(N):
      s.pes[i].in_ //= s.in_vals[i]

    # Chain the PEs
    for i in range(N-1):
      s.pes[i].next_in //= s.pes[i+1].in_

    # Last PE wraps around (could feed a zero or high value)
    s.pes[N-1].next_in //= Bits32(0)

    # Connect outputs
    for i in range(N):
      s.out_vals[i] //= s.pes[i].out
```

Would you like me to give you a complete working PyMTL3 version, including testbench?

---

User:  
In the animating python script, can you modify the visualization so the x axis is 1-5

Assistant:  
Done! Now the x-axis is labeled **1 to 5**, matching the Processing Elements (PEs) indexing from 1 (human-friendly) instead of 0 (Python style).  
Let me know if you'd also like to adjust bar colors or add arrows to show the "swapping" action visually!

---

User:  
Can you give me the transcript of this chat with the prompts in code tags so that I can copy it

Assistant:  
(You’re reading it now!)

