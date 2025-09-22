📰 Topic Modeling on News Articles

📌 Description

This project performs topic modeling on a collection of news articles using Latent Dirichlet Allocation (LDA).
The goal is to automatically discover hidden themes or topics in the text and display the most important keywords for each topic.

We use the BBC News Dataset (available via Hugging Face Datasets), and apply NLP preprocessing, topic extraction, and visualization.

⸻

🚀 Features
 • Load the BBC News Dataset directly (no manual download required).
 • Preprocess text:
 • Tokenization
 • Lowercasing
 • Stopword removal
 • Apply LDA (Latent Dirichlet Allocation) to extract topics.
 • Display most significant words for each topic.
 • Visualize topic distribution using pyLDAvis.
 • (Bonus) Compare LDA vs NMF performance.

⸻

🛠️ Tools & Libraries
 • Python
 • NLTK / spaCy → text preprocessing
 • Gensim → LDA model
 • scikit-learn → NMF model
 • pyLDAvis → interactive visualization

⸻

📂 Dataset
 • BBC News Dataset
 • Automatically loaded from Hugging Face:

from datasets import load_dataset
dataset = load_dataset("ag_news")   # Alternative if BBC not available
Each sample contains:
 • text → the news article
 • label → category of the article

⸻

⚙️ Steps

1. Install and Import Libraries

pip install gensim pyLDAvis nltk datasets scikit-learn
2. Load Dataset

from datasets import load_dataset
dataset = load_dataset("ag_news")
3. Preprocess Text
 • Lowercasing
 • Tokenization
 • Stopword removal

import nltk
nltk.download("stopwords")
nltk.download("punkt")
nltk.download("punkt_tab")
4. Train LDA Model
 • Convert text into Bag-of-Words
 • Apply Latent Dirichlet Allocation (LDA)

5. Display Topics

Show top words for each topic.

6. Visualization

Use pyLDAvis to visualize topic-word distribution.

⸻

📊 Example Output

Top words for 5 topics (example):

Topic 0: economy, market, growth, stock, inflation  
Topic 1: match, team, player, win, league  
Topic 2: government, election, policy, party, minister  
Topic 3: technology, internet, software, data, users  
Topic 4: health, cancer, treatment, study, disease  
🎯 Bonus
 • Compare LDA vs NMF for topic modeling.
 • Generate word clouds for each topic.

⸻

✅ How to Run
 1. Open the notebook in Google Colab.
 2. Run all cells step by step.
 3. Topics and visualizations will be displayed automatically.
