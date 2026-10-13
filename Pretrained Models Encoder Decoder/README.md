# DialogSum Summarization: Zero-Shot, One-Shot, and Few-Shot Inference

**Author:** Fatemeh Ebrahimi

---

## Overview

This repository contains three Jupyter notebooks that explore in-context learning strategies for abstractive dialogue summarization using the `google/flan-t5-base` model on the `knkarthick/dialogsum` dataset. The notebooks demonstrate zero-shot, one-shot, and few-shot prompting techniques and provide a comparative analysis of their performance on the same downstream task.

---

## Dataset

**Name:** `knkarthick/dialogsum`

DialogSum is a large-scale dialogue summarization dataset built from real-life conversations. Each sample contains a multi-turn dialogue and a human-written abstractive summary.

| Split      | Number of Rows |
|------------|----------------|
| Train      | 12,460         |
| Validation | 500            |
| Test       | 1,500          |

**Features:** `id`, `dialogue`, `summary`, `topic`

---

## Model

**Checkpoint:** `google/flan-t5-base`

FLAN-T5 is an instruction-tuned variant of T5, trained on a large collection of tasks phrased as natural language instructions. Its instruction-following capability makes it well-suited for prompt-based inference without fine-tuning.

---

## Notebooks

### 1. `zero_shot_inference.ipynb`

**Description:** The model receives only the target dialogue and a short instruction, with no prior examples.

**Prompt Template:**
```
This is the Dialogue :
{dialogue}
What is going on?
```

**Characteristics:**
- Minimal context, fastest inference.
- No demonstration examples provided.
- Relies entirely on the model's pre-trained instruction-following ability.

---

### 2. `one_shot_inference.ipynb`

**Description:** The model receives one complete dialogue-summary pair as a demonstration, followed by the target dialogue to summarize.

**Prompt Template:**
```
Dialogue :
{example_dialogue}

Summary :
{example_summary}

Dialogue :
{target_dialogue}

Summary :

```

**Characteristics:**
- Single demonstration example.
- Provides the model with a format and style reference.
- Input length increases significantly (warning observed: 727 tokens vs. 512 max).

---

### 3. `few_shot_inference.ipynb`

**Description:** The model receives multiple dialogue-summary pairs (eight in this experiment) as demonstrations before the target dialogue.

**Prompt Template:**
```
Example Number N :

Dialogue :
{dialogue}

Summary :
{summary}

...

Now, Final Dialogue :
{target_dialogue}
Summary :

```

**Characteristics:**
- Eight demonstrations provided.
- Strongest in-context signal for output style and length.
- Very long prompts; requires attention to the model's 512-token input limit.

---

## Comparison

| Aspect                | Zero-Shot                          | One-Shot                            | Few-Shot                                  |
|-----------------------|------------------------------------|-------------------------------------|-------------------------------------------|
| Number of examples    | 0                                  | 1                                   | 8                                         |
| Prompt length         | Short                              | Medium                              | Long                                      |
| Token limit risk      | Low                                | Moderate (727 tokens observed)      | High                                      |
| Output quality        | Basic, sometimes off-target        | Improved format adherence           | Best stylistic alignment                  |
| Inference speed       | Fastest                            | Moderate                            | Slowest                                   |
| Setup complexity      | Minimal                            | Low                                 | Higher (loop over examples)               |

### Observed Results

- **Zero-Shot:** Produced a short, partially correct summary but missed the core persuasive intent of the dialogue. Example output: *"Person1 is stuck in traffic. The traffic jam is always congested. The public transport system is good."*
- **One-Shot:** The model correctly identified the topic (traffic jam) but generated a degenerate continuation that repeated the dialogue rather than producing a concise summary.
- **Few-Shot:** With eight examples, the model demonstrated stronger adherence to the expected summary format, though output quality still depends on the underlying model's capacity.

---

## Key Takeaways

1. Increasing the number of in-context examples generally improves output format and relevance.
2. Prompt length grows linearly with the number of shots, which can exceed the model's maximum input length (512 tokens for FLAN-T5).
3. FLAN-T5-base is not fine-tuned on DialogSum; therefore, all three approaches operate purely through in-context learning.
4. Few-shot prompting yields the most consistent results, at the cost of longer prompts and slower inference.
5. For production use, fine-tuning on the training split would likely outperform all three prompting strategies.

---

## Requirements

```
datasets
transformers
torch
jupyter
```

Install with:
```bash
pip install datasets transformers torch jupyter
```

---

## Usage

1. Open any of the three notebooks in Jupyter.
2. Run all cells sequentially.
3. The model and dataset will be downloaded automatically from Hugging Face on first execution.
4. Compare the printed prompts and completions across notebooks.

---

## Project Structure

```
.
├── zero_shot_inference.ipynb
├── one_shot_inference.ipynb
├── few_shot_inference.ipynb
└── README.md
```

---

## Author

**Fatemeh Ebrahimi**

---

## License

This project is intended for educational and research purposes. The DialogSum dataset and FLAN-T5 model are subject to their respective licenses on Hugging Face.
