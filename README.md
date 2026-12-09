# SMR-Diff

**Title**: SMR-DIFF: MASK-AWARE SPATIAL MIXING AND DEFECT REPAIR FOR TEXT-GUIDED IMAGE INPAINTING

**Writer**:
* Xiaowei Duan¹
* Yao Li¹†
* Zhixiong Yang²*
* Yajun Zhang¹*

**Organization**:
* ¹ School of Software, Xinjiang University, Urumqi, China
* ² School of Computer Science and Technology, Xinjiang University, Urumqi, China
---
## Motivation

Text-guided image inpainting needs to coordinate two complementary priors: the reference image provides structural and appearance information, while the text prompt guides semantic generation. Existing methods often combine them through rigid spatial composition or frequency-domain replacement which may cause boundary discontinuities or limited text controllability. This motivates us to formulate image inpainting as a spatial information allocation problem. SMR-Diff performs mask-aware spatial mixing during diffusion sampling, preserving reference information in unmasked regions while introducing text-conditioned semantics into masked regions and ensuring smooth mask-boundary transitions.  

<img width="1100" height="300" alt="image" src="https://github.com/user-attachments/assets/81bd97ec-1d88-472d-b19f-2852bf5007a8" />





## Introduction

In this paper, we propose a Spatial Mixing and Repair Diffusion framework, dubbed **SMR-Diff**, for text-guided image inpainting, by formulating image inpainting as a spatial information allocation problem, where reference-image information and text-conditioned semantics are selectively allocated across spatial regions during the diffusion process, while preserving unmasked regions, to circumvent two challenges in a row. Specifically, a null-text reference branch extracts structural and appearance information from unmasked regions, while a text-guided branch provides semantic cues for masked-region generation. Their contributions are progressively regulated through mask-aware spatial mixing and reference latent optimization, followed by a null-text mask-driven refinement stage to enhance spatial consistency and reduce reference-content interference. Finally, a defect-aware post-processing module with Poisson blending further corrects residual artifacts and improves boundary continuity. Extensive experiments on BrushBench and EditBench validate the superiority of SMR-Diff over state-of-the-art diffusion models for text-guided image inpainting.
<img width="1090" height="657" alt="image" src="https://github.com/user-attachments/assets/965b1240-1ac4-4fae-8788-feca160c4746" />




**Three-Stage Mask-Aware Spatial Mixing Diffusion Framework:**

**1. Null-Text Reference Denoising Process**

$$\hat{z}_{t}^{nrl} = \mathcal{D}_{\theta}^{MSA,NCA}(z_{t}^{nrl}, t, \tau_{\theta}(c_{\emptyset}); M)$$

$$z_{t}^{blend} = (1 - M_{t}) \odot \hat{z}_{t}^{nrl} + M_{t} \odot z_{t}^{ref}$$

**2. Text-Guided Global Spatial Denoising Process**

$$z_{t}^{text} = \mathcal{D}_{\theta}^{SA,TCA}(z_{t}^{blend}, t, \tau_{\theta}(c))$$

$$z_{t}^{mix} = (1 - M_{t}) \odot z_{t}^{nrl-1} + M_{t} \odot z_{t}^{text}$$

**3. Null-Text Mask-Driven Refinement Process**

$$z_{t}^{out} = \mathcal{D}_{\theta}^{SA,NCA}(z_{t}^{mix}, t, \tau_{\theta}(c_{\emptyset}); M_{t})$$



## Example Results

* Visual comparison between our method and the competitors.

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/eb975fb5-939b-4541-b313-788afd9fed73" />

* Quantitative results.
<img width="1010" height="350" alt="image" src="https://github.com/user-attachments/assets/3e0981f5-148b-438a-ad94-1b2dc768ef13" />



<img width="848" height="210" alt="image" src="https://github.com/user-attachments/assets/0f9ce2bb-c1bc-43ed-9e5e-880bd751fdb6" />

* Model Complexity and Computational Overhead

<img width="991" height="215" alt="image" src="https://github.com/user-attachments/assets/6baa7e16-a633-4cb2-ad80-642294d4fbee" />



* Ablation Studies.
 <img width="1380" height="432" alt="image" src="https://github.com/user-attachments/assets/18d892da-ca72-42be-843d-9957522791da" />
 
* Ablation Study of the Three Sequential Stages in the MGSM Core Module.
  
MGSM consists of three sequential stages, not three independent or parallel branches. At each denoising timestep, Stage 1 produces a denoised reference latent that is passed to Stage 2 through the first spatial mixing operation. Stage 2 generates a text-guided latent, which is then passed to Stage 3 through the second spatial mixing operation for null-text refinement. The schematic is relatively large because it shows this full sequence and the information passed between stages. In our ablation study, removing a stage also changes the inputs available to subsequent stages: removing Stage 1 disables the first spatial mix; removing Stage 2 disables both spatial mixes and passes the Stage 1 output directly to Stage 3; and removing Stage 3 disables the second spatial mix and passes the Stage 2 output directly to the shared final denoising segment.

<img width="643" height="513" alt="image" src="https://github.com/user-attachments/assets/495a9cea-81d1-4480-8d24-687b7d7adf2c" />

Three-stage ablation study. MGSM consists of three sequential stages: (1) null-text reference denoising, (2) text-guided global spatial denoising, and (3) null-text mask-driven refinement. “w/o Stage i” means that Stage i is removed, while the remaining stages run in their original order. These stages form a sequential pipeline, rather than three independent branches. Spatial mixing is retained wherever the two stages it connects are present. “All stages” denotes the complete three-stage method. All rows are evaluated on the same images and prompts using the same metric settings.

<img width="642" height="150" alt="image" src="https://github.com/user-attachments/assets/0b1da603-c0a0-4ae1-9e13-21b6a57e39cd" />

* Hyperparameter Sensitivity Analysis

Analysis of SSIM and LPIPS Weights.We evaluate nine weight combinations on the same 50 images. PSNR, MSE, LPIPS, CLIP, and HPS v2 remain stable across all settings. The model consistently produces visually coherent restorations that align with the text prompts, demonstrating robust performance across the tested parameter combinations.

Some weights in Eq. (5) adapt to the current loss. Adjusting them mainly changes the strength of local optimization guidance, while the main restoration process is carried out through diffusion-based noising, progressive denoising, and spatial information mixing between stages. To examine these terms, we keep the data, random seeds, sampling procedure, and all other settings fixed, remove one direct loss term at a time, and do not retune the remaining parameters for each ablation. The small variation in metrics across the ablations indicates that the model maintains stable restoration performance under these settings.

* Hyperparameter Ablation Study

<img width="592" height="268" alt="image" src="https://github.com/user-attachments/assets/c922bf3b-e7cc-47cb-b208-abecff7a06c6" />

<img width="600" height="103" alt="image" src="https://github.com/user-attachments/assets/286a0e6a-6333-4396-935e-7fb298280d25" />

## Inference

1. Dataset Preparation: [BrushBench](https://github.com/TencentARC/BrushNet) and  [EditBench](https://imagen.research.google/editor/)

2. Pre-trained models: [Realistic Vision V6.0 B1](https://civitai.com/models/4201/realistic-vision-v60-b1?modelVersionId=501240)

3. Run the following command:

```bash
Python testceshi.py
