# ChatGPT Replica

A chatbot with memory of the last few messages, built with Streamlit and LangChain. It talks to an open model through the Together AI API.

streamlit: https://llm-replica.streamlit.app/

## Run it

```bash
pip install -r requirements.txt
```

Put your Together AI key in `.streamlit/secrets.toml`:

```toml
TOGETHER_API_KEY = "your key here"
```

```bash
streamlit run chatbot.py
```

`ChatGPTReplica.ipynb` is the notebook version. It asks for the key when you run it.
