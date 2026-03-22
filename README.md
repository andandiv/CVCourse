Project Overview

This repository evaluates the performance of deep learning and legacy OCR architectures under mobile vision constraints. 

1. what was done:
    - Architectures: Compared EasyOCR (CNN+LSTM) against Tesseract (Legacy/Tesseract 4 engine).
    - utilized the SROIE (Scanned Receipts OCR) dataset via Hugging Face.
    - Evaluated Post-Training Dynamic Quantization (INT8) and Input Image Scaling (100% to 25%).
2. results:
    - Bottleneck Identification: Dynamic Quantization of the LSTM layers in EasyOCR yielded a negligible 1.01x speedup.
        This indicates that the inference bottleneck is located within the CNN-based detection backbone rather than the sequence modeling phase.
    - Input scaling was the only effective method for reducing EasyOCR latency.
         Reducing resolution by 75% provided a 5x speedup but resulted in a significant increase in Word Error Rate (WER).
    - Tesseract outperformed EasyOCR in raw throughput, achieving ~300ms latency. However, it demonstrated a high failure rate on images with low contrast or complex backgrounds.

3. Time Allocation

    Total Duration: ~10 Hours:

    - At first the idea of a project was much different from what I did now. 
    Basically I hoped to learn how it is possible to transfer images of handwritten math into .lean language (which is like a language to formilize math).
    I haven't really counted how much time I actually used for it but it shurely burned me out. I probably worked with that part around 40+hrs for it but
    to be honest I achieved only grandiouse failure awhile my docker containers for lean were continuiosly shutting down and Mathlib library absolutely hoarding
    all my memory, making it a headache. I also used paddleOCR for it along with some other models. Eventually setting on deepseek-math models. But I digressed at that point on.
    - Thus already after deadline I started hurriedly do some reasearch on some ocr models that are viable to use under mobile constraints 
    making around 10hrs. Which is quite embarrasing I must say.

4. Future Development

    - Use a profiler (like torch.profiler) to identify the exact layers within the EasyOCR detection backbone that consume the most cycles
    - I should probably utilize different models over CNN-LSTM stack used in EasyOCR to a MobileNetV3-Small or ShuffleNet backbone.
    - ince Post-Training Dynamic Quantization failed to reduce latency, the next phase will involve fine-tuning a smaller model with quantization-aware (though I do not know if I will really do it)
