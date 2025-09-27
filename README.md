# Create README file
echo "# Deep Learning Assignment 1: Multi-task Facial Expression Recognition

## Author
Ammar Yousuf (21i-2662)  
NUCES FAST Islamabad

## Project Overview
Multi-task deep learning model for facial expression recognition that simultaneously:
- Classifies expressions into 8 categories
- Predicts continuous valence values  
- Predicts continuous arousal values

## Models Implemented
- ResNet50 with transfer learning
- EfficientNetB0 (with compatibility fixes)

## Results
- ResNet50: 45.6% validation accuracy
- EfficientNetB0: 18.3% validation accuracy (random initialization due to weight loading issues)

## Files
- \`src/21i-2662_AmmarYousuf_A1-CS452.ipynb\`: Main notebook with implementation
- \`docs/21i-2662_AmmarYousuf_A1-CS452.pdf\`: Assignment report
- \`dl_assignment1_results/\`: Trained models and evaluation results" > README.md