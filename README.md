# 🔍 Automatic Named Entity Recognition (NER) in Texts

## 📌 Project Overview
This project focuses on the extraction of structured information from unstructured text using Named Entity Recognition (NER). The model is designed to automatically identify, locate, and classify key entities (such as Persons, Organizations, Locations, etc.).

## 🛠 Tech Stack
* **Language:** Python
* **Deep Learning:** TensorFlow
* **Data Processing:** datasets (Hugging Face)
* **Word Embeddings:** GloVe (Global Vectors for Word Representation)

## 📊 Dataset & Preprocessing
* **Benchmark Dataset:** The model was trained and evaluated on the English version of the **CoNLL-2003** dataset, a globally recognized gold standard for NER tasks.
* **Entities & Tagging:** The dataset natively provides word-level annotations using the **IOB/BIO** (Inside-Outside-Beginning) format across four entity types: `PER` (Person), `ORG` (Organization), `LOC` (Location), and `MISC` (Miscellaneous).
* **Tokenization Strategy:** Since CoNLL-2003 is provided pre-tokenized, aggressive text cleaning was intentionally bypassed to preserve the original syntactic structure, punctuation, and strict label alignment.

## 🧠 Model Architecture
* **Architecture:** custom BiLSTM network.
* **Why this model?** Because it allows the context of each word to be modulated from both the right and the left, LSTM effectively solves the vanishing gradient problem inherent in recurrent neural networks. This enables these models to better capture long-term dependencies in the data.
* **Regularization:** Dropout

## 📈 Evaluation & Results
To provide a transparent view of the model's performance across different entity types, both Macro and Weighted averages were analyzed:

* **Macro Average F1-Score: 0.78** 
  Demonstrates the model's robust ability to identify even the least represented entity classes (such as `MISC`) without being entirely biased toward frequent classes.
* **Weighted Average F1-Score: 0.8**
  Reflects the overall practical performance of the model, accounting for the true distribution of entities in the CoNLL-2003 dataset.

**Detailed Classification Report:**
> **Note:** The screenshot below details the Precision, Recall, and F1-scores for each specific entity type.
![Classification_Report.png](./images/Classification_Report.png)


## ⚙️ How to Run Locally
1. Clone the repository: `git clone https://github.com/gitis-iryna/ner-project.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Run the Jupyter notebook to view the preprocessing steps and model training.

## 📄 Full Academic Report
The complete research methodology (in Ukrainian) are available in the `docs/` directory [here](./docs/Full_Report.pdf).
