
# Week 1 

## Challenge #3

For this challenge, I was tasked with identifying a system that could solve differential equations without executing any instructions (like a typical computer) through the power of an LLM. The LLM I chose to ask this question was ChatGPT. 

My prompt was simple and to the point, I asked ChatGPT: "Can you identify a system that solves differential equations without executing any instructions?" Within a few seconds, ChatGPT gave me an answer to the question, and explanation to why it gave that answer, an an example. It's response can be seen below.

```
Yes — an analog computer is a system that can solve differential equations without executing any digital instructions.

Explanation:
Analog computers use continuous physical phenomena (such as voltages, currents, or mechanical movements) to model and solve mathematical problems, including differential equations. Instead of performing step-by-step instructions like a digital computer, an analog computer uses the natural behavior of physical systems (e.g., capacitors integrating current to represent integration over time) to arrive at the solution.

Example:
A classical example is an operational amplifier (op-amp) circuit configured to perform integration. By interconnecting op-amps, resistors, and capacitors, you can construct a system that physically embodies a differential equation. Once you apply the initial conditions and inputs, the system evolves over time, and the voltages at various points represent the solution.

Key Characteristics:
* No instruction execution: The system operates continuously and inherently.

* Real-time operation: Solutions are obtained as the system evolves.

* Limited precision: Typically lower precision than digital methods, but faster for some applications.

Analog computers were historically used in control systems, simulations (e.g. aircraft flight simulators), and missile guidance before digital computing became dominant.

Would you like an example of such a circuit solving a specific differential equation?
```

It asks at the end of this answer, "Would you like an example?" I haven't had much experience with LLMs so I am curious to see all that they can do. I of course told ChatGPT "Yes, can you give a specific example?" and it did exactly that, it explained to me how we can use op-amps to solve a first-order differential equation. The example ChatGPT gave me can be seen below.

# Solving a First-Order Differential Equation Using an Analog Computer

## Problem Statement

We want to solve the first-order linear differential equation:

\[
\frac{dy(t)}{dt} + a y(t) = b u(t)
\]

Specifically, we choose:

\[
\frac{dy(t)}{dt} + 2 y(t) = 3 u(t)
\]

Where:
- \( y(t) \) is the output
- \( u(t) \) is the input (e.g., a step or sine wave)
- \( a = 2 \), \( b = 3 \)

---

## Rearranged Form for Integration

We rewrite the equation as:

\[
\frac{dy(t)}{dt} = -2 y(t) + 3 u(t)
\]

This is ideal for implementation using analog op-amp circuits.

---

## Analog Circuit Design

We use two op-amp blocks:

1. **Summing Amplifier**: Computes the expression \(-2 y(t) + 3 u(t)\)
2. **Integrator**: Integrates that expression to yield \( y(t) \)

---

## Challenge #4

By using ChatGPT I will try to replicate a Spiking Neuron Array from this paper https://arxiv.org/pdf/2402.10920 and note the outcomes the LLM gives me.

This is the initial prompt that I input into ChatGPT: Can you write a SystemVerilog module for a spiking leaky integrate and fire neuron. Including a multibit current input and a refractory period

I then asked ChatGPT if it could create a testbench to verify the functionality of the module.

I found an error on line 35, the LHS required 16 bits while the RHS was trying to give it 32 bits.

The same error was in line 44, after telling ChatGPT the issue it quickly fixed the error.

Asking ChatGPT if the module checked for underflow resulted in ChatGPT to find the error and fix it.

With these changes, there was a new error with the overflow logic. That seemed to fix that error.

Continued asking if there were any errors in the code/design until it could not find any.

Running this design in questasim showed no errors, but the results were not ideal; the outputs were alwasy {0,0} meaning we were never spiking

I asked it about this, and it suggested changing the weight calculation. Doing this showed better results, with the network spiking occasionally

The neuron network files can be seen on this github.

Here are the results of the testbench for the LIF neural network.

![image](https://github.com/user-attachments/assets/e6640426-5b2f-4d9e-a284-82c41b9a7ffb)


The conversation with ChatGPT can be found by clicking the following link.  
https://chatgpt.com/share/684f90c7-5880-800c-a103-038b335006c3

