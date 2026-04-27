# Natural Language Processing of Financial Disclosures

## Project Description

Natural Language Processing of Financial Disclosures (NLP) is a research-focused NLP pipeline designed to automate the analysis of SEC financial filings such as 10-K and 8-K reports. The program enables researchers to generate structured output that identifies key topics in large volumes of financial disclosures. It is built to run locally in Jupyter environments and is optimized for batch processing at scale, producing CSV outputs that map each filing to extracted topics.

## Key Features

1. Data Acquisition
   - Pulls SEC filings via WRDS (Wharton Research Data Services)

2. Robust Text Preprocessing
   - Removes boilerplate and noisy sections
   - Chunks long filings into manageable inputs

3. Topic Modeling with BERTopic
   - Uses embedding-based clustering to extract meaningful topics
   - Outputs topic IDs and associated keywords for each document

4. Gemini Integration
   - Improves interpretability of model outputs
   - Translates non-English filings

5. Structured Data Export
   - Outputs results as clean CSV files

6. Scalable Batch Processing
   - Designed for large datasets


---
<br />


# How to Run the Project

This repository contains the initial **text scraping pipeline** for our *Natural Language Processing of Financial Disclosures* project.  
The scraper reads a local `.txt` file (e.g., SEC 8-K filing) and extracts all text content for topic analysis.


## 1. Getting Started
Clone the repository:
```bash
git clone https://github.com/rrithik/Natural-Language-Processing-of-Financial-Disclosures.git
```
```bash
cd Natural-Language-Processing-of-Financial-Disclosures`
```
---
<br />

## 2. Create a Virtual Environment (Optional but Recommended)

Creating a virtual environment keeps the project dependencies isolated from your system Python.

### Mac / Linux

```bash
python3 -m venv venv
```
```bash
source venv/bin/activate
```

### Windows

```bash
python -m venv venv
```
```bash
venv\Scripts\activate
```

### Deactivate the Environment

```bash
deactivate
```

---
<br />

## 3. Install Dependencies

### Required API
```bash
pip install bertopic spacy beautifulsoup4 google-generativeai
```

### Install spaCy Language Model

```bash
python -m spacy download en_core_web_sm
```

---
<br />


# 🧠 How to Get Clean Filings from WRDS Jupyter Lab
This section explains how to extract and download cleaned SEC filings using the WRDS Jupyter environment.

WRDS Jupyter Lab: https://wrds-jupyter.wharton.upenn.edu/

Copy the notebook `wrds_get_clean.ipynb` located in the `/wrds` folder to your WRDS Jupyter Lab home directory.


### ⚠️ Requirement
 - This pipeline ONLY runs on WRDS Jupyter (not local).
 - You will need a WRDS account to log in.

---

## Input

Prepare a CSV file:

fname_list.csv

Must contain **ONE of the following columns**:

- `path` → SEC public file path (recommended)  
- `fname` → SEC file name (alternative)


See example CSV in the `/data` folder of this repository.

---

## Setup

Create your scratch folder:

```bash
mkdir /scratch/oregonstate/<your_folder>
```

Update the output path in code:
/scratch/oregonstate/kuohsu
→ /scratch/oregonstate/<your_folder>

---

## Run

Click the ▶ Run button at the top of the WRDS Jupyter notebook  

---

## Output
You can find the output folder in this path:
```bash
cd /scratch/oregonstate/<your_folder>/filings_text/
```

- Clean `.txt` only  
- Keeps main filing + EX-10, EX-99  
- Removes HTML / XBRL / junk  

---

## Download

```bash
~/filings_text.zip
```

Download via:
- your home directory


---

## Notes

- `/scratch` files expire (~1 week)  
- Download ASAP
- Download time depends on file size and server performance
- If split ZIP appears (`.z01`, `.z02`...), download ALL parts and extract directly in WinRAR.

---

# 🧠 Topic Modeling with BERTopic

This project uses **BERTopic**, a modern topic modeling technique, to discover patterns and themes within financial text data.

Instead of manually reviewing thousands of filings, the model groups documents into meaningful topics based on language patterns. This enables users to quickly identify trends, risks, and key areas of discussion across a large dataset.

### 🔍 What It Does
- Processes **30,000+ financial filings**
- Identifies key topics across documents
- Extracts representative keywords for each topic
- Maps each document to its most relevant topic

### 📊 Why It Matters
Financial disclosures are complex and time-consuming to analyze. This system:
- Helps analysts quickly understand large datasets  
- Identifies recurring financial themes  
- Reduces manual effort and improves efficiency  

---
### 🛠️ Running the BERTopic Pipeline

After downloading the required files, place them in a folder located within the main project directory.

Navigate to the `sec_bertopic_pipeline.ipynb` pipeline folder and open the Jupyter Notebook.

Before running the notebook, update the following paths:

- Input path for reading the downloaded files  
- Output path for storing cleaned files  
- Output path for saving the final CSV files  

Once all paths are correctly set, click **Run All** in the Jupyter Notebook. The pipeline will process the data, run BERTopic, and generate the output files.

### ⚠️ Important Note
This pipeline is designed for large-scale financial filings. Ensure that a sufficient number of files are provided before running the notebook. Running the pipeline with too few filings may result in errors.

## 📸 Example Output
<div align="center">
<img width="912" height="97.5" alt="Screenshot 2026-04-26 at 4 10 07 PM" src="https://github.com/user-attachments/assets/f74dacee-1183-4c65-96ba-3b589c19db45" />
 
*Figure 1: Topics identified from financial disclosure documents using BERTopic.*
<img width="611" height="335" alt="Screenshot 2026-04-26 at 4 09 26 PM" src="https://github.com/user-attachments/assets/a15f7397-855c-4939-8b72-5d199ebd6d91" />
*Figure 2: Each document mapped to its corresponding topic and relevance score.*
</div>

---

# 🤖 Gemini AI Summarization of BERTopic Outputs

After BERTopic assigns topics and keywords to each filing, the results are passed through the **Gemini AI API** to generate readable summaries of each identified topic cluster.

This step bridges the gap between raw model output (topic IDs and keyword lists) and actionable financial insight — turning clusters into descriptions that anyone analyizing it can more easily interpret.

### 🔍 What It Does
- Recieves the BERTopic output for the given dataset (iterating through a file containing all of the outputs)
- Returns a concise natural language summary for each topic
- Appends summaries to the final CSV output alongside topic IDs and scores

### 📊 Why It Matters
BERTopic keywords alone (such as *"revenue, quarter, growth, guidance"*) require domain expertise to interpret at scale. The Gemini summarization:
- Converts keyword clusters into readable topic labels
- Enables stakeholders to understand model outputs
- Supports translation of non-English filings into English summaries

---

### 🛠️ Setup

Install the required package if not already installed:

```bash
pip install google-generativeai
```

Add your Gemini API key as a local environment variable before running the notebook.
Example video: https://www.youtube.com/watch?v=Z2k7ZBMZT3Y 

---

### ▶️ Running Summarization

Gemini summarization runs automatically as the final stage of `sec_bertopic_pipeline.ipynb` after BERTopic completes.

It can also be run by itself by only running the seciton that it is in.

Before running, confirm the following in the notebook:

- Your environment variable name is correct so that the Gemini API key can be accessed
- The BERTopic output folder/CSV path is correctly set as the summarization input

Once paths are set, click **Run All** — summarization will execute after topic modeling finishes.

---

### ⚠️ Important Notes
- Requires a valid **Google Gemini API key** (obtainable at [aistudio.google.com](https://aistudio.google.com))
- API usage is subject to **rate limits** — large batches may require throttling between requests

---

# 🌐 DeepL Translation (Optional)

For working with non-English filings, this pipeline includes optional integration with the **DeepL API** to translate raw filing text before it is passed into BERTopic or Gemini summarization.

DeepL provides a dedicated, accurate translation step for when more precise or auditable translations are required upstream in the pipeline.

### 🔍 What It Does
- Translates filing text to English using the DeepL API
- Translated text can be passed into BERTopic and Gemini
- Preserves original text alongside translated output in the final CSV

### 📊 Why It Matters
Financial disclosures from non-US registrants are frequently filed in languages other than English. DeepL translation:
- Ensures non-English filings are accurately represented in topic modeling
- Improves clustering quality by standardizing all input to English
- Gives stakeholders a transparent, auditable translation step separate from AI summarization

---

### 🛠️ Setup

Install the required package if not already installed:

```bash
pip install deepl
```

Add your DeepL API key as a local environment variable before running.
Example video: https://www.youtube.com/watch?v=Z2k7ZBMZT3Y 

---

### ▶️ Running Translation

DeepL translation is **disabled by default**. To enable it, set the following flag near the top of `sec_bertopic_pipeline.ipynb`:

```python
USE_DEEPL_TRANSLATION = True
```

When enabled, translation will run automatically before topic modeling begins. All filing text will be translated to English prior to being passed into BERTopic or Gemini.

---

### ⚠️ Important Notes
- Requires a valid **DeepL API key** (obtainable at [deepl.com/pro-api](https://www.deepl.com/pro-api))
- DeepL offers a **free tier** with a 500,000 character/month limit — sufficient for moderate batch sizes
- For large datasets, monitor usage carefully to avoid exceeding plan limits
- If DeepL is disabled, non-English filings will fall back to Gemini's built-in translation during summarization

## Team Roster & Contacts
If you have any questions, please feel free to contact us at any of the emails below.

Rithik Reddy – Admin (full access) nibbarar@oregonstate.edu

Norman O’Brien – Collaborator (Read, Write) obrienno@oregonstate.edu 

Hsun-Yu Kuo – Collaborator (Read, Write) kuohsu@oregonstate.edu

Trinity Paulson – Collaborator (Read, Write) paulsotr@oregonstate.edu

Terrence Blackburne – Project Partner (Read, view-only)


## Branching flow:
feature/* → PR → ≥ 1 review → merge







