# Image Quality Degradation & Objective Assessment
This repository contains the complete implementation of the assignment on **image quality degradation simulation and objective quality assessment**, as specified in the course requirements.

---

## Project Structure
```
assignment2/
├── original_images/          # Input 5 grayscale original images (.png)
├── gaussian_noise_images/    # Output degraded images with Gaussian noise
├── gaussian_blur_images/      # Output degraded images with Gaussian blur
├── scaling_images/           # Output degraded images with reduced resolution
├── jpeg_images/              # Output degraded images with JPEG compression
└── assignment2.ipynb         # Full implementation (code + answers)
```

---

## Assignment Overview
The project simulates four common image degradation types and evaluates their quality using two key metrics:
- **SSIM (Structural Similarity Index Measure)**: Full-reference metric, range 0–1 (higher = better quality).
- **BRISQUE (Blind/Referenceless Image Spatial Quality Evaluator)**: No-reference metric, range 0–100 (lower = better quality).

The implementation follows five core tasks:
1.  **Image Dataset Inspection**: Load and analyze original images (dimensions, bit depth, histograms).
2.  **Degradation Function Implementation**: Use AI assistance to build functions for Gaussian blur, Gaussian noise, resolution reduction, and JPEG compression.
3.  **Degradation Simulation**: Apply each degradation with three parameter levels and save results to dedicated folders.
4.  **Objective Metrics Calculation**: Compute SSIM and BRISQUE for all degraded images and store results in a structured DataFrame.
5.  **Metrics Comparison**: Visualize the relationship between SSIM and BRISQUE with a scatter plot, and analyze quality rankings and metric consistency.

---

## Requirements
The following Python libraries are required:
```bash
pip install opencv-python numpy pandas matplotlib pillow torch piq torchvision
```

---

## How to Run
1.  Place your 5 original `.png` grayscale images in the `original_images/` folder.
2.  Open `assignment2.ipynb` in Jupyter Notebook/Lab.
3.  Run the cells sequentially from Part 1 to Part 5.
4.  All degraded images will be saved to their respective folders automatically.

---

## Key Results & Findings
- **Metric Consistency**: SSIM and BRISQUE show a strong negative correlation, indicating consistent quality rankings across all degradation types.
- **Worst Quality**: Extreme resolution reduction (scaling factor = 0.1) and severe Gaussian noise (σ = 50) produce the lowest quality scores, with the lowest SSIM and highest BRISQUE values.
- **Best Quality**: Mild Gaussian blur (σ = 0.5) and high-quality JPEG compression (quality = 70) yield the highest quality, with near-maximum SSIM and minimal BRISQUE scores.

---
