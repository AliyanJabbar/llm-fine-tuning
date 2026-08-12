# RAG 



<!-- Start of picture text -->
Fine Tuning<br><!-- End of picture text -->

* Easy to update knowledge without * Produces consistent style and responses (NEMA * Faster at runtime (no external retrieval) Pros EEMNENEIE EGE EG /GLENNECENEESES | Tailored for very specific tasks/domains » Lower cost compared to fine-tuning 

* Produces consistent style and responses 

* Slower at runtime (needs retrieval step) Conesea * Output depends on quality of retrieval . . * May give inconsistent style/format 

| » Expensive and time-consuming to OWEN * Hard to update (requires retraining for new data) 



<!-- Start of picture text -->
_ —— _<br>Parameter<br>Full Fine Tuning 9 «© Efficient Fine<br>Tuning (PEFT)<br>LoRA QLoRA<br><!-- End of picture text -->



<!-- Start of picture text -->
Intuition Behind LaRA<br>sulfa nn i<br>. | Eom) 6d ;<br>(a zh a Ls ex = ee<br>a bla =<br>AW axa) ewe a<br>r=8 bie<br>512 x 512 = 262144 a2<br>d=512 2<br>512 x 8 = 4096 /<br>WWEleeeehe S Total = 8192 ><br><!-- End of picture text -->



<!-- Start of picture text -->
Llama 7B Precision [its(Q) | Memoryfor7Bparams |<br>7 Ea<br>TATE Des ta. arin<br>35C8<br>32ebits  float32<br>a<br>8 bits int8 s<br>.<br>7 Billion X 1Bytes = 7 GB oo}<br><!-- End of picture text -->



Quantization is the process of converting high-precision numbers (like float32) into lower-precision formats (like int8) to reduce memory and computation in machine léarning models. 



<!-- Start of picture text -->
|<br><!-- End of picture text -->



<!-- Start of picture text -->
eq] ae cans D 939 0 o22 028 os! |<br>_—®-@—___e —____6e____e——_ float32<br>(2 fa fof) int2<br>-0.91 -2<br>oa<br>-0.39 -1 ny<br>0.22 —— 0 $<br>Quantization<br>0.28 0 ;<br>-0.78 ae k f.<br>0.87 1<br><!-- End of picture text -->



<!-- Start of picture text -->
x Mee 9 ee @-—  float32<br>>q :<br>0<br>scale = wemax” “min q = round -—)~~ _point<br>1-(-1) q = round (an) ae<br>scale = 0.0078 :<br><!-- End of picture text -->

QLoRA Is a memoru-efficient fine-tuning method that combines 4-bit quantization (compressing model weights) with Low-Rank Adaptation (LORA) (training small adapter matrices). 



<!-- Start of picture text -->
NF4 LoRA<br>Quantization SEN eg<br>LLM Quantized Fine Tuned<br>65 B >———s> LLM =p —==_ Model<br>260 GB 32.5GB Domain Specific<br>, Dataset<br><!-- End of picture text -->



<!-- Start of picture text -->
Double<br>Quantization<br>I<br>ry<br><!-- End of picture text -->



<!-- Start of picture text -->
7b Parameters<br>64 64 64<br>parameters parameters parameters<br>Block 1 Block 2 Block n<br>Quantized Quantized Quantized<br>Block 1 Block 2 Block n<br>Scale 1 Scale 2 Scalen<br>Scale1 Scale2 -- Scalen<br>k<br>Quantized Scale Values<br><!-- End of picture text -->

W=Wo+—-(AxB) ® where: R e Wo: Original (frozen) weight matrix. e Aand B: Trainable low-rank matrices. e a: Scaling factor ( lora_alpha ). e r: Rank of the decomposition. 

