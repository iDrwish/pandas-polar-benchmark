# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Common Development Commands

### Environment Setup
- `uv sync` - Install and sync all dependencies using uv package manager
- `source .venv/bin/activate` - Activate the virtual environment (or use uv's automatic venv handling)

### Running the Project
- `python main.py` - Run the simple main script
- `jupyter lab` - Start Jupyter Lab to work with the comparison notebook
- `jupyter notebook` - Alternative Jupyter interface

### Key Files
- `pandas_vs_polars_comparison.ipynb` - Main comparison notebook with performance benchmarks
- `main.py` - Simple Python entry point
- `pyproject.toml` - Project configuration and dependencies
- `requirements.txt` - Auto-generated dependency list (don't edit manually)

## Project Architecture

This is a data analysis and benchmarking project comparing Pandas and Polars libraries. The core structure is:

### Purpose
The project provides comprehensive performance comparisons between Pandas and Polars data manipulation libraries, including:
- API differences and usage patterns
- Performance benchmarks across various operations
- Memory usage analysis
- Lazy vs eager execution comparisons

### Key Components
- **Jupyter Notebook**: Contains all benchmarks, comparisons, and visualizations
- **Sample Data Generation**: Creates 1M+ row datasets for realistic performance testing
- **Benchmark Categories**: Filtering, GroupBy, Joins, Window Functions, String Operations
- **Visualization**: Performance results plotted using matplotlib/seaborn

### Data Analysis Focus Areas
1. **DataFrame Creation and Loading**
2. **Basic Operations** (filtering, selection)
3. **Aggregations** (group by operations)
4. **Join Operations**
5. **Window Functions**
6. **String Manipulations**
7. **Memory Usage Analysis**

### Dependencies
- **Core Libraries**: pandas, polars, numpy
- **Visualization**: matplotlib, seaborn
- **Jupyter Stack**: jupyter, jupyterlab, ipykernel
- **Python Version**: 3.12+ required

The project uses `uv` as the package manager for fast dependency resolution and virtual environment management.