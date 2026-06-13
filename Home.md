
![Xtock-Xignal](https://github.com/user-attachments/assets/0d3376c2-6853-46ef-8532-2bb53fd03804)

## Xtock-Xignal Implementation

### Frontend

* **User-Friendly Interface (React)**  
  The frontend helps users move naturally through news browsing, stock search, portfolio checking, and simulated trading without feeling overwhelmed by financial information.

* **Real-Time Stock Charts (Recharts)**  
  Stock price changes and investment results are shown through charts so users can understand market movement visually instead of reading only numbers.

### Backend

* **News Delivery and Classification Result API (FastAPI, MongoDB)**  
  FastAPI does not directly make the AI model itself faster; instead, it works as the server layer that quickly connects the model's classification results with the web service. Classified articles are stored in MongoDB and served from the database, allowing users to see processed news without waiting for every article to be analyzed again.

* **Financial News Filtering and Term Explanation Support (Gemini API)**  
  The backend filters news articles related to the stock market and stores stock-domain terms found inside those articles in advance. When a user hovers over a highlighted term, the service can provide an easy explanation with help from the Gemini API.

### AI

* **News Industry Classification Model (BAAI/IndustryCorpus2_Classifier)**  
  This model reads article text and classifies which industry category the news belongs to. Since it is trained around 31 industry labels, users can explore news by meaningful groups such as finance, energy, technology, or automobiles instead of reading an unorganized news list.

* **Article Understanding Assistant (Gemini API)**  
  Gemini API helps explain difficult financial expressions, English phrases, and technical terms in a beginner-friendly way. Its role is not just translation, but helping users understand why a term matters in the article and investment context.

### Data Pipeline

* **Article Filtering and Stock-Domain Term Storage**  
  The data pipeline filters externally collected articles and keeps only the ones related to the stock market. It also detects and stores financial or investment terms that may be difficult for beginners, so explanations can be shown immediately while users read the article.

* **Industry Class Classification for Filtered Articles**  
  Filtered articles are classified into industry classes using BAAI/IndustryCorpus2_Classifier. This makes the news feed easier to understand because articles can be organized by industry or market topic instead of being shown only as a latest-news list.

### Reference

* BAAI/IndustryCorpus2_Classifier: https://huggingface.co/BAAI/IndustryCorpus2_Classifier