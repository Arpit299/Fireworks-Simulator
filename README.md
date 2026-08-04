# Fireworks Simulator

An interactive fireworks simulation built with Python using `NumPy` for physics calculations and `Matplotlib` for animation.

## Features

- **Particle Physics**: Simulates gravity and velocity for realistic explosion effects.
- **Randomized Events**: Every firework has a unique origin point, particle count, and color.
- **Animations**: Uses Matplotlib's `FuncAnimation` for smooth, high-performance rendering in Jupyter/Colab environments.

## Installation

To run this locally, ensure you have the following dependencies installed:

```bash
pip install numpy matplotlib ipython
```

## Usage

Simply execute the notebook cells. The simulation generates a `JSHTML` animation that can be viewed directly in your browser or notebook interface.

```python
# Main simulation loop example
anim = FuncAnimation(fig, animate, frames=100, interval=50)
HTML(anim.to_jshtml())
```
