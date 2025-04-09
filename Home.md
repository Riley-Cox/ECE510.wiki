# Welcome to Riley Cox's ECE510 wiki!

## Week 1 CodeFest 

### Challenge #4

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

The neuron network files can be seen on this github, the full transcript is provided in a .txt file.

