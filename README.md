# Research Project: Vision Language Model Benchmarking

## Overview
This research project evaluates and benchmarks multiple Vision Language Models (VLMs) on both synthetic and real-world data. The project compares the performance of four leading models: Llama, Phi-3.5, Qwen, and Gemini.



### Models Evaluated
- **Llama** - Meta's vision language model
- **Phi-3.5** - Microsoft's vision language model
- **Qwen** - Alibaba's vision language model
- **Gemini** - Google's vision language model

### Data Types

#### Synthetic Data
Located in `Synthetic data/` directory with three complexity levels and three layout variations:
- **Complexity Levels**: Low, Medium, High
- **Layout Types**: 
  - Grid
  - Jittered
  - Whitespace

Total: 9 synthetic data categories

#### Real Data
Located in `Real data/` directory containing real-world test images.

## Scripts and Notebooks

### Model Testing Scripts

#### Synthetic Data Processing
- `llama-script-with-gen-images.ipynb` - Llama model testing on synthetic data
- `phi-3-5-script-with-gen-images.ipynb` - Phi-3.5 model testing on synthetic data
- `qwen-sript-with-gen-images.ipynb` - Qwen model testing on synthetic data
- `gemini-script-with-gen-images.ipynb` - Gemini model testing on synthetic data

#### Real Data Processing
- `llama-script-with-real-images.ipynb` - Llama model testing on real data
- `phi-3-5-script-with-real-images.ipynb` - Phi-3.5 model testing on real data
- `qwen-sript-with-real-images.ipynb` - Qwen model testing on real data
- `gemini-script-with-real-images.ipynb` - Gemini model testing on real data

### Analysis Scripts
- `metric-calculation-synthetic.py` - Calculates performance metrics for synthetic data results
- `metric-calculation-real.py` - Calculates performance metrics for real data results
- `graph-mean-latency-synthetic.py` - Generates latency visualization for synthetic data
- `graph-ter-anls-synthetic.py` - Generates TER and ANLS metric visualizations

## Results Organization

### Synthetic Results
Located in `Synthetic results/` directory:
- `gemini results - edited/` - Gemini model outputs (edited)
- `llama_results/` - Llama model outputs
- `phi_results/` - Phi-3.5 model outputs
- `qwen_results/` - Qwen model outputs

### Real Results
Located in `Real results/` directory:
- `gemini - edited/` - Gemini model outputs (20 images)
- `llama/` - Llama model outputs (20 images)
- `phi/` - Phi-3.5 model outputs (20 images)
- `qwen/` - Qwen model outputs (20 images)

Each subfolder contains JSON files (`image_1.json` through `image_20.json`) with model predictions and metadata.

## Benchmark Results

### CSV Files
- `benchmark_results_llama-synthetic.csv` - Llama performance metrics
- `benchmark_results_phi-synthetic.csv` - Phi-3.5 performance metrics
- `benchmark_results_qwen-synthetic.csv` - Qwen performance metrics
- `llama.csv` - Benchmark Llama on real data
- `phi.csv` - Benchmark Phi on real data
- `qwen.csv` - Benchmark Qwen on real data

## Metrics Evaluated

Based on the script names and typical VLM benchmarking:
- **Latency** - Response time for model inference
- **TER (Translation Edit Rate)** - Text accuracy metric
- **ANLS (Average Normalized Levenshtein Similarity)** - Text similarity metric

## Getting Started

### Prerequisites
- Python 3.x
- Jupyter Notebook
- Required Python packages (install as needed):
  - Model-specific libraries (transformers, etc.)
  - Data processing libraries (pandas, numpy)
  - Visualization libraries (matplotlib, seaborn)

### Running the Experiments

1. **For Synthetic Data:**
   - Open the relevant model notebook (`*-with-gen-images.ipynb`)
   - Run all cells to process synthetic data
   - Results will be saved to `Synthetic results/[model_name]/`

2. **For Real Data:**
   - Open the relevant model notebook (`*-with-real-images.ipynb`)
   - Run all cells to process real images
   - Results will be saved to `Real results/[model_name]/`

3. **Calculate Metrics:**
   ```bash
   python metric-calculation-synthetic.py  # For synthetic data
   python metric-calculation-real.py       # For real data
   ```

4. **Generate Visualizations:**
   ```bash
   python graph-mean-latency-synthetic.py  # Latency graphs
   python graph-ter-anls-synthetic.py      # TER and ANLS graphs
   ```

## Performance Metrics Files
- `Real results/llama/latency_report.txt` - Llama latency statistics
- `Real results/phi/performance_metrics.txt` - Phi performance statistics

## Notes
- Gemini results include an "edited" version for both synthetic and real data
- Each real data test includes 20 images
- Synthetic data tests cover 9 different complexity/layout combinations
- Results are stored in JSON format for easy analysis


