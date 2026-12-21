# Reproducing MDocAgent on PaperTab

Setup: 1x A100 (Colab), official code, Qwen2-VL-7B + Llama-3.1-8B, ColBERTv2 + ColPali, GPT-4o judge.

### 4.1 Accuracy compared with the paper

| Setting | Questions | Correct | Unanswered | Our accuracy | Paper | Difference |
|---|---|---|---|---|---|---|
| Top-1 | 393 | 94 | 0 | **0.239** | 0.219 | +0.020 |

### 4.2 Key observation

- Top-1 accuracy of 0.239 is 2.0 points **above** the paper.

### 4.3 Examples answered correctly

**Q:** On which benchmarks they achieve the state of the art?  
**Gold:** SimpleQuestions, WebQSP  
**MDocAgent:** The approach achieves state-of-the-art accuracy for both single-relation (SimpleQuestions) and multi-relation (WebQSP) QA benchmarks.

**Q:** How do they calculate a static embedding for each word?  
**Gold:** They use the first principal component of a word's contextualized representation in a given layer as its static embedding.  
**MDocAgent:** To calculate a static embedding for each word, they take the first principal component (PC) of the word's contextualized representations in a given layer.

**Q:** Which eight NER tasks did they evaluate on?  
**Gold:** BC5CDR-disease, NCBI-disease, BC5CDR-chem, BC4CHEMD, BC2GM, JNLPBA, LINNAEUS, Species-800  
**MDocAgent:** The eight Named Entity Recognition (NER) tasks evaluated on are BC5CDR-disease, NCBI-disease, BC5CDR-chem, BC4CHEMD, BC2GM, JNLPBA, LINNAEUS, and Species-800.


### 4.4 Examples answered wrongly

**Q:** what language pairs are explored?  
**Gold:** De-En, En-Fr, Fr-En, En-Es, Ro-En, En-De, Ar-En, En-Ru  
**MDocAgent:** The language pairs explored in the document are Arabic → Spanish, English → Spanish, and English → Arabic. These language pairs are used in the context of zero-shot translation and cross-lingual pre-training methods.

**Q:** What accuracy does the proposed system achieve?  
**Gold:** F1 scores of 85.99 on the DL-PS data,  75.15 on the EC-MT data and 71.53 on the EC-UQ data   
**MDocAgent:** The proposed system, referred to as ALCrowd, achieves an accuracy of 85.99 F1 score on the DL-PS dataset.

**Q:** What is the performance of BERT on the task?  
**Gold:** F1 scores are:
HUBES-PHI: Detection(0.965), Classification relaxed (0.95), Classification strict (0.937)
Medoccan: Detection(0.972), Classification (0.967)  
**MDocAgent:** Based on the provided text, BERT has shown outstanding performance in NERC-like tasks, improving the state-of-the-art results for almost every dataset and language. However, the text does not directly provide the performance metrics of BERT on the task.

