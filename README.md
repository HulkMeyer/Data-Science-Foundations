# 📊 Data Science Foundations Toolkit
**An Educational Portfolio of Automated Pipelines, GPU Optimization, and Stochastic Modeling**

## 📖 Overview
This repository serves as a comprehensive technical sandbox documenting the foundational skills of a modern Data Scientist. It tracks the journey from **raw data acquisition** (NFL/CBB scraping) to **hardware optimization** (CUDA/PyTorch) and finally to **complex simulation** (Monte Carlo).

---

## 🛠️ Key Technical Pillars

### 1. Automated ETL & Web Scraping
* **Dynamic Scrapers:** Using **Selenium** to navigate JavaScript-rendered sports statistics.
* **Static Parsing:** Leveraging **BeautifulSoup** for high-speed extraction of historical NFL data.
* **Data Synthesis:** Merging 200+ disparate CSV sources into normalized datasets ready for modeling.



### 2. The Tournament Simulation Series
A 4-tier learning path demonstrating how to scale algorithm performance:
* **Logic:** Basic Python single-elimination tournament flow.
* **Visualization:** Rendering hierarchical tournament trees using **NetworkX**.
* **HPC Scaling:** Porting simulation logic to **PyTorch Tensors** for GPU-accelerated execution.
* **Monte Carlo:** Running 100,000 parallel simulations to calculate probabilistic championship odds.



### 3. Hardware & Environment Engineering
* **CUDA Optimization:** Benchmarking matrix multiplication on local **RTX 3080 Ti** vs. CPU.
* **Troubleshooting:** Specialized documentation for managing version conflicts between PyTorch, Anaconda, and CUDA 12.x.



---

## 🚀 Environment Setup

### Installation
```bash
# Clone the repository
git clone [https://github.com/HulkMeyer/Data-Science-Foundations.git](https://github.com/HulkMeyer/Data-Science-Foundations.git)

# Install requirements
pip install torch torchvision torchaudio selenium beautifulsoup4 pandas networkx rapidfuzz

