# FUTURE_DS_03 — College Event Feedback Analysis

## 📘 Project Overview
This project is completed as part of my **Data Science & Analytics Internship** at **Future Interns**.  
The objective is to analyze real student feedback collected from college events and extract meaningful insights using Natural Language Processing and data visualization techniques.

We focused on understanding:
- How satisfied students were overall
- What they appreciated most
- What improvements they expect in the future

---

## 🎯 Objectives
- Convert textual feedback into measurable sentiment
- Detect Positive, Neutral, Negative opinions
- Analyze ratings and key event performance metrics
- Visualize patterns using graphs and word clouds
- Provide recommendations to improve future events

---

## 🧰 Tools & Technologies
| Category | Tools Used |
|---------|------------|
| Programming | Python (Google Colab) |
| NLP | TextBlob, VADER, WordCloud |
| Visualization | Matplotlib, Seaborn |
| Data Wrangling | Pandas, NumPy |
| Documentation | GitHub, PDF |

---

## 🔍 Workflow
1. Loaded feedback dataset into pandas
2. Removed duplicates and cleaned text data
3. Processed timestamps and ratings if available
4. Performed sentiment classification using **TextBlob + VADER**
5. Generated visualizations for better understanding of trends
6. Extracted positive and negative keywords
7. Exported final results and report for submission

---

## 📈 Key Insights
- Majority of feedback was **positive**, showing enjoyable event experiences
- Students appreciated:
  - Good event content and speaker delivery
  - Friendly coordination by organizers
- Improvements needed on:
  - Timing and crowd handling
  - Seating capacity and refreshments

These learnings help institutions improve future event planning.

---

## 📊 Visual Outputs
This project contains following visualization results:

| Chart | Purpose |
|------|---------|
| Sentiment Pie Chart | Overall opinion check |
| Sentiment Count Bar Graph | Frequency of emotions |
| Word Clouds | Common positive vs negative themes |
| Ratings Distribution | Satisfaction score analysis |
| Event-wise Sentiment | Comparing different events |

Full chart output combined into:  
`visuals/event_feedback_analysis.png`

---

## 📂 Repository Structure
```text
FUTURE_DS_03/
│
├── data/
│   └── finalDataset0.2.xlsx               # Raw dataset
│
├── notebooks/
│   └── event_feedback_analysis.ipynb      # Full project code
│
├── visuals/
│   └── event_feedback_analysis.png        # All plots together
│
├── report/
│   └── Task3_Feedback_Analysis.pdf        # Final project report
│
└── README.md
```

🧩 Skills Gained

✔ Data Cleaning & Preprocessing
✔ NLP & Sentiment Analysis
✔ Data Visualization
✔ Report Writing & Documentation
✔ Real-world Survey Analytics

📌 Internship Details

Organization: Future Interns
Track Code: DS
Task: 3 – Feedback Analysis Submission
Status: Completed

