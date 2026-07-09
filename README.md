# Hybrid Deep Learning Model for Solving Nonlinear Partial Differential Equations

## Overview
This research presents a comprehensive study on the application of **Physics-Informed Neural Networks (PINNs)** for solving **nonlinear partial differential equations (NLPDEs)** — equations widely used to model complex physical and engineering phenomena such as wave propagation, fluid dynamics, heat transfer, and nonlinear interactions.

Traditional numerical methods (finite difference, finite element, spectral techniques) often struggle with computational cost, numerical stability, and accuracy — especially for strongly nonlinear or high-dimensional problems. This project addresses these limitations using a modern computational framework that combines deep learning with governing physical laws.

## Methodology
- **Physics-Informed Neural Networks (PINNs):** The governing nonlinear differential equations, along with initial and boundary conditions, are directly incorporated into the loss function of a deep neural network — ensuring predictions are physically consistent rather than purely data-driven.
- **Network Architecture:** Multiple fully connected hidden layers using the **Tanh activation function**, chosen for its smooth, differentiable output — essential for computing higher-order derivatives via automatic differentiation.
- **Automatic Differentiation:** Used to accurately compute the derivatives required by the governing PDEs within the network.
- **Hybrid Optimization Strategy:** Combines the **Adam optimizer** with the **L-BFGS algorithm** to improve training performance, convergence speed, and final solution accuracy.

## Benchmark Evaluation
The model was tested on four benchmark nonlinear PDE cases with increasing complexity:
- U₆(x, t)
- U₈(x, t)
- U₁₆(x, t)
- U₁₈(x, t)

## Results
- **Relative L² errors:** ranging from **1.61 × 10⁻⁴ to 4.17 × 10⁻³**
- **Absolute errors:** generally below **10⁻⁴**

These results confirm that the PINNs-based approach achieves high solution accuracy even as problem complexity increases.

## Key Findings
- PINNs provide a **robust, accurate, and mesh-free framework** for solving nonlinear PDEs
- The hybrid Adam + L-BFGS optimization significantly improves convergence and precision
- The approach offers strong advantages over traditional numerical methods, particularly for high-dimensional or strongly nonlinear systems
- Demonstrates strong potential for real-world scientific and engineering applications

## Tools & Technologies
- **Python**
- **TensorFlow**
- **PyTorch**

## Applications
This methodology is valuable for problems involving:
- Wave propagation modeling
- Fluid dynamics simulation
- Heat transfer analysis
- Nonlinear interaction systems in engineering and physics
- Any domain requiring efficient, mesh-free numerical solutions to complex PDEs

## Keywords
Nonlinear Partial Differential Equations (NLPDEs), Physics-Informed Neural Networks (PINNs), Tanh Activation Function, Deep Learning, Automatic Differentiation

## Author
**Saira Altaf**
Data Scientist | MS Data Science (UMT) | MPhil Mathematics (University of Sargodha)
📧 sheikhsaira378@gmail.com
