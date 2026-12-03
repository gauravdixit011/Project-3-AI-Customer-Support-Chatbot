AI Customer Support Chatbot
A RAG (Retrieval Augmented Generation) chatbot built using:

LangChain
FAISS
Sentence Transformers
OpenAI API
Streamlit
Features
FAQ Search
Delivery Information
Return Policy Search
Refund Queries
Semantic Search
OpenAI-powered answers
Installation
pip install -r requirements.txt
Create Embeddings:

python src/create_embeddings.py

Set your OpenAI API key, then run the application:

PowerShell:

$env:OPENAI_API_KEY = "your-api-key"
streamlit run app.py

## Deploy on Render

1. Push this repository to GitHub.
2. In Render, choose **New** > **Blueprint**, connect your GitHub account, and select this repository.
3. Render detects `render.yaml` and creates the web service. The build command installs dependencies and creates the FAISS vector store.
4. In the service's **Environment** settings, add `OPENAI_API_KEY` with your OpenAI API key. Optionally set `OPENAI_MODEL` (defaults to `gpt-4o-mini`).
5. Deploy or trigger a redeploy.

Do not commit API keys to this repository. The vector store is generated during deployment and does not need to be committed.
Sample Questions
What is your refund policy?
How can I track my order?
What is standard delivery time?
Can I return a product after 10 days?