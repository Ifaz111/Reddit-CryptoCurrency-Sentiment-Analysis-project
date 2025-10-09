# 🪙 Reddit Sentiment Analysis on XRP

## 📘 Introduction
With the rapid advancement of technology, cryptocurrencies have gained widespread popularity. Many individuals view them as valuable digital assets, while others see them as speculative tools to generate quick profits. Despite growing interest, the actual purpose and utility of cryptocurrencies remain unclear to much of the public.

In this project, we examine **XRP**, a cryptocurrency developed by **Ripple Labs**, and its discussions on **Reddit’s r/cryptocurrency** subreddit. XRP has been the subject of intense debate, particularly due to its **legal battles with the U.S. Securities and Exchange Commission (SEC)**, sparking conversations about its future role in the financial system.  

We analyze **one year of Reddit data** from the subreddit to track **sentiment** and identify **key topics** associated with XRP. Using sentiment analysis tools like **VADER** and topic modeling techniques such as **LDA**, we categorize posts as *positive*, *negative*, or *neutral* while uncovering trending concepts discussed by the community.  

This analysis helps understand the **long-term perceptions of XRP**, reflecting both optimism and skepticism among Reddit users.

---

## 🧠 Data Collection
The data collection for this project was conducted using various Python libraries and tools:

- **Yahoo Finance (`yfinance`)** – to track the real-time price of XRP.
- **Reddit API (`praw`)** – to collect posts and comments from the r/cryptocurrency subreddit.
- **Pandas** – to store and process data.
- **Matplotlib** – for data visualization.
- **Datetime** – for handling timestamps.

A total of **~9400 data points** (posts + comments) were collected and stored into two separate DataFrames.

We visualized:
- The number of posts per month (over one year).
- The price of XRP over time.

📈 **Observation:**
- A steady increase in posts began around **2024-09**, rising from <10 to ~20 posts/month.
- A major **price increase (~200%)** occurred between **2024-11 and 2025-01**, peaking at **US$3.3**.
- Interestingly, the number of posts peaked **before** the price did — suggesting a potential predictive relationship between discussion volume and price trends.

---

## 🧹 Data Pre-processing and Exploration
Before performing sentiment and topic analysis, the raw text data was cleaned and normalized to ensure accuracy.

### 🔧 Preprocessing Steps
A **custom cleaning function** was defined to perform the following operations:

1. **Lowercasing** – Convert all text to lowercase.
2. **Regex Cleaning** – Remove:
   - URLs (`https://...`, `www...`)
   - Mentions (`@username`)
   - Hashtags (`#XRP`)
   - Digits and special characters (`1234`, `$%##`)
   - Extra whitespace
3. **Tokenization** – Using `TweetTokenizer` from NLTK to handle social media text.
4. **Lemmatization** – With `WordNetLemmatizer` to reduce words to their base form.
5. **Stopword Removal** – Remove common words like *the, is, and* etc. using NLTK’s stopword list.

We also checked for **duplicate posts**, discovering one user who had posted the **same message 21 times**, which could bias the topic modeling results. These duplicates were removed to ensure fair representation.

### 📊 Token Statistics
- **Total Tokens:** 132,252  
- **Unique Words:** ~11,200  

A word frequency graph of the top 50 words showed:
- Most frequent word: `xrp` (~2500 times)
- Other notable terms: `buy`, `sell`, `trump`, `run`

The histogram comparing **“buy” vs “sell”** revealed that *buy* appeared **~300 times more often**, hinting at a slightly bullish sentiment.

---

## 🤖 Analysis Models

### 🧮 1. Count-Based Sentiment Approach
This simple method relies on a **custom sentiment dictionary** of predefined positive and negative words.  
Each token is scored:
- **Positive** → +1  
- **Negative** → -1  
- **Neutral** → 0  

**Final Sentiment Score = (#Positive - #Negative)**

**Classification:**
- `> 0` → Positive  
- `< 0` → Negative  
- `= 0` → Neutral  

**Advantages:**
- Simple to implement  
- Computationally efficient  

**Limitations:**
- Ignores sarcasm/context  
- Binary classification (no degree of emotion)

---

### 🧭 2. VADER Sentiment Analysis
VADER is a **rule-based** sentiment tool optimized for **social media** text. It assigns each post a **compound score** in the range:
- **-1 → most negative**
- **+1 → most positive**

**Advantages:**
- Handles slang, punctuation, and emojis  
- Designed for short texts  

**Limitations:**
- Can miss contextual nuance or crypto-specific language

---

## 📈 Sentiment Analysis Results

### Count-Based Results:
- **Combined Sentiment (Post + Comments)** → generally **positive**
- **Comment Sentiment (only comments)** → more **negative**

🧩 Interpretation:
> Posts were optimistic, but the comments showed skepticism, indicating that while authors were hopeful, the community response remained cautious.

---

### VADER-Based Results:
VADER produced **fewer negative scores** than the count-based approach, showing a more balanced or slightly positive sentiment due to its contextual sensitivity.

🧠 Insight:
> Some posts containing negative keywords weren’t truly negative in meaning — something VADER captured better than the count model.

---

### 📊 Temporal Sentiment Trend
Most **positive sentiment scores** occurred between **2024-11 and 2025-01**, aligning with the **price surge** — suggesting that community optimism coincided with market performance.

---

## 🗂️ Topic Modeling (LDA)
We applied **Latent Dirichlet Allocation (LDA)** to uncover dominant discussion topics over time.  
This helps link **themes** with **sentiment trends** and **price movements**.

### 🧾 Summary of Topics Over Time
| Period | Key Words | Interpretation |
|--------|------------|----------------|
| **Month 1–3** | `court`, `sue`, `discount`, `buying`, `sold`, `lost` | Market uncertainty and negativity over legal issues |
| **Month 4** | `scheme`, `ponzi` | High distrust, bearish tone |
| **Month 5–7** | *No clear trend* | Transitional phase |
| **Month 8–13** | `profit`, `buy`, `bull` | Renewed optimism and positive sentiment |

---

## 🧩 Analysis Conclusion
This study presents a **comprehensive sentiment and topic analysis** of XRP discussions on Reddit over one year.  

Key findings:
- Sentiment fluctuated with major **price movements**.
- Reddit engagement increased before major **price spikes**.
- Despite fluctuations, the **overall sentiment** remained **positive**.
- External market factors played a larger role in price changes than Reddit sentiment alone.

📘 **Conclusion:**
> While Reddit discussions reflected optimism and skepticism toward XRP, they did not reliably predict price movements. However, they do provide valuable insight into investor mood and community perception of the token’s future.

---

## 📚 References
1. Jianfeng Si, Arjun Mukherjee, Bing Liu, Qing Li, Huayi Li, and Xiaotie Deng. (2013). *Exploiting Topic-Based Twitter Sentiment for Stock Prediction.*  
   Proceedings of the 51st Annual Meeting of the Association for Computational Linguistics (Volume 2: Short Papers), Sofia, Bulgaria.

2. Farkhod, A., Abdusalomov, A., Makhmudov, F., & Cho, Y. I. (2021). *LDA-Based Topic Modeling Sentiment Analysis Using Topic/Document/Sentence (TDS) Model.* Applied Sciences, 11(23), 11091.  
   [https://doi.org/10.3390/app112311091](https://doi.org/10.3390/app112311091)

3. Yahoo Finance API  
   [https://python-yahoofinance.readthedocs.io/en/latest/api.html](https://python-yahoofinance.readthedocs.io/en/latest/api.html)

---

## 🧰 Technologies Used
- Python  
- Pandas  
- Matplotlib  
- NLTK  
- PRAW (Reddit API)  
- yFinance  
- VADER Sentiment Analyzer  
- Gensim (for LDA Topic Modeling)

---

## 📅 Duration
**Data Range:** 2024-01 → 2025-01  
**Total Data Points:** ~9400 (Posts + Comments)

---

## 🧑‍💻 Author
**Ifaz Ahmer**  
Data Science Student, RMIT University  
📍 Melbourne, Australia  
