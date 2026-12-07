# Efficient Deep Learning Architectures for Automatic Modulation Classification (AMC)

A research project investigating lightweight deep learning architectures for Automatic Modulation Classification (AMC) using the RadioML 2016.10a dataset, with ULCNN as the primary baseline.

## 1. Overview

Automatic Modulation Classification (AMC) is an important task in wireless communication systems. It identifies the modulation scheme of a received radio signal without requiring prior knowledge of the transmitter parameters.

This project investigates efficient CNN-based architectures for AMC, focusing on classification performance, model complexity, and computational efficiency.

The main objective is to explore lightweight architectural modifications to ULCNN while maintaining competitive classification accuracy.

## 2. Research Objectives

- Study and implement the ULCNN architecture as a baseline.
- Investigate temporal feature extraction using Temporal Convolutional Networks (TCN).
- Evaluate channel attention mechanisms such as ECA and SE.
- Explore dual-branch amplitude–phase feature extraction.
- Develop a parallel ECA-SE attention architecture with learnable gated fusion.
- Compare classification accuracy and computational complexity across architectures.
- Investigate the suitability of lightweight models for resource-constrained platforms.

## 3. Dataset

**RadioML 2016.10a**

| Property | Description |
|---|---|
| Dataset | RadioML 2016.10a |
| Total examples | 220,000 |
| Modulation classes | 11 |
| Signal representation | In-phase (I) and Quadrature (Q) |
| Sequence length | 128 time steps |
| SNR range | -20 dB to +18 dB |
| Task | Automatic Modulation Classification |

The dataset contains eleven modulation classes and signals under different signal-to-noise ratio (SNR) conditions.

**Note:** The dataset is not included in this repository. Download it separately and configure the dataset path in the notebooks.

## 4. Architectures and Experiments

The repository contains implementations and experiments for the following architectures:

| No. | Architecture | Purpose |
|---|---|---|
| 1 | ULCNN Baseline | Reference lightweight CNN |
| 2 | ULCNN + TCN | Temporal feature extraction |
| 3 | ULCNN + ECA | Efficient channel attention |
| 4 | ULCNN + SE | Squeeze-and-Excitation attention |
| 5 | Dual-Branch Amplitude–Phase | Separate signal feature representations |
| 6 | Parallel ECA-SE | Parallel attention with learnable gated fusion |
| 7 | MCLDNN | Reference architecture for comparison |

### Proposed Architecture: Parallel ECA-SE

The proposed architecture investigates parallel channel attention using:

- **ECA:** Efficient Channel Attention for capturing channel-wise dependencies.
- **SE:** Squeeze-and-Excitation for adaptive channel recalibration.
- **Learnable Gated Fusion:** Combines the outputs of the two attention branches through learnable weights.

The objective is to investigate whether combining complementary attention mechanisms can improve feature representation without introducing excessive computational overhead.

## 5. Preliminary Experimental Results

The following results are preliminary results collected during the research experiments and progress evaluation.

| Model | Accuracy | Parameters |
|---|---:|---:|
| Local ULCNN Baseline | 61.07% | 9,751 |
| ULCNN + ECA | 61.17 ± 0.14% | 8,493 |
| ULCNN + SE | 60.86 ± 0.24% | 9,447 |
| Proposed Parallel ECA-SE | 62.21 ± 0.27% | 9,261 |
| Published ULCNN | 62.47% | 9,751 |

**Important:** The published ULCNN result is reported in the reference paper. It should not be treated as a result obtained by the local experimental implementation.

The proposed architecture currently achieves 62.21% preliminary accuracy. This is higher than the local baseline but remains below the published ULCNN result.

Further controlled experiments are required before making definitive performance claims.

## 6. Computational Complexity

Preliminary measurements for the proposed Parallel ECA-SE architecture:

| Metric | Value |
|---|---:|
| Parameters | 9,261 |
| MACs per sample | Approximately 0.192 million |
| Test accuracy | 62.209 ± 0.270% |

Latency measurements depend on the hardware and inference configuration. Desktop GPU or CPU measurements should not be interpreted as Raspberry Pi deployment measurements.

## 7. Repository Structure

```text
ULCNN-AMC-Research/
│
├── notebooks/
│   ├── 01_ulcnn_baseline_pytorch.ipynb
│   ├── 02_ulcnn_tcn.ipynb
│   ├── 03_ulcnn_eca_attention.ipynb
│   ├── 04_ulcnn_se_attention.ipynb
│   ├── 05_dual_branch_amplitude_phase.ipynb
│   ├── 06_parallel_eca_se_proposed.ipynb
│   └── 07_mcldnn_reference.ipynb
│
├── results/
├── figures/
├── docs/
├── requirements.txt
└── README.md
```

## 8. Installation and Usage

Clone the repository:

```bash
git clone https://github.com/Arijit127200/ULCNN-AMC-Research.git

cd ULCNN-AMC-Research
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Open the notebooks using Jupyter Notebook or Google Colab.

```bash
jupyter notebook
```

Download RadioML 2016.10a separately and update the dataset path inside the relevant notebook before execution.

## 9. Technologies Used

- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Kaggle / Google Colab

## 10. Future Work

- Controlled experiments using identical data splits and random seeds.
- Evaluation across different SNR conditions.
- Robustness analysis under channel impairments.
- Model pruning and quantization.
- Detailed MACs, parameter count, and inference latency comparisons.
- Deployment and benchmarking on Raspberry Pi 4B.
- Further investigation of lightweight AMC architectures for UAV and wireless spectrum-monitoring applications.

## 11. References

1. Guo et al., "ULCNN: ..." IEEE Internet of Things Journal, 2024. DOI: [10.1109/JIOT.2024.3373497](https://doi.org/10.1109/JIOT.2024.3373497).

2. Hu, J., Shen, L., and Sun, G., "Squeeze-and-Excitation Networks," Proceedings of CVPR, 2018.

3. Wang, Q. et al., "ECA-Net: Efficient Channel Attention for Deep Convolutional Neural Networks," Proceedings of CVPR, 2020.

4. O'Shea, T. J. and West, N., "Radio Machine Learning Dataset Generation with GNU Radio," Proceedings of the GNU Radio Conference, 2016.

## 12. Author

**Arijit Datta**  
M.Tech Research Student  
Department of Electronics and Telecommunication Engineering (ETCE)  
Indian Institute of Engineering Science and Technology, Shibpur

Research Area: Deep Learning, Automatic Modulation Classification, Lightweight Neural Networks and Wireless Communication.

---

*This repository is intended for academic and research purposes. Experimental results are preliminary and may be updated as further evaluations are conducted.*
