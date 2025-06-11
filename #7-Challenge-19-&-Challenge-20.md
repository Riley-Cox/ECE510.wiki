# Challenge 19
For this challenge we were tasked with creating a binary LIF neuron with one input. 

I found that, like with most HDL, ChatGPT had some trouble creating the module. The first implementation had trouble outputting spikes and when trying to fix the issue ChatGPT seemed to add to the list of problems the module had. 

It was then that I decided to try it again in a different chat. I gave this chat the same prompt as the previous and gave it a screenshot of the simplified rule given on the challenge page.

![image](https://github.com/user-attachments/assets/6cff2954-1e82-47c1-8d49-dcdd055ecf17)

The testbench this chat created was a lot more helpful than the previous ones, it displayed the potential which made it easy to see what was going wrong when I first simulated it; it wasn't running enough tests and the default threshold was too high. I lowered the threshold and increased the number of tests and then from what I and ChatGPT could see I had a working module. The results can be seen below.

![image](https://github.com/user-attachments/assets/eeeebd65-f38c-480d-b41e-68c16d2a9d4f)

The entire transcript between me and the chat that made the working module can be seen below.

```
User:
Can you design a verilog implementation of a simple binary LIF neuron with a single input and a testbench with error checking that shows: constant input below threshold, input that accumulates until reaching threshold, leaked with no input, and strong input causing immediate spiking

ChatGPT:
[Provides Verilog LIF neuron and testbench]

User:
[uploads simulation screenshot]
We fail the first test so shouldn’t we fix that

ChatGPT:
You're absolutely right — failing the first test means the core behavior is broken.
[Explains accumulation beats leak, proposes logic fix, suggests leak-before-input approach]

User:
[uploads updated simulation]
With that updated module I get this

ChatGPT:
Test failures still persist. Explains Verilog assignment order causes leak to be overridden. Recommends final fix using `temp_potential` to stage leak → input → spike check.

[Provides final corrected module]

User:
[uploads doc screenshot]
This is how the module should be set up

ChatGPT:
Explains model using P(t) = λP(t-1) + I(t), spike on threshold, fixed-point Q4.4 support needed. Provides new module using Q4.4, leak factor, binary input.

User:
yes i would like a testbench

ChatGPT:
Provides full testbench for Q4.4 LIF neuron with all 5 tests and detailed formatting

User:
[uploads simulation]
Can we add more time for the tests so we can see them spiking

ChatGPT:
Yes, extends all test loops to 10–15 cycles and improves output formatting with `<<< spike` marker.

User:
[uploads simulation]
I changed the threshold and now we are seeing spiking

ChatGPT:
Confirmed! All behaviors validated:
- Spiking
- Reset
- Leak
Recommends further ideas like multi-input, refractoriness, network integration.

User:
Why don't i see a spike in test 5

ChatGPT:
Explains: spike decision is made **after** leak + input. So setting potential = threshold is not enough — leak pulls it below. Provides 2 fixes:
- Force pre-leak potential higher
- Add input after setting potential
Gives working values (e.g., 85 with input to spike after leak)

User:
Can you give me the transcript of this chat including prompts in a code tag block so i can copy it

ChatGPT:
[You are here]
```

# Challenge 20

For this challenge, I created a 4x4 resistive crossbar that correctly calculates the dot product of a 4x1 input vector. I did this by asking ChatGPT to create the crossbar as a SPICE netlist and I then ran it in LTSpice.

The first iteration it gave me gave incorrect output values, once I told ChatGPT this and provided a screenshot of the outputs it gave me a new netlist which gave correct outputs.

Here is the working netlist that ChatGPT created.

![image](https://github.com/user-attachments/assets/f4703ced-9963-4970-afb3-7136e247cdbb)

And here is the LTSpice output for the netlist.

![image](https://github.com/user-attachments/assets/3032b505-0a52-4b2f-9112-9f42a1475658)

Here is the transcript of how I got ChatGPT to create this netlist.


```
**User:**  
Can you design SPICE code for a 4x4 resistive crossbar with fixed resistances and demonstrate that the resulting output currents represent the product of the 4x1 input vector and the 4x4 weight matrix

**Assistant:**  
Sure! Below is a basic SPICE netlist that models a **4×4 resistive crossbar** array with **fixed resistors** and shows how the **output currents** represent the **dot product of a 4×1 input voltage vector** and the **4×4 conductance (1/R) matrix**.
```


### 📘 **SPICE Concept Overview**
- Each crosspoint in the array is a **resistor** \( R_{ij} \), encoding weight \( W_{ij} = 1 / R_{ij} \).
- Inputs: Voltages \( V_1, V_2, V_3, V_4 \) applied to horizontal lines.
- Outputs: Currents \( I_1, I_2, I_3, I_4 \) collected from vertical columns, with bottom ends grounded through 0V sources for current measurement.
- The output current for column \( j \):  
  \[
  I_j = \sum_{i=1}^{4} \left( \frac{1}{R_{ij}} \cdot V_i \right)
  \]



### ⚙️ **4×4 Resistive Crossbar SPICE Netlist**


spice
* 4x4 Resistive Crossbar Array

* Input voltage sources (V1 to V4)
V1 in1 0 DC 0.5
V2 in2 0 DC 0.3
V3 in3 0 DC 0.7
V4 in4 0 DC 1.0

* Column output nodes
* Resistors R_ij connecting in_i to out_j
* Weights (conductance) are encoded in resistance values

* Column 1
R11 in1 out1 1k
R21 in2 out1 2k
R31 in3 out1 1k
R41 in4 out1 4k

* Column 2
R12 in1 out2 2k
R22 in2 out2 2k
R32 in3 out2 1k
R42 in4 out2 1k

* Column 3
R13 in1 out3 1k
R23 in2 out3 1k
R33 in3 out3 2k
R43 in4 out3 2k

* Column 4
R14 in1 out4 4k
R24 in2 out4 1k
R34 in3 out4 2k
R44 in4 out4 1k

* Current measurement: each output connected through a 0V source to ground
Iout1 out1 0 0
Iout2 out2 0 0
Iout3 out3 0 0
Iout4 out4 0 0

* Simulation control
.op
.end


---

### ✅ **How to Run**
- Use any SPICE simulator (e.g., NGSPICE, LTspice).
- The `.op` analysis gives you the **DC operating point**: look at the **currents through the `Iout1` to `Iout4` voltage sources**.
- These currents represent:
  \[
  I_j = \sum_{i=1}^4 V_i \cdot \left( \frac{1}{R_{ij}} \right)
  \]
  which is the **dot product** of the input vector and the conductance vector for each column.

---

### 🔍 **Example Output Interpretation**

Using:
- Input vector \( \mathbf{V} = [0.5, 0.3, 0.7, 1.0] \)
- Resistance matrix \( R_{ij} \) as defined above

The conductance (weight) matrix \( G_{ij} = 1/R_{ij} \) will be:
```
Column 1: [1/1k, 1/2k, 1/1k, 1/4k] = [1m, 0.5m, 1m, 0.25m]
Column 2: [0.5m, 0.5m, 1m, 1m]
Column 3: [1m, 1m, 0.5m, 0.5m]
Column 4: [0.25m, 1m, 0.5m, 1m]


Then compute:
- \( I_1 = 0.5×1m + 0.3×0.5m + 0.7×1m + 1.0×0.25m = 0.5 + 0.15 + 0.7 + 0.25 = 1.6 \text{ mA} \)
- Similarly for \( I_2, I_3, I_4 \)

These will match the simulator output.

---

**User:**  
[uploads screenshot of SPICE output]

**Assistant:**  
Thanks for sharing the SPICE output! Here's what I observe and how to interpret it:

---

### ✅ **Voltages at Inputs and Outputs**

From the output:

| Node     | Voltage (V) |
|----------|-------------|
| `in1`    | 0.5         |
| `in2`    | 0.3         |
| `in3`    | 0.7         |
| `in4`    | 1.0         |
| `out1`   | 0.581818    |
| `out2`   | 0.7         |
| `out3`   | 0.55        |
| `out4`   | 0.645455    |

Looks correct—input vector is `[0.5, 0.3, 0.7, 1.0]`, and the output node voltages are settled based on the conductance matrix.

---

### ⚠️ **Zero Currents Through Iout1–Iout4**

| Element   | Current (A) |
|-----------|-------------|
| `Iout1`   | 0           |
| `Iout2`   | 0           |
| `Iout3`   | 0           |
| `Iout4`   | 0           |

This is **not expected**—the `IoutX` current sources should have nonzero current values if they’re correctly placed to measure current flowing from each `outX` node to ground.

---

### 🔍 **Why Are `IoutX` Currents Zero?**

Your `.op` simulation calculates the DC operating point, but:

- In many SPICE engines, current through a **zero-volt voltage source** (which is how current is *typically* measured) should show up as nonzero *if connected correctly*.
- You might have declared `Iout1`–`Iout4` as independent current sources (which would act as drivers), rather than **0V voltage sources**, which act as **current meters**.

---

### ✅ **How to Fix It**

Ensure your SPICE netlist uses **voltage sources** (not current sources) like this:

spice
Vmeas1 out1 0 DC 0
Vmeas2 out2 0 DC 0
Vmeas3 out3 0 DC 0
Vmeas4 out4 0 DC 0


Then, in the `.op` output, check the current through `Vmeas1`, `Vmeas2`, etc.

You’ll see lines like:

I(Vmeas1): 1.6e-3  (or something similar)

That gives you the **column-wise current**, representing the **dot product of input vector × conductance column**.

Would you like a corrected version of your netlist with these voltage sources added for proper current measurement?

**User:**  
yes

**Assistant:**  
Here's a corrected SPICE netlist for your **4×4 resistive crossbar** that properly measures the **output currents** using **0V voltage sources** (`Vmeas1`–`Vmeas4`). These act as **current meters** in SPICE:

---

### ✅ **Corrected 4×4 Crossbar SPICE Netlist**

```
spice
* 4x4 Resistive Crossbar Array with Proper Current Measurement

* Input voltages (input vector: [0.5, 0.3, 0.7, 1.0])
V1 in1 0 DC 0.5
V2 in2 0 DC 0.3
V3 in3 0 DC 0.7
V4 in4 0 DC 1.0

* Crossbar resistors (weights = 1 / R)
* Column 1
R11 in1 out1 1k
R21 in2 out1 2k
R31 in3 out1 1k
R41 in4 out1 4k

* Column 2
R12 in1 out2 2k
R22 in2 out2 2k
R32 in3 out2 1k
R42 in4 out2 1k

* Column 3
R13 in1 out3 1k
R23 in2 out3 1k
R33 in3 out3 2k
R43 in4 out3 2k

* Column 4
R14 in1 out4 4k
R24 in2 out4 1k
R34 in3 out4 2k
R44 in4 out4 1k

* Current measurement with 0V voltage sources
Vmeas1 out1 0 DC 0
Vmeas2 out2 0 DC 0
Vmeas3 out3 0 DC 0
Vmeas4 out4 0 DC 0

* Simulation command
.op
.end


---

### 📌 **How to Read the Output**
After running this `.op` simulation, look for these lines:

```
I(Vmeas1): ...
I(Vmeas2): ...
I(Vmeas3): ...
I(Vmeas4): ...
```

Each current value represents the **dot product** of the 4×1 input voltage vector and the corresponding column of the conductance matrix \( G = 1/R \).

**User:**  
Can you show me the expected output for this netlist

**Assistant:**  
Absolutely! Let's compute the **expected output currents** manually based on the netlist you have.

---

### ✅ **Given Input Vector**
From voltage sources:
\[
\mathbf{V}_{\text{in}} = \begin{bmatrix}
0.5 \\
0.3 \\
0.7 \\
1.0
\end{bmatrix}
\]

---

### ✅ **Resistance Matrix \( R_{ij} \) and Conductance Matrix \( G_{ij} = 1/R_{ij} \)**

|        | Col 1 | Col 2 | Col 3 | Col 4 |
|--------|--------|--------|--------|--------|
| **R11–R41** | 1k | 2k | 1k | 4k |
|            | 2k | 2k | 1k | 1k |
|            | 1k | 1k | 2k | 2k |
|            | 4k | 1k | 2k | 1k |

Convert each to conductance in Siemens (S = 1/Ω):

|        | Col 1        | Col 2        | Col 3        | Col 4        |
|--------|--------------|--------------|--------------|--------------|
| Row 1  | 1.0e-3       | 0.5e-3       | 1.0e-3       | 0.25e-3      |
| Row 2  | 0.5e-3       | 0.5e-3       | 1.0e-3       | 1.0e-3       |
| Row 3  | 1.0e-3       | 1.0e-3       | 0.5e-3       | 0.5e-3       |
| Row 4  | 0.25e-3      | 1.0e-3       | 0.5e-3       | 1.0e-3       |

---

### 🧮 **Expected Output Currents**
Use:
\[
I_{\text{out},j} = \sum_{i=1}^{4} V_{\text{in},i} \cdot G_{ij}
\]

#### 🔹 Output Current `Iout1` (Column 1):

\[
I_1 = 0.0005 + 0.00015 + 0.0007 + 0.00025 = \boxed{1.6\ \text{mA}}
\]

#### 🔹 Output Current `Iout2` (Column 2):

\[
I_2 = 0.00025 + 0.00015 + 0.0007 + 0.001 = \boxed{2.1\ \text{mA}}
\]

#### 🔹 Output Current `Iout3` (Column 3):

\[
I_3 = 0.0005 + 0.0003 + 0.00035 + 0.0005 = \boxed{1.65\ \text{mA}}
\]

#### 🔹 Output Current `Iout4` (Column 4):

\[
I_4 = 0.000125 + 0.0003 + 0.00035 + 0.001 = \boxed{1.775\ \text{mA}}
\]

---

### ✅ **Expected Results**

| Output     | Expected Current (A) | mA |
|------------|----------------------|-----|
| `I(Vmeas1)` | 0.0016               | 1.6 mA |
| `I(Vmeas2)` | 0.0021               | 2.1 mA |
| `I(Vmeas3)` | 0.00165              | 1.65 mA |
| `I(Vmeas4)` | 0.001775             | 1.775 mA |

# Some Extra Work

I also created a python script that visualizes the crossbar with conductance heatmap and expected vs actual graphs. 

![image](https://github.com/user-attachments/assets/2d374563-b83b-47b7-a0f9-2dcb736c5b29)


