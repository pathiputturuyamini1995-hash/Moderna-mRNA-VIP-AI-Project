Moderna mRNA-VIP

AI-Powered mRNA Vaccine Clinical Safety & Dosage Intelligence Platform

1. Project Overview

Moderna mRNA-VIP is a four-week educational AI engineering project that demonstrates the integration of Machine Learning, Self-Attention, Retrieval-Augmented Generation (RAG), and Large Language Models (LLMs).

The project explores an educational workflow for analyzing sample data, retrieving relevant information from an mRNA safety guideline document, and generating structured educational safety reports.

Project Type: Educational AI Engineering Project

Duration: 4 Weeks

2. Project Objectives

- Build and evaluate Machine Learning models.
- Implement a self-attention mechanism using NumPy.
- Develop a RAG pipeline using safety guideline documents.
- Integrate Google Gemini using LangChain.
- Validate structured reports using Pydantic.
- Create a dashboard combining the main project results.

3. Technologies Used

Technology| Purpose
Python| Main programming language
Pandas and NumPy| Data processing and calculations
Scikit-learn| Machine Learning
Matplotlib| Data visualization
Sentence Transformers| Text embeddings
ChromaDB| Vector database
LangChain| LLM and RAG integration
Pydantic| Structured output validation
Google Gemini| LLM report generation
Jupyter Notebook| Development environment

4. Project Structure

Moderna_mRNA_VIP/
│
├── data/
│   └── mrna_safety_guidelines.txt
│
├── notebooks/
│   ├── 01_data_eda.ipynb
│   ├── 02_model_building.ipynb
│   ├── 03_mrna_self_attention.ipynb
│   ├── 04_rag_retrieval.ipynb
│   ├── 05_llm_report_gen.ipynb
│   ├── 06_dashboard.ipynb
│   │
│   └── outputs/
│       ├── chroma_store/
│       ├── figures/
│       ├── risk_model.joblib
│       ├── scaler.joblib
│       ├── label_encoder.joblib
│       ├── roc_curve.png
│       ├── roc_test_data.joblib
│       ├── latency_results.json
│       ├── clinical_safety_report.json
│       └── clinical_safety_report.md
│
├── outputs/
│
├── src/
│
├── tests/
│
├── README.md
└── requirements.txt

Note: The output paths shown above reflect the notebook outputs used during this project. Some generated files may be present in different output subfolders.

5. Project Implementation

Week 1 – Machine Learning

- Performed exploratory data analysis.
- Checked missing values and duplicate records.
- Applied preprocessing and feature scaling.
- Trained Logistic Regression and Random Forest models.
- Compared accuracy, F1 score, and confusion matrices.
- Selected Logistic Regression based on evaluation results.

Results:

- Logistic Regression Accuracy: 71%
- Logistic Regression F1 Score: 0.70
- ROC-AUC Score: 0.791

Week 2 – Self-Attention

- Implemented self-attention using Python and NumPy.
- Used an illustrative mRNA sequence.
- Calculated attention weights.
- Generated a 15 × 15 attention matrix.
- Visualized the results using an attention heatmap.

Week 3 – Retrieval-Augmented Generation (RAG)

- Loaded the educational mRNA safety guideline document.
- Split the document into text chunks.
- Generated embeddings using Sentence Transformers.
- Stored embeddings in ChromaDB.
- Retrieved relevant guideline passages using similarity search.
- Tested retrieval using different safety-related queries.

Week 4 – LLM Report Generation

- Integrated Google Gemini using LangChain.
- Connected retrieved guideline information to the LLM prompt.
- Defined a structured report using Pydantic.
- Validated the generated report.
- Saved the report in JSON and Markdown formats.

6. Installation and Environment Setup

Prerequisites

- Python
- Anaconda or Miniconda
- Jupyter Notebook or JupyterLab
- Google Gemini API key for LLM report generation

Step 1: Create a Python Environment

conda create -n mrna_rag python=3.11 -y

Step 2: Activate the Environment

conda activate mrna_rag

Step 3: Install Dependencies

After creating the "requirements.txt" file, run:

pip install -r requirements.txt

Step 4: Start JupyterLab

jupyter lab

Open the project notebooks using the "mrna_rag" kernel.

7. Execution Order

Run the notebooks in the following order:

1. "01_data_eda.ipynb" – Data exploration and analysis.
2. "02_model_building.ipynb" – Model training and evaluation.
3. "03_mrna_self_attention.ipynb" – Self-attention implementation.
4. "04_rag_retrieval.ipynb" – Document processing and retrieval.
5. "05_llm_report_gen.ipynb" – LLM report generation and validation.
6. "06_dashboard.ipynb" – Final dashboard generation.

Run the notebooks in sequence to ensure that the required models, vector database, and output files are available.

8. Google Gemini API Configuration

Google Gemini is used for educational report generation.

Configure the API key securely before running the LLM notebook.

Example using Python:

from getpass import getpass
import os

os.environ["GOOGLE_API_KEY"] = getpass(
    "Enter your Gemini API key: "
)

Never hardcode, publish, or commit your API key to GitHub.

9. Generated Outputs

The project generates:

- Trained Machine Learning model files.
- ROC curve visualization.
- Self-attention heatmap.
- ChromaDB vector database.
- Clinical safety report in JSON format.
- Clinical safety report in Markdown format.
- Combined dashboard containing three panels:
  - ROC curve
  - Attention heatmap
  - Latency comparison

10. Evaluation Results

Evaluation Metric| Result
Dataset Records| 500
Training Records| 400
Testing Records| 100
Logistic Regression Accuracy| 0.71
Logistic Regression F1 Score| 0.70
Random Forest Accuracy| 0.64
Random Forest F1 Score| 0.62
ROC-AUC| 0.791
RAG Chunks| 19
ML Prediction Latency| 1.645 ms
RAG Retrieval Latency| 21.377 ms

11. Limitations

- The dataset is limited in size and is used for educational experimentation.
- The self-attention implementation is illustrative and does not establish biological relationships.
- RAG retrieval depends on the quality and coverage of the supplied guideline document.
- LLM-generated reports may contain errors.
- The system is not clinically validated.

12. Future Improvements

- Use larger and more diverse datasets.
- Explore advanced Transformer architectures.
- Expand the RAG knowledge base with verified reference documents.
- Improve LLM output validation and error handling.
- Add further evaluation metrics and dashboard features.

13. Disclaimer

This project is developed strictly for educational and AI engineering purposes. It is not a medical device and does not provide medical advice, clinical decision-making, vaccine eligibility determinations, dosage recommendations, or regulatory guidance.

The sample dataset and guideline document are intended for learning and experimentation only. The generated reports must not be used for real patient assessment or treatment decisions.