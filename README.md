# Automated Fetal Abdominal Circumference Measurement

MSc thesis project: an integrated deep-learning system for automatic estimation of fetal abdominal circumference (AC) from ultrasound imaging.

## Contents

- `Code/` — experiments and final results.
- `GUI_Code/` — PyQt5 interface with segmentation, AC measurement, error correction, and key-frame detection.
- `Images/` — figures used in the report.
- `Report/` — thesis LaTeX source in `report.zip`.

## Model weights

Trained model weights are available from [Baidu Netdisk](https://pan.baidu.com/s/1nyXgtM3MBc5jkd86Wv8MsQ) (extraction code: `7es8`).

## Method

The system combines an edge-aware lightweight segmentation network, ellipse fitting with CNN residual regression for AC measurement, BiLSTM-based key-frame detection, and a PyQt5 interface.

## Status

Private research archive.
