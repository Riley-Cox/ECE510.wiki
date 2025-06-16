# ECE 510 Project Wiki Introduction
Welcome to my project wiki page. This wiki page will mainly be written in an informal blog style as I progress through my project. I will be talking about my thoughts about certain aspects of the project, what I think is working and not working. I'll be documenting any achievements large and small, as well as any setbacks I experience. The work done in this project relied heavily on the use of an LLM, in this case ChatGPT. The LLM was used for profiling, module designs, and test bench designs. I attempted to modify code by myself as little as possible to see how far just using an LLM like ChatGPT could take me.

# Heilmeier Questions
```
1. What are you trying to do?

I am trying to accelerate text detection/text recognition for the text extraction unit in PaddleOCR. This is the largest bottleneck for the OCR, being able to accelerate this workload would improve performance dramatically.

2. How is it done today, and what are the limits of current practice?

Today it is all done in software. PaddleOCR is the fastest and most accurate open source OCR, though it still has large bottlenecks in its neural networks.

3. What is new in your approach, and why do you think it will be successful?

I will be attempting to accelerate the OCR by putting the bottlenecks in hardware. Implementing the workload in hardware will allow it to be parallelized improving performance. 

4. Who cares? If you are successful, what difference will it make?

By accelerating the workload by putting into an ASIC we would see dramatic improvements in the workloads performance. This will be helpful when extract text from large documents and for translating text. 

5. What are the risks?

The largest risk is not being able to implement it in hardware at all. Implementing the text detection in hardware may be too large of a task to accomplish in the amount of time we have. 

6. How much will it cost?

The only cost will be the fabrication of the ASIC if I ever decide to pursue that.

7. How long will it take?

The full HDL implementation of the workload will hopefully not take me too long, a few weeks to get a fleshed out HDL design, and some extra time to reiterate on the design.

8. What are the midterm and final “exams” to check for success?

The midterm will be a working HDL design that is able to complete its task. The final exam will be and updated design that can show improvements over the original software implementation.
```

# Speeding up document parsing and text extraction
The project idea that I landed on was analyzing a document parser/text extractor workload and benchmarking it to discover its bottlenecks with the hope of being able to model that area in hardware to improve workload performance. The specific workload I will be using for this project is [LayoutParser](https://github.com/Layout-Parser/layout-parser).

It took some time to get everything set up for LayoutParser, having to create a conda environment and going through some loopholes to download old versions of python packages, I got it able to run. I asked ChatGPT to create me a simple python script that will use LayoutParser to take an image, run it through LayoutParser, and save the resulting image. ChatGPT preformed this task with ease, and the result I got was the image I gave the script with borders around sections of text. 

After having some fun with LayoutParser and ChatGPT, I then asked ChatGPT that I would like a python script that will benchmark LayoutParser so that I can find out what its biggest bottleneck is. Once again, ChatGPT wrote the script with ease. It gave me a python script that took a test image and gave me the time it took for each part of LayoutParser. According to the benchmark, the results of which can be seen below, show that the OCR is the largest bottleneck. With these results I think I have a clear path forward.


<img width="502" alt="Screenshot 2025-06-14 at 6 36 45 PM" src="https://github.com/user-attachments/assets/93836b9c-1f46-4f8d-8a32-d32c80e84733" />



After doing some benchmarking, profiling, and asking ChatGPT I decided to move from accelerating LayoutParser to accelerating [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR). I decided that LayoutParser was too big of a workload to try to accelerate, it seemed a little more reasonable to accelerate an OCR, which is one part of LayoutParser. PaddleOCR is a newer, faster, more lightweight OCR. 

After asking ChatGPT is accerlating PaddleOCR by moving it into hardware via ASIC, it told me that it was definitely a reasonable goal. To be very sure of myself so I didn't go down another route that ultimately won't work, I asked ChatGPT for a comparison of different OCR's. It compared the three most popular open-source OCR libraries: PaddleOCR, Tesseract, and EasyOCR. It highlights the strengths of PaddleOCR being its high accuracy and ability to handle complex layouts.

ChatGPT Chat links for benchmarking and profiling:  
https://chatgpt.com/share/684f84fc-d398-800c-be84-d1ae9fc4da78  
https://chatgpt.com/share/684f8542-1b4c-800c-8b71-ee9ed8a4b867  
https://chatgpt.com/share/684f8580-e7b4-800c-affc-c7991816723d  
https://chatgpt.com/share/684f8593-11dc-800c-a9b3-163e14db1dd6  
https://chatgpt.com/share/684f8977-25b4-800c-bd49-4c15de09f954


# PaddleOCR Benchmarking and Profiling
Like how I did with LayoutParser, I asked ChatGPT to create a python script that could benchmark PaddleOCR and show me which part of PaddleOCR is the largest bottleneck. After knowing the bottleneck I'll use ChatGPT to research how to accelerate it. 

The script that ChatGPT gave me shows that the largest bottlenecks for PaddleOCR are the text detection stage and the text recognition stage. Interestingly, these two stages take a really long time, about 14 seconds each. Which is way longer than the OCR that LayoutParser used. This might be because I'm not using a CPU not a GPU and I ran the script on Mac. ChatGPT tells me that these results could still be accurate and that it makes sense that the largest bottlenecks are the text detection and text recognition stages. I asked it specifically why would it be the case that PaddleOCR would be so much slower than what I saw in Tesseract in LayoutParser. It responds a list of 4 different reasons as to why it seems to be so much slower:

* **Model Complexity**: PaddleOCR generally uses more complex models for text detection and recognition, which can result in slower processing time compared to the simpler, more optimized Tesseract. 
* **GPU vs. CPU**: PaddleOCR is optimized for GPU acceleration, and running it on a CPU will significantly slow it down. On the other hand, Tesseract might be more optimized for CPU execution.
* **Image Size/Resolution**: If the image is large or has high resolution, it can impact the speed of both PaddleOCR and Tesseract. PaddleOCR's models are typically slower on larger images due to the increased computation.
* **Default Model Configuration**: PaddleOCR may be using a heavier, more accurate model, while Tesseract might be using a simpler and faster engine. You could try using a lighter model in PaddleOCR.

ChatGPT also gave me a list of different ways I could speed up PaddleOCR, but I opted to not do any modifications and keep PaddleOCR the same as when I installed it.

<img width="613" alt="Screenshot 2025-06-14 at 6 38 55 PM" src="https://github.com/user-attachments/assets/51db3585-876f-43a8-a82e-86e741777d0c" />

I also asked ChatGPT if it could give me an overview of all the pieces of PaddleOCR and how they fit together, it gave me a pretty nice looking and easy to understand overview which can be seen below 


```
Input Image
    ↓
[1] Preprocessing
    Libraries: OpenCV, NumPy, imgaug/albumentations
    - Resize, normalize, augment
    ↓
[2] Text Detection Model (e.g., DBNet)
    Library: PaddlePaddle
    - Detect text boxes
    ↓
[3] Text Box Refinement
    Library: OpenCV, NumPy
    - Sort boxes, crop them, correct orientation
    ↓
[4] Text Recognition Model (e.g., CRNN, SRN, ViT)
    Library: PaddlePaddle
    - Recognize text from cropped image
    ↓
[5] Post-Processing
    Libraries: NumPy, custom scripts
    - Decode predictions, filter by confidence
    ↓
Final Output: List of text strings with coordinates
```

I was curious about what part of the python script is taking up most of the computation time, it was mentioned in class that snakeviz is a good way to visualize the time spent in each function call. I asked ChatGPT to profile PaddleOCR using snakeviz and line_profiler to be able to profile detection time and recognition time separately to visualize it. ChatGPT was easily able to give me a python script, using the libraries I wanted, with instructions on how to run it. The results, which can be seen below, show that the majority of the time spent running the script is spent in PaddleOCR's own library PaddlePaddle. I think this is a good thing, as it's not spending most of its time in really large well optimized library that I know of. 

<img width="970" alt="Screenshot 2025-06-14 at 6 48 09 PM" src="https://github.com/user-attachments/assets/c4f7456e-5ea0-434b-a9a0-fa33587eae9b" />


As for accelerating PaddleOCR, I think it makes most sense to choose one of the two and focus on that rather than trying to accelerate both stages. 

Because of that, I decided to focus on accelerating PaddleOCR by offloading the text detection stage onto hardware. Specifically, I told ChatGPT "I want to create a hardware accelerator for PaddleOCR by offloading the text detection stage onto hardware via ASIC" and in response it reassured me that this was a great project idea and that it was "totally achievable". It then asked if I wanted a project roadmap, to which I said yes. It laid out to me a nice looking seemingly detailed roadmap of milestones for this project. The roadmap can be seen [here](https://github.com/Riley-Cox/ECE510/wiki/Project-Roadmap).


# Building PaddleOCR Accelerator

## Building the CNN+ReLU Module

I asked ChatGPT what it recommends to be the first step towards completing the project. It responded with creating the CNN+ReLU layer, that is, creating a Convolutional neural network with a ReLU activation. Specifically, it advised me to start simple and build a 3x3 CNN with 1 input and 1 output and to use parallel MACs. ChatGPT asked if I wanted to this this simple CNN module, I said yes and it proceeded to generate a CNN module that I was able to copy and paste into my environment. 

I was also curious to see if it could also generate the same module in pyMTL since that was something that was mentioned in class and if it could help simplify and speed things up then I wanted to try it out.

It was able to generate a pyMTL script, but I kept running into trouble; a lot of errors and warnings. As someone that doesn't have a lot of python experience, I relied on ChatGPT to try and fix these errors. I tried to show ChatGPT the errors, but even with a lot of iterations I was never able to make the pyMTL script to run. Because of this I decided to stick to SystemVerilog, as I have experience with it so I will be able to guide ChatGPT a little better.  

Jumping into this with not much knowledge on neural networks or AI workloads, I said okay let's do it. ChatGPT proceeded to generate a simple SystemVerilog module of a CNN layer. Because I don't want to blindly accept this as a working module and have it bite me later down the road, I then asked ChatGPT to generate a testbench that will test the CNN module for functionality. I also asked ChatGPT if the CNN design was a good design for what I am trying to achieve and it told me that it was a great design, so that helps me believe I am on the right track. 

While not a in depth verification testbench, it was still able to show that the module that ChatGPT generated required some work to actually work. This actually took a long time to fix, I tried to see if ChatGPT could see the issue itself and fix it but it had a really hard time fixing it. It eventually found the issue in the testbench, the issue being not correctly asserted valid signals on clock edges.

One interesting thing I noticed is that in the testbench, ChatGPT is having the testbench assert signals on the positive edge of the clock while also trying to read signals on the positive edge of the clock. When I asked about this, because I learned that you should use opposite clock edges, ChatGPT strongly warned me against ever doing that. Just an interesting HDL design choice I noticed.

With this fix, I now get the output that ChatGPT expects the module to get. With this module fixed, the next step that ChatGPT recommends is adding ReLU. It seems like a simple addtion as its really only a couple lines. So now when I do my MAC, I add my bias and check that it is greater than zero. If I have a negative number, the result is set to zero, and if the MAC is greater than zero then the result is the MAC.

After adding this addition to the module, I had ChatGPT modify the testbench to include some negative values to see if it properly goes to zero and it does.

According to ChatGPT the next step would be to expand the CNN to support multi-channels. This includes, 3 input channels (for RGB), seperate kernels per input channel, with one accumulated result.

ChatGPT gave me the additions that would need to happen to get the multi-channel support implemented. Because of the restriction I gave myself at the start of this project, I had ChatGPT regenerate the CNN module with the additions needed. After the module had been generated, I could see an issue with the code almost immediately upon first glance. It created an always_ff block that was mixing blocking and non-blocking assignments. This could lead to an issue, so I notified ChatGPT of this and it agreed that it could cause an issue and decided that the best way to go about it was to put the MAC logic inside an always_comb block and register the output.

## Building a Window Streaming Module

After testing the multi-channel CNN and verifying that I was getting the correct output, I once again asked ChatGPT what it recommends the next step to be. It told me that for most practical and scalable CNN designs, it recommends adding streaming support. Adding streaming support would allow the CNN to slide across an image by having streaming modules to slide a 3x3 windows across the image and feeding it to the CNN. It offered to generate the streaming module with a testbench to verify its functionality, I told it I would like to see it.

Once again, ChatGPT did not generate a fully functional module on the first try. I asked how many outputs I should see when running the testbench, and it responds with 9 outputs. Well, I was seeing a lot more than 9 outputs. I notified ChatGPT of this and it was convinced that the module wasn't properly tracking row boundaries. So I had it regenerate the window module to include the row boundaries. 

After verifying the window module is working, ChatGPT recommended the next step to be connecting the two modules and verifying the connection is good. It was able to generate a module that instantiates the two modules it made with the outputs of the window module feeding into the CNN module.

## Putting The Window Module and CNN Module Together
 
With the wrapper module and testbench made, I simulated it and did not get promising results. What I was getting was all 0's while ChatGPT said I should be seeing 6. After doing some digging with some debug print statements, it turns out the kernel it gave me was set up incorrectly. Luckily all I had to do was swap a few values and I proceeded to get the 6 that I should've gotten.

With this working, the next step that was recommended to me was to add multi-channel streaming input. This requires me to use a window module for each input of the CNN. For this I would just need to use a generate block when instantiating it and connect the ports correctly. Something which ChatGPT was able to do in a matter of seconds. There were a few small problems, some of which were problems that had been fixed before and were re-introduced. I asked ChatGPT to fix these issues and to remember for future iterations.

Once those fixes were generated into the I checked my outputs against the expected outputs that ChatGPT gave me and they all matched. This means that I have a multi-channel streaming CNN. I still only have one output though, so now I need to add the ability to have multiple outputs. I, of course, am making this parameterized so that I will be able to easily scale this up in the future.

With the addition of multiple outputs, it is becoming clear that ChatGPT takes multiple iterations to generate a working module. With each module iteration, one or two or more problems are created which means I have to spend most of my time trying to guide ChatGPT to find the issue. After spending a lot more time than this should've taken trying to fix the issues, we were finally able to figure them out. The arrays that were created because of the multiple output implementation were being declared correctly causing loops to try and index out of bounds.

And then some more work went into finding the next issue, which came from the user (me) this time. This was from a copy&paste error where some of the text got cut off so I wrote it back but in a for loop wrote 0 < OUTPUTS instead of i < OUTPUTS. Oops.

With the correct check in the loop, I now get the correct outputs. Once more I ask ChatGPT what it recommends for the next step. Its response is a max pooling module.

## Building a Max Pooling Module

Once again ChatGPT was able to create the max pooling module with ease, and once again I had it create a testbench for the module. 

Running the testbench produced all x's as my outputs. I told ChatGPT about this issue and it suggested that we add in a ready signal for when the data is guaranteed to be valid. I agreed and told it to generate this new version. Now when I run the testbench, 2 of the outputs are numbers while the other 2 are still x. 

This module doesn't seem to want to work, no matter how long I spend trying to fix the issues in this module, the issue either remains or a new one pops up. 

After a very long back and forth with ChatGPT, spanning multiple chats, and many iterations of the maxpool module I was able to finally see the issue. It was a small issue that even when presented with the code ChatGPT could not find it. Really the only reason I was able to find it was by narrowing down the potential cause of the problem and then start changing lines one by one and seeing how they effect the outputs. The cause of this headache of an issue was due to a check being i > 1 rather than i >= 1. 

Now with the maxpool module seeming to show good results from the test bench, it is time to connect this to the rest of the modules.

## Connecting the Three Modules Together

The connection of the maxpool module into the rest of the project should be pretty straight forward, just like the window module I can just use a generate block to instantiate the maxpool module and feed the output of the CNN to the input of the maxpool modules.

With the module connected correctly, I asked ChatGPT to generate a testbench that will test this iteration of window->CNN->maxpool.

And once again, running the testbenhch has unearthed an issue with the implementation. This issue was due to an array being unpacked, but ChatGPT was trying to perform an operation on it that required it to be a packed array. 

That wasn't the only fix that needed to be done, its also unearthed more problems with the maxpool module. The maxpool module was only outputting one value for all inputs. It wasn't properly outputting the next max value. The issue that I found was another conditional statement that ChatGPT incorrectly used, and this statement caused the module to function incorrectly.

This issue in maxpool also unearthed issues in the CNN module. 

Around the time of getting this integration up and running I realized that I was running into a lot of issues that were really slowing me down and hindering my progress. I decided to try and scale back my initial goal. My new goal is to instead accelerate the text detection stage of PaddleOCR by putting the CNN into hardware.

## Scaling Up 

The first step of getting back on track was to increase the number of layers and increase the image size.

The first of those that I decided to focus on was increasing the number of layers. After talking to ChatGPT about how I should go about this, it suggested that I don't use the maxpool module and just connect the instances as such: window->CNN->window->CNN ...

So I asked ChatGPT, "For the purpose of trying to accelerate the text detection stage of PaddleOCR by moving its CNN stage to hardware, how many layers of CNNS do I need?" ChatGPT's response was "For the purpose of this project, having a 6 stage CNN is effective for the purpose of accelerating the text detection stag of PaddleOCR."

With the answer from ChatGPT, I felt confident that this is the avenue that we should pursue. I modified the wrapper module so that we didn't have to use the maxpool module in the design. 

With the six layer CNN I asked ChatGPT to generate a testbench for me to use, and when running the testbench I encountered errors of later layers not having enough inputs resulting in the outputs of the last stage being all x.

I tried to fix the issue by increasing the image size, now we are performing the convolutions on a 640x640 rgb pixel image. 

The issue still persisted, after some debugging it was found that the kernel I was using for my 6th layer CNN did not have enough values in it causing the result to be x.

After talking to ChatGPT about this issue, it recommended that I download PaddleOCR's weights and biases.

This became another large setback, no matter how many times or how many different ways. I remain unable to download the correct weights and biases for PaddleOCR. Just so I can have something to show for, I asked ChatGPT to create for me a test weight file just so I can get through the simulation. 

With the new weights for the 6th layer, I had ChatGPT re-generate the testbench. This time the testbench will take in a 640x640 pixel rgb mem file, along with mem files for the kernels and biases. The 6 layer CNN will perform the convolutions on the image file, give me the results, and also give me the average inference time. Note that this is in simulation, so not actually comparable to hardware performance.

ChatGPT links for hardware modeling:  
https://chatgpt.com/share/684f87a4-7290-800c-89d7-a359d1e5f932  
https://chatgpt.com/share/684f8901-6b04-800c-831f-645366e84ef0  
https://chatgpt.com/share/684f8999-b090-800c-bd21-e0e8bcf68052  
https://chatgpt.com/share/684f89ab-77ac-800c-b81f-50d926febfa5  
https://chatgpt.com/share/684f89bc-6158-800c-a993-5c1314cc228d  
https://chatgpt.com/share/684f89c9-f07c-800c-82b4-74af16089e99  
https://chatgpt.com/share/684f89d4-a1dc-800c-876e-325e64b2a1a9  
https://chatgpt.com/share/684f89e0-f840-800c-9ad7-fbade9b53f71


## Results

In simulation, my average inference time is 0.03 ms. This is a massive reduction from the inference seen when running PaddleOCR's text detection stage. Though this is not a truly fair comparison as my design is only utilizing 6 CNN layers while PaddleOCR utilizes anywhere from 15 to 30 layers. This design also never made it to the synthesis level, something that my project needs to be considered successful. The files that led me to these results can be found on my GitHub in the following directory layoutparser/HDL/main/scale. The results of the testbench and PaddleOCR's inference can be seen below.

![image](https://github.com/user-attachments/assets/ef5c4614-f332-4f3b-a011-082a791cf934)

![image](https://github.com/user-attachments/assets/2d05011c-0742-4464-8fe3-350ddd5e6253)

Once again, it's hard to call this a fair comparison because of it not having the true weights of PaddleOCR, it only being six layers, and it having to be run on separate hardware since I was unable to install PaddleOCR on the same machine as I ran the simulations on. I do believe that there is hope for this project.


## Future

I believe that my design has the potential to be a successful accelerator, I just wasn't able to get it there. Future work that I would like to work on includes: increasing the amount of CNN layers to match PaddleOCR's, parameterizing the image size so that I can feed it many different sized images, and of course, synthesizing the design down to the ASIC level and doing a truly fair comparison to PaddleOCR.

# Reflection

Many mistakes were made during the time spent on this project. A harmful trend that I continuously made was asking ChatGPT if my design was a good one. ChatGPT tends to agree with you when you propose a question like that and it was because of this I believed that I was progressing the right direction when I was not. This caused me days worth of project slow down, and this happened multiple times throughout the term. I believe that I would've had a much better shot at completing the project if I started with asking ChatGPT to generate a SystemVerilog model that would put PaddleOCR's text detection CNN layers into hardware. Giving ChatGPT a clear specific goal is a much more effective way at utilizing its strengths rather than asking questions regarding the validity of a design choice. 







