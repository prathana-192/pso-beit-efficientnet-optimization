# Hybrid PSO + BEiT + EfficientNet Optimization

This project integrates Particle Swarm Optimization (PSO) with BEiT (Bidirectional Encoder representation from Image Transformers) and EfficientNet models for image classification.  
It demonstrates how bio-inspired optimization techniques can be used to tune deep learning models for improved performance.

# Dataset
- Designed for image classification tasks (e.g., medical or natural image datasets).  
- Replace dataset path with your own images in the notebook.  

# Workflow
1. **Preprocessing**
   - Load and prepare dataset  
   - Normalize and resize images  

2. **Base Models**
   - BEiT Transformer  
   - EfficientNet  

3. **Optimization**
   - Particle Swarm Optimization (PSO) applied for hyperparameter tuning  

4. **Evaluation**
   - Accuracy, Precision, Recall, F1-Score  
   - Confusion Matrix  

5. **Visualization**
   - Training vs Validation metrics  
   - Optimized parameter comparison  

# Usage
Clone the repository and install dependencies:
```bash
git clone https://github.com/prathana-192/pso-beit-efficientnet-optimization.git
cd pso-beit-efficientnet-optimization
pip install -r requirements.txt

# Output
Model accuracy before and after PSO optimization
