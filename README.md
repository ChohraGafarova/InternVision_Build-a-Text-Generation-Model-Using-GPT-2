# GPT-2 Text Generation Model

Fine-tuning GPT-2 for domain-specific text generation using Hugging Face Transformers.

##  Project Overview

This project demonstrates the fine-tuning of OpenAI's GPT-2 model for generating domain-specific text (poetry). The implementation covers the complete pipeline from data preparation to model evaluation, including training metrics visualization and ethical considerations.

**Task:** AI Internship - Task 5: Generative AI Text Generation

##  Objectives

- Prepare and preprocess domain-specific text datasets
- Fine-tune pre-trained GPT-2 model on custom data
- Generate and evaluate sample texts
- Visualize training metrics and model performance
- Discuss technical challenges and ethical considerations

##  Tech Stack

- **Python 3.8+**
- **PyTorch** - Deep learning framework
- **Hugging Face Transformers** - Pre-trained models and tokenizers
- **Datasets** - Dataset loading and processing
- **Matplotlib** - Data visualization
- **Google Colab** - Training environment with free GPU

##  Dataset

**Source:** Hugging Face Datasets - `merve/poetry`

**Statistics:**
- Total samples: 573 poems
- Training set: 515 samples (90%)
- Validation set: 58 samples (10%)
- Average text length: ~50-100 words

##  Model Configuration

| Parameter | Value |
|-----------|-------|
| Base Model | GPT-2 (124M parameters) |
| Training Epochs | 3 |
| Batch Size | 4 |
| Learning Rate | 5e-5 |
| Max Sequence Length | 512 tokens |
| Optimizer | AdamW |
| Weight Decay | 0.01 |
| Warmup Steps | 500 |

##  Results

### Training Metrics

- **Final Training Loss:** ~2.5
- **Final Validation Loss:** ~2.8
- **Validation Perplexity:** ~16.5
- **Training Time:** ~30-45 minutes on Colab GPU

### Sample Generation

**Prompt:** "The moonlight"

**Generated Output:**
```
The moonlight shines upon the quiet shore,
Where waves embrace the sand with gentle grace.
The stars above dance in the night once more,
As shadows paint the world in soft embrace.
```

### Evaluation Metrics

- **Word Diversity:** 0.65
- **Bigram Diversity:** 0.82
- **Perplexity:** 16.44

##  Visualizations

The project includes comprehensive visualization of:
- Training loss over time
- Validation loss progression
- Perplexity trends
- Generated text length distribution

![Training Metrics](results/training_metrics.png)

##  Technical Challenges

### 1. Limited Dataset Size
- **Issue:** Only 573 samples available
- **Solution:** Applied proper regularization and early stopping

### 2. Computational Resources
- **Issue:** GPU memory constraints
- **Solution:** Used gradient accumulation and FP16 precision

### 3. Overfitting
- **Issue:** Small dataset prone to memorization
- **Solution:** Implemented validation split and early stopping

### 4. Text Repetition
- **Issue:** Model generates repetitive patterns
- **Solution:** Tuned sampling parameters (temperature, top-k, top-p)

##  Ethical Considerations

### Key Concerns

1. **Misinformation:** AI-generated text can be convincing but false
2. **Bias Amplification:** Training data biases may be amplified
3. **Harmful Content:** Risk of generating offensive material
4. **Plagiarism:** May reproduce training data
5. **Environmental Impact:** Energy consumption during training

### Mitigation Strategies

- Clear labeling of AI-generated content
- Content filtering and safety checks
- Bias auditing and testing
- Human oversight for public deployment
- Use of efficient model architectures

##  References

- [GPT-2 Paper](https://d4mucfpksywv.cloudfront.net/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) - Language Models are Unsupervised Multitask Learners
- [Hugging Face Transformers Documentation](https://huggingface.co/docs/transformers/model_doc/gpt2)
- [Hugging Face Course](https://huggingface.co/learn/nlp-course/chapter7/6) - Fine-tuning a language model

