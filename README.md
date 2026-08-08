# NumPy Fundamentals

Hands-on notebooks covering NumPy from the ground up, built as part of a self-directed path toward becoming an AI/ML Engineer.

## What's covered

**Numpy_fundamentals.ipynb**
- Why NumPy: performance comparison against native Python lists
- Creating arrays: `np.array()`, `np.zeros()`, `np.ones()`, `np.full()`, `np.random.random()`, `np.arange()`
- Vectors (1D), matrices (2D), and tensors (3D+)
- Array properties: `shape`, `ndim`, `size`, `dtype`, `itemsize`, `nbytes`
- Reshaping, flattening (`flatten()`), squeezing (`np.squeeze()`), `ravel()` vs `flatten()`, and transposing

**Operations_On_Numpy_Arrays.ipynb**
- Indexing and slicing (1D, 2D, and 3D arrays, including negative indexing and chain vs multi-dimensional indexing)
- Sorting arrays (1D and 2D, row-wise vs column-wise)
- Fancy indexing and boolean masking
- `np.where()` for conditional selection and value replacement
- Adding/removing data: `np.concatenate()`, `np.vstack()`, `np.hstack()`, `np.delete()`
- Array statistics: mean, median, variance, standard deviation, min/max, percentile
- Vectorized operations (element-wise math, `np.vectorize()`)
- Broadcasting rules and failure cases

**Practicing_operations_on_data.ipynb**
- Applied practice: analyzing a small sales dataset using slicing, aggregation (`sum`, `min`, `max`, `mean`, `cumsum`) across axes, and visualizing results with Matplotlib

## Why this matters

NumPy arrays are the foundation of almost every ML/DL computation. Understanding how to create, inspect, reshape, and operate on them — efficiently, using vectorization and broadcasting instead of loops — is a prerequisite before moving into linear algebra, deep learning frameworks, and model building.

## Structure
Numpy_fundamentals.ipynb
Operations_On_Numpy_Arrays.ipynb
Practicing_operations_on_data.ipynb
requirements.txt

## About

This repository is part of a structured self-study plan covering Python, data structures & algorithms, mathematical foundations (linear algebra, probability & statistics), and deep learning — building toward a career in AI/ML engineering.

---
*Currently a BS Computer Science student, learning in public.*
