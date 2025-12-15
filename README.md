# Compressive Sensing Image Reconstruction

A Python implementation of compressive sensing for image reconstruction using wavelet transforms and L1 minimization via linear programming.

## Overview

This project demonstrates the application of compressive sensing theory to reconstruct images from a small number of linear measurements. The approach leverages the sparsity of natural images in the wavelet domain to enable recovery from significantly undersampled data.

### Key Concepts

- **Wavelet Transform**: Decomposes images into sparse representations using the Discrete Wavelet Transform (DWT)
- **Compressive Sensing**: Acquires signals using far fewer measurements than traditional Nyquist sampling requires
- **L1 Minimization**: Recovers sparse signals by solving a convex optimization problem

## Method

1. **Preprocessing**: Load and normalize the input image, apply Gaussian denoising
2. **Wavelet Decomposition**: Apply 2D DWT (Daubechies wavelet) to obtain sparse coefficients
3. **Measurement**: Project the wavelet coefficients using a Bernoulli random measurement matrix
4. **Reconstruction**: Solve the L1 minimization problem using linear programming (basis pursuit)
5. **Recovery**: Apply inverse DWT to reconstruct the image

## Mathematical Formulation

The reconstruction solves the following optimization problem:

```
minimize    ||x||_1
subject to  Φx = y
```

Where:
- `x` is the sparse signal (wavelet coefficients)
- `Φ` is the measurement matrix (Bernoulli random matrix)
- `y` is the measurement vector

This is reformulated as a linear program for efficient computation.

## Requirements

```
numpy
matplotlib
pywt
pillow
scipy
```

## Usage

```python
# Run the Jupyter notebook
jupyter notebook ConvexFinalProject.ipynb
```

## Results

The notebook demonstrates:
- Sparsity analysis of wavelet sub-bands (LL, LH, HL, HH)
- Visualization of wavelet decomposition
- Image reconstruction from 10% of original measurements

## Project Structure

```
├── ConvexFinalProject.ipynb    # Main implementation notebook
├── 5.1.09.tiff                 # Sample test image
└── README.md                   # This file
```

## References

- Candès, E. J., Romberg, J., & Tao, T. (2006). Robust uncertainty principles: exact signal reconstruction from highly incomplete frequency information.
- Donoho, D. L. (2006). Compressed sensing.

## License

MIT License
