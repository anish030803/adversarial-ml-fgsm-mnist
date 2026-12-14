# Adversarial Attacks and Defenses on an Image Classifier (FGSM, PGD, Adversarial Training)

Evaluating how robust a TensorFlow CNN is to evasion attacks on MNIST, and how much of that robustness a practical defense recovers. Built for the *AI for Cybersecurity* course (Module 15 capstone), Northeastern University.

## Key results (10,000-image test set, epsilon in pixel scale 0-1)

| Evaluation | Baseline CNN | Adversarial training |
|---|---|---|
| Clean accuracy | 99.0% | 99.0% |
| FGSM, eps 0.2 | 34.6% | 94.7% |
| PGD-20, eps 0.1 | 61.6% | 95.0% |
| PGD-20, eps 0.2 | 0.1% | 63.1% |
| PGD-20, eps 0.3 | 0.0% | 0.6% |
| Transfer FGSM (separate surrogate), eps 0.2 | 60.8% | 95.2% |

**Main finding:** FGSM-based adversarial training restores accuracy under FGSM with almost no clean-accuracy cost, but a stronger iterative PGD attack shows the gain overstates true robustness (63.1% at eps 0.2, near zero at eps 0.3).
**Gradient-masking demo:** scaling the logits makes a model look 99.0% robust to white-box FGSM, yet a transfer attack drops it to 60.8%, showing why FGSM-only evaluation is misleading.

![Accuracy vs epsilon](figures/accuracy_vs_eps.png)

## What is in this repo
- `notebooks/FGSM_Adversarial_Training_MNIST.ipynb`: executed notebook (data, baseline CNN, FGSM, adversarial training, PGD, gradient masking, metrics, confusion matrices, error analysis)
- `report/`: 7-page research report with references (attacks, defenses, finance and healthcare case studies, ethics)
- `slides/`: 10-slide summary deck
- `figures/`, `results/results.json`: charts and all reported numbers

## Methods
- **Data:** MNIST, 55,000 train / 5,000 validation / 10,000 test, pixels scaled to [0, 1]
- **Model:** small CNN (2 conv layers, pooling, dropout, dense 128), Adam, 5 epochs
- **Attacks:** white-box FGSM (eps 0 to 0.3), 20-step PGD, transfer attack from a separately trained surrogate
- **Defense:** adversarial training (eps 0.2), each batch half clean and half FGSM
- **Metrics:** accuracy, macro precision / recall / F1, confusion matrices, misclassified-image inspection; seed 42

## Reproduce
Google Colab: upload the notebook, use a GPU runtime (Runtime > Change runtime type), then Runtime > Run all (a few minutes on GPU, about 25 on CPU). Locally:
```
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt jupyter
jupyter notebook notebooks/FGSM_Adversarial_Training_MNIST.ipynb
```
Exact numbers can vary slightly across hardware and TensorFlow builds.

## Limitations
MNIST is a toy benchmark; one architecture and one run per model with no confidence intervals; FGSM/PGD only (no Carlini-Wagner or adaptive attacks run here).

## References
Goodfellow et al. (2015); Madry et al. (2018); Carlini & Wagner (2017); Athalye et al. (2018); Papernot et al. (2017); Finlayson et al. (2019); Cartella et al. (2021); Vassilev et al. (2025, NIST AI 100-2). Full APA list in the report.
