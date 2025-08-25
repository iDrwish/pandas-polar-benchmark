# Pandas vs Polars Performance Benchmark

A performance comparison between Pandas and Polars. Created to settle a debate with a data scientist about which is faster! 🥊

## Overview

This benchmark compares Pandas and Polars across common data operations to see which performs better. All tests are in the Jupyter notebook `pandas_vs_polars_comparison.ipynb`.

## Features

- **Side-by-side API comparison**: See how common data manipulation tasks are performed in both libraries.
- **Performance benchmarks**: Compare the execution time of various operations, including:
    - Data loading and creation
    - Filtering and selection
    - GroupBy aggregations
    - Join operations
    - Window functions
    - String manipulations
- **Memory usage analysis**: Understand the memory footprint of both libraries for a large dataset.
- **Lazy vs. Eager execution**: Explore Polars' powerful lazy evaluation feature and its impact on query optimization.
- **Multi-threading capabilities**: See how Polars leverages modern multi-core processors for parallel execution.

## Getting Started

### Prerequisites

- Python 3.12+
- `uv` package manager

### Installation

1. **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/pandas-polar-poc.git
    cd pandas-polar-poc
    ```

2. **Install dependencies using `uv`:**
    ```bash
    uv sync
    ```

3. **Activate the virtual environment:**
    ```bash
    source .venv/bin/activate
    ```

### Running the Notebook

1. **Start Jupyter Lab:**
    ```bash
    jupyter lab
    ```

2. Open the `pandas_vs_polars_comparison.ipynb` notebook and run the cells to see the comparison and benchmarks.

## Project Structure

```
pandas-polar-poc/
├── .venv/                         # Virtual environment (created by uv)
├── pandas_vs_polars_comparison.ipynb  # Main comparison notebook
├── pyproject.toml                 # Project configuration
├── README.md                      # This file
└── .python-version                # Python version specification
```

## Key Findings

**Polars consistently outperforms Pandas** in most operations:

- **GroupBy aggregations**: 3-5x faster
- **Filtering operations**: 2-3x faster
- **Join operations**: 2-4x faster
- **Memory efficiency**: Polars uses significantly less memory due to its columnar format

However, **Pandas remains a strong contender** due to:
- Mature ecosystem and extensive documentation
- Broader community support
- More flexible data manipulation for complex scenarios
- Better integration with visualization libraries

## When to Use Each

### Use Pandas When:
- Working with smaller datasets (< 1GB)
- Need extensive ecosystem integration
- Complex time series analysis
- Prototyping and exploration

### Use Polars When:
- Working with large datasets (> 1GB)
- Performance is critical
- Building data pipelines
- Memory usage matters

## Performance Benchmark Summary

The notebook includes comprehensive benchmarks comparing:

1. **DataFrame Creation**: Speed of creating DataFrames from dictionaries
2. **Filtering**: Performance of boolean indexing and filtering
3. **Aggregations**: GroupBy operations with multiple aggregation functions
4. **Joins**: Left join operations on categorical columns
5. **Window Functions**: Rolling means and cumulative sums
6. **String Operations**: Upper case conversion, pattern matching, and splitting

## Contributing

Contributions are welcome! If you have suggestions for additional benchmarks or improvements, please feel free to:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is open source and available under the MIT License.

## Acknowledgments

- [Pandas Documentation](https://pandas.pydata.org/)
- [Polars Documentation](https://pola-rs.github.io/polars/py-polars/html/index.html)
- The open-source community for both libraries
