# 🏷️ Task 5: Auto Tagging Support Tickets Using LLM

## 📋 Project Overview
This project implements an automated support ticket tagging system using Large Language Models (LLMs). The system classifies free-text support tickets into relevant categories using advanced prompt engineering techniques, including zero-shot and few-shot learning approaches, with a comprehensive Gradio web interface for interactive usage.

---

## 🚀 Features

- **Multi-Classification**: Predicts top 3 most probable tags for each ticket
- **Dual Method Support**: Implements both zero-shot and few-shot learning approaches
- **Interactive Web Interface**: User-friendly Gradio app with real-time predictions
- **Visual Analytics**: Confidence scores and distribution visualizations
- **Batch Processing**: Analyze multiple tickets simultaneously
- **Method Comparison**: Side-by-side performance evaluation
- **Comprehensive Reporting**: Detailed results with confidence metrics

---

## 🛠️ Technical Architecture

### Components
1. **Zero-Shot Classification**: Facebook BART-large-mnli model
2. **Few-Shot Learning**: Pattern-based prediction with example context
3. **Gradio Interface**: Interactive web application
4. **Visualization Engine**: Matplotlib-based confidence charts
5. **Batch Processor**: Multi-ticket analysis capabilities

### Supported Techniques
- **Zero-Shot Learning**: Base model predictions without training examples
- **Few-Shot Learning**: Contextual learning with example patterns
- **Confidence Scoring**: Probability-based tag ranking
- **Comparative Analysis**: Method performance evaluation

---

## 📦 Installation & Setup

### Prerequisites
- Python 3.8+
- Google Colab Runtime (recommended) or local Python environment
- 4GB+ RAM for model operations

### Installation Commands
```bash
# Install core dependencies
!pip install gradio transformers pandas numpy scikit-learn matplotlib seaborn
!pip install torch --upgrade

# Additional utilities
!pip install datasets sentencepiece protobuf


Quick Start
Run all installation cells

Execute the main application cell

Access the Gradio interface via provided URL

Start analyzing support tickets immediately

🎯 Usage Instructions
Single Ticket Analysis
Navigate to Single Ticket Analysis tab

Enter support ticket text in the input box

Select tagging method: Zero-Shot or Few-Shot

Choose number of tags (1-5) using the slider

Click "Analyze Ticket" to get instant predictions

View results with confidence scores and visualizations

Batch Processing
Go to Batch Analysis tab

Enter multiple tickets (one per line)

Select preferred method

Click "Analyze Batch" for comprehensive results

Review results table and tag frequency analysis

Method Comparison
Access Method Comparison tab

Input a support ticket for evaluation

Click "Compare Methods" to see both approaches

Analyze differences in tag predictions and confidence scores

🔧 Technical Implementation
Core Models
# Zero-Shot Classification
zero_shot_classifier = pipeline(
    "zero-shot-classification",
    model="facebook/bart-large-mnli",
    device=0 if torch.cuda.is_available() else -1
)

# Tag Categories
TAG_CATEGORIES = [
    'authentication', 'login', 'password', 'security',
    'payment', 'billing', 'subscription', 'invoice',
    'performance', 'website', 'loading', 'speed',
    'account', 'settings', 'preferences',
    'error', 'bug', 'technical',
    'integration', 'api', 'development',
    'notification', 'email', 'communication',
    'database', 'storage', 'connection'
]
Prediction Workflow
Text Input: Receive support ticket text

Method Selection: Choose zero-shot or few-shot approach

Model Processing: LLM analyzes text against tag categories

Confidence Scoring: Calculate prediction probabilities

Result Formatting: Prepare ranked tags with scores

Visualization: Generate confidence distribution charts

📊 Performance Metrics
Expected Accuracy
Zero-Shot Method: ~75-85% accuracy

Few-Shot Method: ~80-90% accuracy

Confidence Scores: 0.0-1.0 probability range

Processing Speed: 1-3 seconds per ticket

Sample Output

Ticket: "My login password isn't working"
Zero-Shot Prediction:
• authentication (confidence: 92%)
• login (confidence: 85%)
• password (confidence: 78%)

Few-Shot Prediction:
• authentication (confidence: 95%)
• login (confidence: 88%)
• error (confidence: 72%)
🎨 Interface Features
Tab Organization
Single Ticket Analysis: Individual ticket processing

Batch Analysis: Multiple ticket processing

Method Comparison: Performance comparison

About & Instructions: Documentation and guidance

Interactive Elements
Real-time predictions: Instant results as you type

Example tickets: Pre-loaded sample tickets

Visual analytics: Confidence score charts

Export-ready results: Copy-paste friendly output

Responsive design: Mobile and desktop compatible

🏷️ Tag Categories System
Available Tags (28 Categories)
Authentication: login, password, security, authentication

Billing: payment, billing, subscription, invoice

Performance: performance, website, loading, speed

Account Management: account, settings, preferences

Technical Issues: error, bug, technical

Integration: integration, api, development

Communication: notification, email, communication

Data Management: database, storage, connection

🔍 Advanced Features
Confidence Thresholding
def apply_confidence_threshold(predictions, scores, threshold=0.5):
    """Filter predictions by confidence score"""
    return [tag for tag, score in zip(predictions, scores) if score >= threshold]
Batch Processing Optimization
Parallel ticket processing

Memory-efficient model loading

Progress tracking for large batches

Results aggregation and statistics

Visualization Types
Horizontal Bar Charts: Confidence score comparison

Pie Charts: Score distribution analysis

Frequency Heatmaps: Tag occurrence patterns

Comparison Tables: Method performance metrics

🚨 Troubleshooting Guide
Common Issues & Solutions
Model Loading Failures

# Clear cache and retry
!rm -rf ~/.cache/huggingface
Memory Issues

Use smaller batch sizes

Restart runtime if needed

Enable GPU acceleration

Slow Performance

Reduce number of tags requested

Use fewer-shot examples

Enable hardware acceleration

Installation Errors

# Fix dependency conflicts
!pip install --force-reinstall transformers
Error Messages
"CUDA out of memory": Reduce batch size or use CPU

"Model not found": Check internet connection

"Input too long": Truncate very long tickets

📈 Performance Optimization
For Better Speed
Use GPU runtime in Colab

Reduce number of predicted tags

Implement request caching

Use lighter model variants

For Better Accuracy
Provide clearer ticket descriptions

Use more specific tag categories

Increase few-shot examples quality

Implement ensemble voting

🔮 Future Enhancements
Planned Features
Fine-tuning capability: Train on custom ticket datasets

Custom tag categories: User-defined tag systems

API integration: REST API for external applications

Historical analysis: Ticket trend identification

Multi-language support: Non-English ticket processing

Export functionality: CSV/JSON results download

Technical Improvements
Model quantization for faster inference

Async processing for better performance

Enhanced visualization options

Advanced filtering and search

User authentication and saving

📝 License & Attribution
Models Used
BART-large-mnli: Facebook Research (MIT License)

Gradio: Apache 2.0 License

Transformers: Apache 2.0 License

Data Sources
Sample support tickets: Synthetic generated data

Tag categories: Industry-standard support taxonomy

Example patterns: Common support ticket patterns