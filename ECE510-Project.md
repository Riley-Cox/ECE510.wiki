# ECE 510 Project Wiki Introduction
Welcome to my project wiki page. This wiki page will mainly be written in an informal blog style as I progress through my project. I will be talking about my thoughts about certain aspects of the project, what I think is working and not working. I'll be documenting any achievements large and small, as well as any setbacks I experience. The work done in this project relied heavily on the use of an LLM, in this case ChatGPT. The LLM was used for profiling, module designs, and test bench designs. I attempted to modify code by myself as little as possible to see how far just using an LLM like ChatGPT could take me.

# Speeding up document parsing and text extraction
The project idea that I landed on was analyzing a document parser/text extractor workload and benchmarking it to discover its bottlenecks with the hope of being able to model that area in hardware to improve workload performance. The specific workload I will be using for this project is [LayoutParser](https://github.com/Layout-Parser/layout-parser).

It took some time to get everything set up for LayoutParser, having to create a conda environment and going through some loopholes to download old versions of python packages, I got it able to run. I asked ChatGPT to create me a simple python script that will use LayoutParser to take an image, run it through LayoutParser, and save the resulting image. ChatGPT preformed this task with ease, and the result I got was the image I gave the script with borders around sections of text. 

After having some fun with LayoutParser and ChatGPT, I then asked ChatGPT that I would like a python script that will benchmark LayoutParser so that I can find out what its biggest bottleneck is. Once again, ChatGPT wrote the script with ease. It gave me a python script that took a test image and gave me the time it took for each part of LayoutParser. According to the benchmark, the results of which can be seen below, show that the OCR is the largest bottleneck. With these results I think I have a clear path forward.

### [Put bottleneck results here] 

After doing some benchmarking, profiling, and asking ChatGPT I decided to move from accelerating LayoutParser to accelerating [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR). I decided that LayoutParser was too big of a workload to try to accelerate, it seemed a little more reasonable to accelerate an OCR, which is one part of LayoutParser. PaddleOCR is a newer, faster, more lightweight OCR. 

After asking ChatGPT is accerlating PaddleOCR by moving it into hardware via ASIC, it told me that it was definitely a reasonable goal. To be very sure of myself so I didn't go down another route that ultimately won't work, I asked ChatGPT for a comparison of different OCR's. It compared the three most popular open-source OCR libraries: PaddleOCR, Tesseract, and EasyOCR. It highlights the strengths of PaddleOCR being its high accuracy and ability to handle complex layouts.

# PaddleOCR Benchmarking and Profiling
Like how I did with LayoutParser, I asked ChatGPT to create a python script that could benchmark PaddleOCR and show me which part of PaddleOCR is the largest bottleneck. After knowing the bottleneck I'll use ChatGPT to research how to accelerate it. 

The script that ChatGPT gave me shows that the largest bottlenecks for PaddleOCR are the text detection stage and the text recognition stage. Interestingly, these two stages take a really long time, about 14 seconds each. Which is way longer than the OCR that LayoutParser used. This might be because I'm not using a CPU not a GPU and I ran the script on Mac. ChatGPT tells me that these results could still be accurate and that it makes sense that the largest bottlenecks are the text detection and text recognition stages. I asked it specifically why would it be the case that PaddleOCR would be so much slower than what I saw in Tesseract in LayoutParser. It responds a list of 4 different reasons as to why it seems to be so much slower:

* **Model Complexity**: PaddleOCR generally uses more complex models for text detection and recognition, which can result in slower processing time compared to the simpler, more optimized Tesseract. 
* **GPU vs. CPU**: PaddleOCR is optimized for GPU acceleration, and running it on a CPU will significantly slow it down. On the other hand, Tesseract might be more optimized for CPU execution.
* **Image Size/Resolution**: If the image is large or has high resolution, it can impact the speed of both PaddleOCR and Tesseract. PaddleOCR's models are typically slower on larger images due to the increased computation.
* **Default Model Configuration**: PaddleOCR may be using a heavier, more accurate model, while Tesseract might be using a simpler and faster engine. You could try using a lighter model in PaddleOCR.

ChatGPT also gave me a list of different ways I could speed up PaddleOCR, but I opted to not do any modifications and keep PaddleOCR the same as when I installed it.

### [Insert PaddleOCR benchmarking] 

I also asked ChatGPT if it could give me an overview of all the pieces of PaddleOCR and how they fit together, it gave me a pretty nice looking and easy to understand overview which can be seen below 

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


I was curious about what part of the python script is taking up most of the computation time, it was mentioned in class that snakeviz is a good way to visualize the time spent in each function call. I asked ChatGPT to profile PaddleOCR using snakeviz and line_profiler to be able to profile detection time and recognition time separately to visualize it. ChatGPT was easily able to give me a python script, using the libraries I wanted, with instructions on how to run it. The results, which can be seen below, show that the majority of the time spent running the script is spent in PaddleOCR's own library PaddlePaddle. I think this is a good thing, as it's not spending most of its time in really large well optimized library that I know of. 

### [Insert image of PaddleOCR profiling] 

As for accelerating PaddleOCR, I think it makes most sense to choose one of the two and focus on that rather than trying to accelerate both stages. 

Because of that, I decided to focus on accelerating PaddleOCR by offloading the text detection stage onto hardware. Specifically, I told ChatGPT "I want to create a hardware accelerator for PaddleOCR by offloading the text detection stage onto hardware via ASIC" and in response it reassured me that this was a great project idea and that it was "totally achievable". It then asked if I wanted a project roadmap, to which I said yes. It laid out to me a nice looking seemingly detailed roadmap of milestones for this project. The roadmap can be seen below.

### [Insert image of roadmap here]  

# Building PaddleOCR Accelerator

I asked ChatGPT what it recommends to be the first step towards completing the project. It responded with creating the CNN+ReLU layer, that is, creating a Convolutional neural network with a ReLU activation. Jumping into this with not much knowledge on neural networks or AI workloads, I said okay let's do it. ChatGPT proceeded to generate a SystemVerilog module of a CNN+ReLU layer. Because I don't want to blindly accept this as a working module and have it bite me later down the road, I then asked ChatGPT to generate a testbench that will test the CNN+ReLU module for functionality. I also asked ChatGPT if the CNN design was a good design for what I am trying to achieve and it told me that it was a great design, so that helps me believe I am on the right track. 









