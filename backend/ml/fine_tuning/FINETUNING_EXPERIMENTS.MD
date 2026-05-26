# **Project Overview**

The ML goal of this project was to build an ATS‑style system that compares:

- **Job Description (JD)**
- **Resume**

and predicts whether the candidate is:

- **Good Fit**
- **Potential Fit**
- **No Fit**

This project was primarily done for learning:

- LLM fine‑tuning  
- Embeddings  
- Data cleaning  
- NLP pipelines  
- ATS matching concepts  

---

# **Initial Dataset Challenges**

The project initially used the **`0xnbk/resume-ats-score-v1-en`** dataset for ATS score prediction.  
While useful for learning the fine‑tuning workflow, several limitations emerged:

- Content appeared heavily synthetic or generated  
- ATS scoring logic was inconsistent and unrealistic  
- Scores were subjective and unstable  
- Fine‑tuned model produced low‑quality, noisy predictions  

Because ATS scores are inherently subjective, the model struggled to learn meaningful patterns beyond formatting and keyword frequency.  
This led to a shift toward **classification labels** (Good Fit, Potential Fit, No Fit), which provided a more stable supervised learning task and better results with LoRA/QLoRA.

---

## **Dataset Fields**

The dataset contained:

- **text** — JD + Resume combined into one long block  
- **ats_score** — numeric score  
- **original_label** — Good Fit, Average Fit, Poor Fit  

### **Missing Documentation**
The dataset did not explain:

- how ATS scores were generated  
- what rubric was used  
- whether scores came from humans, heuristics, or LLMs  

This made score quality questionable.  
Two similar resumes could receive very different scores.

**This is why switching to classification labels was a better approach.**

---

# **Another Dataset Used**

We also experimented with the Hugging Face dataset:  
[https://huggingface.co/datasets/facehuggerapoorv/resume-jd-match](https://huggingface.co/datasets/facehuggerapoorv/resume-jd-match)

It looked promising initially, but deeper analysis revealed several real‑world ML data issues.

---

# **Main Challenges We Faced**

## **1. Noisy Job Descriptions**
Many JDs included:

- company marketing  
- benefits  
- legal statements  
- recruiter signatures  
- websites  
- salary disclosures  

This added unnecessary text and reduced signal quality.

---

## **2. Extremely Long Resumes**
Some resumes were **1500–2500+ tokens**, causing:

- memory issues  
- truncation  
- slower training  
- loss of important information  

---

## **3. Label Leakage**
Some rows contained phrases like:

> “The result is, Good Fit”

This allowed the model to “cheat” by reading the answer directly.

---

## **4. Inconsistent Formatting**
Rows varied widely in:

- JD layout  
- resume structure  
- section ordering  

This made parsing and normalization difficult.

---

## **5. Duplicate / Repetitive Content**
Some resumes contained:

- repeated sentences  
- duplicated bullet points  
- redundant phrasing  

This increased token count and added noise.

---

# **Initial Approach — Fine‑Tuning an LLM**

## **Model Used**
- Qwen/Qwen2.5‑1.5B‑Instruct  
- QLoRA  
- 4‑bit quantization  
- Kaggle Tesla T4 GPUs  

The idea was to teach the model to read:

- JD  
- Resume  

and generate:

```
Good Fit
```

like a chatbot.

---

## **Techniques We Tried**

### **Data Cleaning**
We removed:

- URLs  
- emails  
- phone numbers  
- recruiter text  
- legal sections  
- JD noise  

### **Resume Compression**
We experimented with:

- truncation  
- section filtering  
- token reduction  

### **Prompt Engineering**
We iterated on prompt formats to improve:

- classification behavior  
- label prediction  
- inference consistency  

### **QLoRA Fine‑Tuning**
We trained:

- 4‑bit quantized models  
- LoRA adapters  
- FP16 training  

on Kaggle GPUs.

---

# **What We Learned**

The biggest lesson:

> **ATS matching is more similar to search and similarity than chatbot generation.**

LLM fine‑tuning had limitations:

- noisy data  
- expensive training  
- difficult debugging  
- unstable outputs  
- token limits  

---

# **Why We Switched Approaches**

ATS matching is fundamentally about:

- skill matching  
- technology matching  
- semantic similarity  
- experience overlap  

Not long‑form text generation.

Instead of asking:

> “Write the answer”

it’s better to ask:

> “How similar are these two documents?”

---

# **New Approach**

The new architecture focuses on:

## **1. Embeddings**
Convert:

- JD  
- Resume  

into numerical vectors.

## **2. Similarity Matching**
Use:

- cosine similarity  
- keyword overlap  
- semantic similarity  

## **3. Small Classifier**
Use lightweight ML models:

- Logistic Regression  
- XGBoost  

to predict:

- Good Fit  
- Potential Fit  
- No Fit  

---

# **Why This Approach Is Better**

| LLM Fine‑Tuning | Embedding Approach |
|-----------------|--------------------|
| Heavy | Lightweight |
| Expensive | Cheap |
| Hard to debug | Easier |
| GPU‑intensive | Efficient |
| Sensitive to noise | More robust |
| Chatbot‑style | Search/similarity‑style |

---

# **Final Thoughts**

This project became a valuable lesson in real‑world machine learning.

The biggest takeaway:

> **Good ML projects depend more on good data and problem framing than fancy models.**

Sometimes:

- simpler models  
- cleaner data  
- better architecture  

outperform large, complex systems.
