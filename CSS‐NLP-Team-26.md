# Welcome to the CSS-NLP Wiki!

## Abstract
This project explores the generation of newspaper articles using a variety of Natural Language Processing techniques. We trained and evaluated multiple language models, including traditional n-gram models and fine-tuned large language models like LLaMa2-7B and GPT-Neo.

## Introduction
Natural Language Generation (NLG) has evolved rapidly, with advancements in large-scale language models. This wiki documents our journey in building and evaluating models for generating realistic fake articles.

## Recent Developments
- **Fine-Tuning**: Custom task adaptation using pre-trained transformer models.
- **LoRA**: Efficient low-rank adaptation of LLMs for resource-constrained environments.
- **QLoRA**: Combining LoRA with model quantization for fine-tuning on commodity hardware.

## Data
The dataset consists of 10,700 New York Times front-page articles, providing a comprehensive foundation for training and evaluation.

## Models
- **n-grams**: Classical statistical model based on word frequency.
- **LLaMa2-7B**: Open-source large language model by Meta.
- **Falcon-7B**: High-quality model trained on RefinedWeb.
- **GPT-Neo-1.3B**: Open GPT-3-like model by EleutherAI.

## Evaluation
- **Automated Metrics**: BLEU scores for comparing generated text with source text.
- **Human Evaluation**: Turing test-inspired guessing game for assessing realism.

## Results
| Model     | BLEU Score (%) | Human Accuracy (%) |
|-----------|----------------|---------------------|
| n-grams   | 9.89           | 100                 |
| LLaMa2    | 8.55           | 100                 |
| Falcon    | 7.65           | 100                 |
| GPT-Neo   | 9.62           | 100                 |

## Limitations
- Context truncation for long articles.
- Human evaluation biases due to non-double-blind setup.

## Conclusion
We demonstrate the potential of fine-tuned LLMs in realistic text generation while highlighting evaluation challenges.

---

## Additional Features

### Internal Links
- For more details, see the [Model Training](./Model_Training.md) page.
- Refer to the [Evaluation Details](./Evaluation.md) page for comprehensive metrics.

### External Links
- Visit the [GitHub Repository](https://github.com/sudhang/css-nlp) for source code.
- Explore [HuggingFace](https://huggingface.co/) for pretrained models and tools.

### Images
![Sample Graph](https://via.placeholder.com/400?text=Sample+Graph)

### Footnotes
Some key findings were based on previous research^[See Radford et al., 2018].

### Task List
- [x] Set up wiki.
- [x] Add project documentation.
- [ ] Perform peer review.
- [ ] Publish final version.

---

## References
1. [Radford et al., 2018](https://s3-us-west-2.amazonaws.com/openai-assets/research-covers/language-unsupervised/language_understanding_paper.pdf)
2. [Hugging Face Blog on Text Generation](https://huggingface.co/blog/how-to-generate)
