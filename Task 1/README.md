# 📰 Task 1: News Headline Classification

This project fine-tunes a **BERT-based model** on the **AG News dataset** to classify news headlines into four categories: **World, Sports, Business, and Sci/Tech**.  
It also includes an interactive **Gradio web app** for real-time predictions.

---

## 📂 Dataset

- **Source**: [AG News Dataset](https://huggingface.co/datasets/ag_news)  
- **Classes**:
  - `0` → World  
  - `1` → Sports  
  - `2` → Business  
  - `3` → Sci/Tech  

---

## ⚙️ Project Pipeline

1. **Install Dependencies**  
   Install Hugging Face Transformers, Datasets, and Gradio.

2. **Data Preparation**  
   - Load AG News dataset.  
   - Split into train, validation, and test sets.  
   - Tokenize the headlines.  

3. **Model Setup**  
   - Use `bert-base-uncased` as the backbone model.  
   - Add a classification head with 4 output labels.  

4. **Training**  
   - Train with Hugging Face `Trainer`.  
   - Evaluate with **Accuracy** and **F1-score**.  

5. **Evaluation**  
   - Generate confusion matrix and classification report.  
   - Test on unseen headlines.  

6. **Deployment**  
   - Save fine-tuned model & tokenizer.  
   - Deploy using **Gradio** for interactive inference.  

---

## 🚀 How to Run

### 1️⃣ Clone the Repository
```bash
git clone <your-repo-link>
cd news-headline-classification


2️⃣ Install Dependencies
pip install -r requirements.txt
3️⃣ Train the Model



Run the Jupyter/Colab notebook step by step:

jupyter notebook Task1_News_Classification.ipynb



4️⃣ Launch Gradio App
After training, run:

python app.py
Then open the link shown in terminal to access the web app.

🖥️ Gradio App
The Gradio interface accepts a news headline and predicts its category along with probabilities.



Example Input:

"Apple unveils iPhone 16 with AI-powered features."

Output:

Label: 3 (Sci/Tech)
Probabilities: [World: 0.02, Sports: 0.01, Business: 0.15, Sci/Tech: 0.82]
📊 Results
Model: BERT (fine-tuned on AG News)

Accuracy: ~94% on test set

F1-score: ~94%

Confusion Matrix: Shows balanced classification across all 4 classes.

📁 Project Structure

📦 news-headline-classification
├── 📄 Task1_News_Classification.ipynb   # Main notebook         
├── 📄 README.md                         # Project documentation


🔮 Future Enhancements
Add support for multilingual news classification.

Experiment with distilBERT / RoBERTa for speed vs. accuracy.

Deploy app on Hugging Face Spaces for public access.