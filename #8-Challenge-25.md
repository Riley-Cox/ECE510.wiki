# Challenge 25
For this challenge, we were tasked with creating a SPI module in verilog and python and communicate between the two using cocotb.

This challenge was pretty straight forward and acted as a way for me to get comfortable with cocotb. That said, it did take some time to get it up and running. I found that ChatGPT struggled making a working version and only was able to get the correct data once we slimmed the modules down.

I found that the most important aspect of getting this to work without any headaches was the environment you build it in. I originally tried to do this challenge on a Mac using the MacOS terminal in a python environment. I tried to troubleshoot the issue but ended up giving up.

I recommend using a Linux environment, I used Debian WSL for this challenge. This will give the least amount of headache in terms of environment set up.

To get this working you must use a python environment. This means in the terminal you must run the commands `python3 -m venv venv` and then `source venv/bin/activate`

And have cocotb installed via pip, I also used Icarus verilog as the verilog simulator.

This took a bit of time to get everything working, but after some guidance during debugging from ChatGPT I was able to identify where in the verilog module things weren't working. Making things easier for ChatGPT to fix.

After you are in the python environment and have the necessary libraries you simply need to run `make` and you will see the output of the passing test. The results should look like the image below. 

![image](https://github.com/user-attachments/assets/f1fe79df-336c-4f3c-af5f-d97d282ebd72)

The transcript with ChatGPT can be seen below to show how I achieved this.

```
User:
Can you design a SPI interface that interfaces with a software component in Python and a Verilog component? Preferably using cocotb

Assistant:
[Provides a complete SPI slave in Verilog and a Python cocotb testbench.]

User:
what dependencies do I need to run this?

Assistant:
[Lists Python, cocotb, Verilog simulator (Icarus/Questa), GTKWave, etc.]

User:
What should my python file be called

Assistant:
It should match the MODULE in your Makefile. So if MODULE = test_spi, then the file should be test_spi.py

User:
[uploads screenshot of ValueError: Unresolvable bit in binary string: 'z']

Assistant:
You're reading a high-impedance value ('z') from MISO. Replace this line:

    recv_byte = (recv_byte << 1) | int(miso.value)

With:

    bit_val = miso.value.binstr
    if bit_val in ('0', '1'):
        recv_byte = (recv_byte << 1) | int(bit_val)
    else:
        recv_byte = (recv_byte << 1)

User:
[uploads screenshot of AttributeError: 'ModifiableObject' object has no attribute 'valu']

Assistant:
Typo: use `.value`, not `.valu`:

    bit_val = miso.value.binstr

User:
[uploads screenshot: Expected 0xA5, got 0x00]

Assistant:
Likely cause: tx_data isn't latched before SPI starts. Add this before transfer:

    dut.tx_data.value = 0xA5
    await Timer(10, units="ns")

And make sure cs_n is toggled:

    cs_n = 1
    await Timer(10, units="ns")
    cs_n = 0

User:
Im still getting the same thing

Assistant:
Then your Verilog is only loading shift_reg_tx when cs_n goes high. Instead, load it on cs_n falling edge or when cs_n is low and bit_cnt == 0.

User:
I now get 0xFF

Assistant:
This means MISO is being driven, but shift_reg_tx was never loaded with tx_data. Ensure:

- tx_data is assigned before cs_n goes low
- shift_reg_tx <= tx_data happens when bit_cnt == 0

User:
[uploads screenshot of simulator crash]

Assistant:
Icarus Verilog likely crashed due to bad $display. Use:

    $display("TX = %b", shift_reg_tx);

or remove $display lines for now.

User:
simulator is still failing

Assistant:
Use a minimal working spi_slave.sv (with static miso = 1'b0 or hardcoded value) and see if it runs. That will isolate the issue.

User:
okay the test passed with the simple models

Assistant:
Great! That means the simulator setup is fine. Now we can reintroduce shift logic and test step by step.

User:
Can we make the python testbench better

Assistant:
[Provides refactored Python testbench with SPIMaster class, test vector loop, and clear logging]

User:
[uploads screenshot: Expected 0xA5, got 0x00]

Assistant:
That likely means shift_reg_tx is never loading tx_data. Ensure:

    dut.tx_data.value = expected_recv
    await RisingEdge(dut.clk)
    await Timer(10, units="ns")

Also confirm bit_cnt resets between transfers.

User:
[uploads screenshot: Received 0xFF, expected 0xA5]

Assistant:
This means tx_data is not loading into shift_reg_tx. Use $display in Verilog to confirm shift_reg_tx is assigned.

User:
The display statement shows that tx_data is A5

Assistant:
Then shift_reg_tx is likely getting overwritten immediately. Make sure you only shift on falling SCLK and load tx_data cleanly.

User:
The shifting logic is never triggering

Assistant:
You're sampling sclk with clk (sclk_prev), but sclk is driven manually in Python. So sclk_prev never sees the edge. Fix by using:

    always_ff @(posedge sclk) // for receiving
    always_ff @(negedge sclk) // for shifting

User:
Can you generate the module with the new changes for me

Assistant:
[Provides updated spi_slave.sv using posedge sclk for receive and negedge sclk for transmit, and loading tx_data via clk]

User:
Perfect we pass the test

Assistant:
🎉 YES! You're now fully passing — everything works!

User:
Can you give me the transcript of this conversation, including prompts, in plain text with code tags so that I can copy it

Assistant:
[This is the transcript you're reading now.]
```
