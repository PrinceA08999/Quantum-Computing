# Reinforcement Learning Algorithms from Scratch

A collection of **19 Quantum Computing implementations** built in Python and Jupyter Notebooks, to explore quantum gates, superposition, entanglement, and query complexity.

---

> **Attribution & Learning Context:** These implementations were built while following *Quantum Computing using Python* course by *Diego Emilio Serrano* and *Quantum Computing Coding Tutorial* video by *Lukas's Lab* on youtube, with few instructions and modifications. For further context, learning, and resources visit aforementioned youtube channels.

---

# Running Instructions

1. Clone the repository:
   ```bash
   git clone [https://github.com/PrinceA08999/Quantum-Computing.git](https://github.com/PrinceA08999/Quantum-Computing.git)
   cd Quantum-Computing
   ```

2. Create and activate a Conda environment with (latest) Python:
   ```bash
   conda create -n qc-env python=3
   conda activate qc-env
   ```

3. Install the required libraries:
   ```bash
   pip install qiskit[visualization] qiskit-aer qiskit-ibm-runtime
   ```

3. Install an interactive runner (choose one based on your preference):
   ```bash
   # For Jupyter Notebook in browser:
   pip install notebook
   
   # Or for running notebooks inside VS Code
   pip install ipykernel
   ```