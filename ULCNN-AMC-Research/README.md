# Efficient Deep Learning Architectures for Automatic Modulation Classification

**Research project:** Automatic Modulation Classification (AMC) using compact deep-learning architectures  
**Dataset:** RadioML2016.10a  
**Author:** Arijit Datta  
**Institution:** IIEST Shibpur, Department of Electronics and Telecommunication Engineering (ETCE)  
**Research mentor:** Prof. Ankita Pramanik

## Overview

This repository collects seven Kaggle/PyTorch notebooks used in a study of efficient deep-learning architectures for AMC. The experiments use the RadioML2016.10a dataset and compare a ULCNN baseline with several architectural variants and an MCLDNN reference model.

The research motivation is to study the accuracy–efficiency trade-off for AMC models intended eventually for resource-constrained platforms. Raspberry Pi/UAV deployment is a target direction; Kaggle CPU measurements in these notebooks must **not** be interpreted as Raspberry Pi measurements.

## Repository contents

| Notebook | Purpose |
|---|---|
| `01_ulcnn_baseline_pytorch.ipynb` | ULCNN-style PyTorch baseline with IQCF, FMDR blocks, channel attention, shuffle and CLFF |
| `02_ulcnn_tcn.ipynb` | Single-branch raw-I/Q ULCNN with a residual dilated TCN inserted after FMDR block 3 |
| `03_ulcnn_eca_attention.ipynb` | ULCNN with Efficient Channel Attention (ECA) replacing the baseline channel-attention module |
| `04_ulcnn_se_attention.ipynb` | ULCNN with Squeeze-and-Excitation (SE) channel recalibration |
| `05_dual_branch_amplitude_phase.ipynb` | Dual-branch ULCNN-inspired model using amplitude- and phase-derived representations |
| `06_parallel_eca_se_proposed.ipynb` | Proposed parallel ECA–SE attention with learnable gated fusion and residual interpolation |
| `07_mcldnn_reference.ipynb` | MCLDNN PyTorch reference/comparison experiment |

## Dataset

The RadioML2016.10a pickle file is **not included** in this repository. Obtain it from the dataset source used by the experiments:

- Kaggle dataset: https://www.kaggle.com/datasets/nolasthitnotomorrow/radioml2016-deepsigcom

Attach the dataset to your Kaggle notebook or update the `DATA_PATH` setting in the relevant notebook to point to your local copy. Some notebooks include automatic path discovery; check the configuration/data-loading section before running.

The presentation describes RadioML2016.10a as containing 220,000 examples, 11 modulation classes, 128 I/Q time steps and SNR values from -20 dB to +18 dB.

## Experimental protocol

Several comparison notebooks document a stratified 35%/15%/50% train/validation/test split by modulation class and SNR, with training-only 4x quarter-turn I/Q rotation augmentation. The controlled v2 attention experiments describe three seeds (2016, 2017, 2018), batch size 128, Adam, learning rate 1e-3, validation-loss checkpoint selection and early stopping.

**Important:** Do not assume every notebook is directly comparable merely because it uses the same dataset. Check each notebook's protocol, data hash, split hash, preprocessing, training configuration and executed seed results. The MCLDNN notebook includes architecture-specific input scaling and LSTM initialization choices. The dual-branch notebook also documents representation-specific differences. Report such differences in any paper or comparison.

## Reported results and interpretation

The accompanying progress presentation reports the following preliminary figures:

- ULCNN local baseline implementation: 61.07% test accuracy, 9,751 parameters.
- ULCNN + ECA: 61.17 ± 0.14%, 8,493 parameters.
- ULCNN + SE: 60.86 ± 0.24%, 9,447 parameters.
- ULCNN + Parallel ECA–SE: 62.21 ± 0.27%, 9,261 parameters, approximately 0.192 M MACs.
- Published ULCNN figure cited in the presentation: 62.47%.

These figures are copied from the research progress presentation and notebook outputs available at the time of repository preparation. They are preliminary, not a claim of a new state of the art. In particular, the proposed result is 1.04 percentage points above the local baseline implementation but 0.26 points below the published ULCNN figure cited in the presentation. Verify the exact protocol and rerun results before using them in a paper.

The presentation also reports Kaggle CPU batch-1 latency. This is environment-specific and is **not** edge-device latency. Re-benchmark on the target Raspberry Pi hardware before making deployment claims.

## How to run

1. Open https://www.kaggle.com/ and create a notebook.
2. Add the RadioML2016.10a dataset to the notebook.
3. Upload/import the relevant `.ipynb` notebook from `notebooks/`.
4. Confirm the dataset path in its data-loading cell.
5. Select an appropriate Kaggle accelerator (CPU/GPU) based on the notebook.
6. Run the notebook from top to bottom.
7. Preserve the printed data/split hashes, random seeds, test metrics and hardware details when recording results.

The notebooks use Python with PyTorch, NumPy, scikit-learn and Matplotlib. See `requirements.txt` for a starting dependency list. Kaggle's preinstalled versions may differ.

## Evaluation dimensions

The experiments consider classification accuracy and related per-class metrics, accuracy across SNR, confusion matrices, trainable parameter count, approximate MACs, saved model size and batch-1 inference latency. MAC counting conventions and included operations are described in the individual notebooks; compare MAC values only when the counting conventions match.

## Limitations and next steps

- Validate robustness under channel conditions beyond the current dataset protocol.
- Complete controlled ablations with identical splits, seeds and training settings.
- Benchmark trained checkpoints on Raspberry Pi 4B (or the intended edge hardware).
- Record software versions, hardware, hashes and complete results for reproducibility.
- Avoid using the held-out test set for model selection or hyperparameter tuning.

## References

1. L. Guo, Y. Wang, Y. Liu, Y. Lin, H. Zhao, and G. Gui, “Ultralight Convolutional Neural Network for Automatic Modulation Classification in Internet Unmanned Aerial Vehicles,” *IEEE Internet of Things Journal*, vol. 11, no. 11, pp. 20831–20839, 2024. DOI: https://doi.org/10.1109/JIOT.2024.3373497
2. T. J. O’Shea and N. West, “Radio Machine Learning Dataset Generation with GNU Radio,” *Proceedings of the 6th GNU Radio Conference*, 2016.
3. Q. Wang et al., “ECA-Net: Efficient Channel Attention for Deep Convolutional Neural Networks,” *CVPR*, 2020.
4. J. Hu, L. Shen, and G. Sun, “Squeeze-and-Excitation Networks,” *CVPR*, 2018.
5. S. Bai, J. Z. Kolter, and V. Koltun, “An Empirical Evaluation of Generic Convolutional and Recurrent Networks for Sequence Modeling,” arXiv:1803.01271, 2018.
6. J. Xu, C. Luo, G. Parr, and Y. Luo, “A Spatiotemporal Multi-Channel Learning Framework for Automatic Modulation Recognition,” *IEEE Wireless Communications Letters*, vol. 9, no. 10, pp. 1629–1632, 2020. DOI: https://doi.org/10.1109/LWC.2020.2999453

## Acknowledgement

This work was carried out under the guidance of Prof. Ankita Pramanik, Department of Electronics and Telecommunication Engineering, IIEST Shibpur.
