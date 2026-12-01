# Data-Driven Framework for Detecting Advertiser Retention Risk

## Project Overview

This project presents a **data-driven analytical framework designed to detect potential advertiser retention risk signals across major digital advertising platforms**.

Digital advertising platforms increasingly operate in **mature digital markets** where user growth slows and long-term revenue depends heavily on maintaining strong relationships with advertisers.

This project analyzes performance and budget stability across three major platforms:

- Google Ads  
- Meta Ads  
- TikTok Ads  

By combining multiple performance indicators, the analysis introduces a **Retention Risk Framework** capable of identifying environments where advertiser confidence may become unstable.

---

## Key Objectives

The project aims to:

- Benchmark advertising performance across platforms  
- Analyze campaign performance stability  
- Examine advertiser budget allocation behavior  
- Develop a retention risk monitoring framework  
- Translate analytical insights into strategic implications

---

## Dataset

The analysis uses a **simulated multi-platform advertising performance dataset sourced from Kaggle**.

Dataset source:  
https://www.kaggle.com/datasets/nudratabbas/global-ads-performance-google-meta-tiktok

The dataset contains campaign-level performance metrics including:

- ROAS (Return on Ad Spend)  
- CTR (Click-Through Rate)  
- CPA (Cost per Acquisition)  
- Advertising Spend  
- Platform  
- Campaign Date  

---

## Analytical Workflow

The analytical process follows a structured workflow:

1. **Platform Performance Benchmarking**  
   Comparison of average ROAS across platforms.

2. **Performance Stability Analysis**  
   Measurement of ROAS volatility to assess campaign performance predictability.

3. **Budget Stability Analysis**  
   Examination of advertising spend volatility to capture advertiser behavior.

4. **Retention Risk Framework**  
   Integration of performance and budget volatility into a two-dimensional risk model.

5. **Retention Risk Prioritization**  
   Development of a composite retention risk score to rank platform risk exposure.

---

## Key Insight

While certain platforms demonstrate strong average advertising performance, **higher volatility in both campaign outcomes and advertiser spending patterns may indicate environments where advertiser retention risk could emerge.**

The framework highlights the importance of **performance predictability and budget stability** in sustaining advertiser confidence.

---

## Tools & Technologies

- Python  
- Google Colab  
- Pandas  
- NumPy  
- Matplotlib  

---

## Decision summary

Review TikTok Ads campaign variability first in this simulated dataset. With 60% weight on normalized ROAS volatility and 40% on spend volatility, scores are TikTok 0.656, Google 0.400 and Meta 0.237. TikTok leads Google by 0.256. At equal weights TikTok still leads (0.570 versus 0.500), and at 70% ROAS weight it leads 0.742 to 0.300. These comparisons use the normalized values saved in the notebook. Examine campaign and industry mix before acting. Validation against subsequent advertiser exits would be needed to estimate churn risk.

[Analysis notebook](TikTok.ipynb)
