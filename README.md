# Learn ML

This repository contains machine learning projects focused on linear regression, including implementations for both simple (single variable) and multiple linear regression models. The projects use Python with popular data science libraries to build and train regression models.

## Setup

### Prerequisites

- [Conda](https://docs.conda.io/en/latest/) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html) installed on your system

### Creating the Conda Environment

1. **Create a new conda environment** with Python:
   ```bash
   conda create -n ml_examples python=3.10
   ```

2. **Activate the environment**:
   ```bash
   conda activate ml_examples
   ```

3. **Install dependencies** from `requirements.txt`:
   ```bash
   pip install -r requirements.txt
   ```

### Deactivating the Environment

When you're done working, you can deactivate the environment:
```bash
conda deactivate
```

## Project Structure

- `simple_linear_regression/` - Single variable linear regression implementations
- `multiple_linear_regression/` - Multiple variable linear regression implementations
