# Model Training and Fine-Tuning

## Overview
In this project, we trained and fine-tuned several models using a variety of techniques and tools. Below are the details of the training process for each model.

## Models
### 1. **n-grams**
- **Description**: A classical statistical model that generates text based on word frequency.
- **Implementation**: Used the `nltk` library in Python to create a Maximum Likelihood Estimator.
- **Training Details**:
  - Orders of n-grams: 1 to 6
  - Total number of n-grams: 84,643,935

### 2. **LLaMa2-7B**
- **Description**: Open-source large language model by Meta.
- **Implementation**:
  - Used the Hugging Face ecosystem.
  - Applied LoRA (Low-Rank Adaptation) to fine-tune the model efficiently.
  - Quantized model to 4-bit precision using `bitsandbytes` library.
- **Hyperparameters**:
  - LoRA Adapter Matrix Rank: 8
  - Learning Rate: 2e-4
  - Max Steps: 300

### 3. **Falcon-7B**
- **Description**: High-quality model trained on the RefinedWeb dataset.
- **Implementation**: Similar to LLaMa2, leveraging LoRA and quantization.
- **Hyperparameters**:
  - LoRA Adapter Matrix Rank: 8
  - Learning Rate: 2e-4
  - Max Steps: 300

### 4. **GPT-Neo-1.3B**
- **Description**: Open GPT-3-like model by EleutherAI.
- **Implementation**:
  - No optimization techniques were used.
  - Fine-tuned using the Hugging Face framework.
- **Hyperparameters**:
  - Epochs: 3
  - Weight Decay: 0.05
  - Batch Size: 4

## Training Infrastructure
- **Platform**: Google Colab
- **GPUs Used**:
  - T4 (16GB)
  - Occasionally, A100 for faster training

---

## Next Steps
Refer to the [Evaluation](./Evaluation.md) page to see how these models were evaluated.
