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

### Footnotes
Some key findings were based on previous research^[See Radford et al., 2018].

### Task List
- [x] Set up wiki.
- [x] Add project documentation.
- [ ] Perform peer review.
- [ ] Publish final version.

---

## References
[^1]: Alec Radford, Karthik Narasimhan, Tim Salimans, and Ilya Sutskever. 2018. Improving Language Understanding by Generative Pre-Training. [Paper Link](https://s3-us-west-2.amazonaws.com/openai-assets/research-covers/language-unsupervised/language_understanding_paper.pdf)
[^2]: Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, et al. 2021. LoRA: Low-Rank Adaptation of Large Language Models. [arXiv Link](https://arxiv.org/abs/2106.09685)
[^3]: Tim Dettmers, Artidoro Pagnoni, Ari Holtzman, and Luke Zettlemoyer. 2023. QLoRA: Efficient Finetuning of Quantized LLMs. [arXiv Link](https://arxiv.org/abs/2305.14314)
[^4]: Leo Gao et al. 2020. The Pile: An 800GB Dataset of Diverse Text for Language Modeling. [arXiv Link](https://arxiv.org/abs/2101.00027)
[^6]: Guilherme Penedo et al. 2023. The RefinedWeb Dataset for Falcon LLM: Outperforming Curated Corpora with Web Data. [arXiv Link](https://arxiv.org/abs/2306.01116)
[^7]: Philipp Singer. 2023. While quantization can degrade inference accuracy, it can also act as a cheap way of adding regularization. [Twitter Link](https://twitter.com/ph_singer/status/1681961743096901634)
[^10]: Andrew Thompson. 2019. 10,700 articles from the front page of the Times. [Dataset Link](https://components.one/datasets/above-the-fold)
[^11]: Hugo Touvron et al. 2023. LLaMA: Open and Efficient Foundation Language Models. [arXiv Link](https://arxiv.org/abs/2302.13971)
[^12]: Various Authors. 2023. Human Evaluation is Gold Standard. [arXiv Link](https://arxiv.org/abs/2307.09288)
