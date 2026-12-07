# CS 594: Vector Databases — Programming Project

**University of Illinois Chicago | Fall 2026 | Instructor:** A. Asudeh | [Course website](https://asudeh.github.io/teaching/archive/cs594fall26)

## 1. Abstract
Pathology images contain substantial visual information, but their associated descriptive metadata can be limited. This project investigates the use of vector representations, similarity-based retrieval, and retrieval-augmented generation to provide educational descriptive context for pathology images.

The project explores the PathVQA dataset and pathology-specific pretrained vision-language models. The effectiveness of the implemented system will be assessed through quantitative experiments and qualitative analysis.

## 2. Team 
| Team member | UIC NetID | Responsibilities |
|---|---|---|
| Anushka Gupta | 650340008 | Project carried out individually |

### 3. Problem Statement

Describe the limitations of existing pathology image metadata and explain why traditional keyword-based search may be insufficient for image retrieval.

### 4. Research Objectives

- Investigate pathology-specific vector embeddings.
- Explore vector similarity search for pathology images.
- Investigate the usefulness of retrieved textual annotations.
- Evaluate retrieval-augmented descriptive information.
- Identify limitations and potential sources of error.

### 5. Dataset

**Dataset:** PathVQA

**Source:** https://huggingface.co/datasets/flaviagiammarino/path-vqa

Document the dataset revision, actual number of images and QA records, available splits, preprocessing operations, duplicate handling and licensing considerations.

Explain the distinction between question-answer annotations and verified image captions.

### 6. System Architecture

[Insert the original architecture diagram.]

Explain each component of the implemented system and how information flows between components.

### 7. Implementation Choices

Document and justify:

- Embedding model and model revision
- Image preprocessing
- Vector dimensions and normalization
- Vector index or database selection
- Similarity metric
- Retrieval method
- Context construction
- Language model and generation settings
- Evidence attribution

Discuss alternatives considered and why the team selected its final implementation.

### 8. Repository Structure

[Insert the actual repository directory tree.]

### 9. Installation and Dependencies

**Python version:** [Version]

**Operating system:** [OS]

**Hardware:** [CPU, GPU, RAM]

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Linux/macOS:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 10. Running the System

[Insert the actual commands for dataset preparation, embedding generation, index creation, retrieval, generation and evaluation.]

For notebook execution:

```bash
jupyter notebook
```

Open the project notebook and execute its cells in order.

Document configuration parameters, required environment variables, model downloads and expected output files.

### 11. Evaluation Methodology

Describe the research hypotheses, data split strategy, baseline systems, evaluation metrics, experimental settings and qualitative review protocol.

Explain how data leakage is prevented and why the selected metrics are appropriate.

### 12. Experimental Results

| Experiment | Metric | Measured result |
|---|---|---|
| [Experiment] | [Metric] | Pending |
| [Experiment] | [Metric] | Pending |
| [Experiment] | [Metric] | Pending |

Include actual experimental results, plots, retrieval examples, failure cases and interpretation.

Do not report estimated or fabricated measurements.

### 13. Discussion

Explain whether the results support the research hypothesis.

Discuss cases where retrieval was useful and cases where retrieved annotations were irrelevant or misleading.

### 14. Known Limitations

- PathVQA annotations may not constitute complete image descriptions.
- Similarity scores are not diagnostic confidence estimates.
- Dataset coverage may not represent real-world clinical populations.
- Image quality, staining and magnification may affect retrieval.
- Language models may generate unsupported claims.
- Automated evaluation may not capture clinical correctness.
- Computational resources may limit experiment scale.

This project is an educational research prototype and is not intended for clinical diagnosis.

### 15. Future Work

[Describe improvements supported by the team's experimental observations.]

### 16. Demonstration

- Project demonstration video: [Link]
- Example retrieval outputs: [Link]
- Evaluation results: [Link]

### 17. Academic Integrity and LLM Usage

Document all actual LLM usage, including concept explanations, research assistance and syntax-level support.

Record the team's independently developed algorithmic decisions and implementation contributions.

Disclose any additional LLM assistance and consult the instructor where its permissibility is uncertain.

### 18. References

- PathVQA: https://arxiv.org/abs/2003.10286
- PathVQA dataset: https://huggingface.co/datasets/flaviagiammarino/path-vqa
- PLIP: https://github.com/pathologyfoundation/plip
- PLIP model: https://huggingface.co/vinid/plip
- FAISS: https://github.com/facebookresearch/faiss
- Course project: https://github.com/UIC-CS594-Fall2026/pathology-image-rag
