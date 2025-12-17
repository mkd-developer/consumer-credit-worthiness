# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Jupyter notebook-based data analysis project for analyzing consumer credit worthiness. The project uses the standard Python data science stack (NumPy, Pandas, Matplotlib) for exploratory data analysis, visualization, and predictive modeling.

## Development Commands

### Environment Setup
```bash
# Create and activate virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Running the Analysis
```bash
# Launch Jupyter Notebook interface
jupyter notebook

# Alternatively, launch Jupyter Lab
jupyter lab
```

The main analysis notebook is located at [notebooks/analysis.ipynb](notebooks/analysis.ipynb).

### Managing Dependencies
```bash
# Add new dependencies to requirements.txt
pip freeze > requirements.txt

# Or manually edit requirements.txt with version constraints
```

## Architecture

### Notebook Structure
The primary analysis workflow in [notebooks/analysis.ipynb](notebooks/analysis.ipynb) follows this structure:
1. **Setup** - Library imports and configuration (pandas display options, matplotlib settings)
2. **Data Loading** - Reading credit data from CSV or other sources
3. **Exploratory Data Analysis** - Statistical summaries, missing value analysis
4. **Visualization** - Credit score distributions and relationship plots
5. **Analysis & Modeling** - Predictive modeling and feature engineering
6. **Conclusions** - Summary of findings and recommendations

### Data Science Workflow
This is an exploratory analysis project, not a production application. The workflow is:
- Iterate in Jupyter notebooks
- No automated tests or linting (typical for exploratory data science)
- Results are documented inline with markdown cells and visualizations
- Models and analysis artifacts are typically saved as .pkl files (excluded from git)

### File Organization
- `/notebooks/` - All Jupyter notebooks for analysis
- `/requirements.txt` - Python package dependencies with version constraints
- No separate source code modules or packages (analysis code lives in notebooks)

## Key Considerations

- Always activate the virtual environment before working with the project
- Jupyter checkpoint files (`.ipynb_checkpoints/`) are git-ignored
- Model files (`.pkl`, `.h5`, `.ckpt`) are git-ignored to avoid committing large binary files
- When adding new Python packages, update `requirements.txt` with version constraints for reproducibility
