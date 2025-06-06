# Speeding up document parsing and text extraction
The project idea that I landed on was analyzing a document parser/text extractor workload and benchmarking it to discover its bottlenecks with the hope of being able to model that area in hardware to improve workload performance. The specific workload I will be using for this project is [LayoutParser](https://github.com/Layout-Parser/layout-parser).

After doing some benchmarking, profiling, and asking ChatGPT I decided to move from accelerating LayoutParser to accelerating [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR). I decided that LayoutParser was too big of a workload to try to accelerate, it seemed a little more reasonable to accelerate an OCR, which is one part of LayoutParser. PaddleOCR is a newer, faster, more lightweight OCR. 

After asking ChatGPT is accerlating PaddleOCR by moving it into hardware via ASIC, it told me that it was definitely a reasonable goal.

# PaddleOCR Benchmarking and Profiling



