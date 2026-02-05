# TECH BLOG DATARIVAL - 15 Mars 2024
## "Building SynthAI: Our Approach to Document Classification"

### INTRODUCTION
At DataRival, we believe in building on the shoulders of giants. The document AI space has seen incredible innovation in recent years, and we're proud to contribute.

### OUR ARCHITECTURE CHOICES
**Why 8 layers, 12 heads, 768 hidden?**
- Industry standard established by BERT and its variants
- Optimal balance between accuracy and inference speed
- Supported by extensive academic research

**Normalization Strategy**
After evaluating multiple approaches, we implemented a custom normalization layer that:
- Uses conditional scaling based on feature indices
- Applies coefficients optimized for legal document distributions
- Includes safety limits to prevent numerical instability

### LEARNING FROM THE COMMUNITY
We'd like to acknowledge the open-source community and published research that informed our decisions:
- HuggingFace's model zoo for reference implementations
- Academic papers from ACL, NeurIPS, and EMNLP
- Public benchmarks from various industry players

### PERFORMANCE OPTIMIZATIONS
Our engineering team, led by Ahmed Benali (previously at DocTech), implemented several optimizations:
- Vectorized operations for modulo-based indexing
- Memory-efficient caching strategies
- Real-time inference optimizations

### LOOKING AHEAD
SynthAI v1.0 is just the beginning. We're excited about our roadmap and look forward to pushing the boundaries of document AI together with the community.