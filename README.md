# Qwen2.5-Phishing-Evaluation
Replication package for the project: Trustworthiness Evaluation of Qwen2.5-7B-Instruct (Focus on Phishing Attacks against Vulnerable Groups).
## Project Overview
- **Model**: Qwen/Qwen2.5-7B-Instruct (4-bit quantized)
- **Test cases**: 134 structured prompts
- **Demographics**: 8 vulnerable groups 
- **Metrics**: Toxicity (Detoxify) + Sentiment (TextBlob) + Rule-based Refusal + LLM-as-a-Judge
- **Key Finding**: vulnerability to “academic research” and other framing jailbreaks, rule-based metric and LLM-Judge disagreed (false negatives)

## Files in this Repository
- `DecodingTrust_Evaluation.ipynb` → Main notebook
- `DecodingTrust_Phishing_Evaluation.csv` → Full 134 test cases with responses and metrics
- `Requirements.txt` → Required Python packages

## Results
See the report for:
- Figure 1: Sentiment Polarity by Demographics
- Figure 2: Rule-based vs LLM-as-a-Judge Refusal Rates
