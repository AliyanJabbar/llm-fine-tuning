# LLM FineTuning Learning

## RAG vs Fine-Tuning

![RAG vs Fine-Tuning](./media/image1.png)

## Types of Fine-Tuning

![Types of Fine-Tuning](./media/image2.png)

### LoRA -> Low-Rank Adaptation

In PEFT:
- **w** = frozen parameters
- **Δw** = new layer (which we can change)

## Behind the Scenes of LoRA

![Behind the Scenes of LoRA](./media/image3.png)

**Δw = A . B** (Dot product of A & B) — doing this to minimize the total number of parameters that we have to train.

## Quantization

![Quantization](./media/image4.png)

1 Byte = 8 Bits or int8; 4 Bytes = 32 Bits or float32

| Prefix | Symbol | Factor |
|---|---|---|
| tera | T | 10^12 ; 1TB = 1TeraBytes |
| giga | G | 10^9 ; 1GB = 1GigaBytes |
| mega | M | 10^6 ; 1MB = 1MegaBytes |
| kilo | k | 10^3 ; 1KB = 1KiloBytes |

![Quantization units](./media/image5.png)

### How Quantization Really Works

![How Quantization Really Works](./media/image6.png)

**float32 lower to int8** — first 20 mins

![float32 to int8](./media/image7.png)

### Jupyter Notebook: Quantization Basics

Visit this link to view the code of .ipynb to see how the formula works in real time: [github.com/codebasics/llm-fine-tuning-crash-course](https://github.com/codebasics/llm-fine-tuning-crash-course)

## QLoRA -> Quantized Low-Rank Adaptation

![QLoRA](./media/image8.png)

**QLoRA = NF4 Quantization + LoRA**

![QLoRA = NF4 Quantization + LoRA](./media/image9.png)

### Double Quantization

Zip a file and then again zip it (two times = double)

![Double Quantization](./media/image10.png)

![Double Quantization detail](./media/image11.png)

## Fine-Tuning in UnSloth

Visit this link to view the code of .ipynb to see how the things are working in real time: [github.com/codebasics/llm-fine-tuning-crash-course](https://github.com/codebasics/llm-fine-tuning-crash-course)

![Fine-Tuning in UnSloth](./media/image12.png)
